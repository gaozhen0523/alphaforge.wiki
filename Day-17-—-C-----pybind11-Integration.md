# AlphaForge Day 17 — C++ / pybind11 Integration

## 今日目标

Day 17 的目标不是为了“使用 C++ 而使用 C++”，而是继续遵循前两天已经建立的 performance workflow：

```text
Profiling
→ Optimize real bottleneck
→ Validate correctness
→ Re-profile
→ Select next real bottleneck
→ C++ integration
```

Day 15 profiling 首先发现 `compute_daily_ic()` 是主要 CPU hotspot。

Day 16 使用纯 Python / pandas grouped operations 优化 Daily IC calculation：

- Targeted Daily IC median：`3.500689 s → 0.484047 s`
- 约 `7.23x` speedup
- Full pipeline median：`5.947762 s → 2.270816 s`
- 约 `2.62x` speedup

随后重新 profiling，确认 bottleneck 已发生迁移：

```text
compute_factor_correlation()    1.264 s cumulative
compute_baseline_factors()      0.619 s cumulative
compute_daily_ic()              0.497 s cumulative
```

因此 Day 17 基于新的 profiling evidence，选择：

```text
compute_factor_correlation()
```

作为 C++17 + pybind11 integration target。

---

## 原始实现

原始 Factor Correlation implementation 按每个 formation date 调用：

```python
group.loc[:, factor_cols].corr(
    method="spearman",
    min_periods=min_obs,
)
```

整体逻辑：

```text
for each date
    → pandas DataFrame
    → DataFrame.corr(method="spearman")
    → ranking / alignment / temporary objects
    → daily correlation matrix

daily matrices
    → equal-weight mean across dates
```

Day 16 re-profile 中，`DataFrame.corr(method="spearman")` 按 date 调用约 `1,212` 次。

该实现语义清晰，但大量重复 pandas / scipy operations 成为新的 application-level hotspot。

---

## C++ Integration Architecture

Day 17 没有将整个 Research layer 重写成 C++。

保持：

```text
Python = orchestration / semantics
C++    = numerical kernel
```

最终结构：

```text
pandas DataFrame
        ↓
Python date grouping
        ↓
C-contiguous float64 NumPy matrix
+
int64 group offsets
        ↓
one batched pybind11 call
        ↓
C++17 grouped Spearman kernel
        ↓
NumPy daily correlation matrices
        ↓
pandas aggregation / result packaging
```

Python 继续负责：

- formation-date grouping
- factor column ordering
- pandas schema
- NumPy buffer preparation
- final daily equal-weight aggregation
- DataFrame output

C++ 只负责：

- pairwise finite filtering
- average-rank tie handling
- Pearson correlation on ranks
- grouped daily pairwise Spearman calculation

这样既减少 native integration complexity，也避免 Quant semantics 分散到多个层。

---

## Python / C++ Boundary

Python 将 DataFrame 转成：

```python
groups = list(df.groupby("date", sort=False).indices.values())
row_order = np.concatenate(groups)

values = np.ascontiguousarray(
    df.loc[:, factor_cols]
    .to_numpy(dtype=np.float64)[row_order]
)
```

数据被重新排列为：

```text
date 1 rows
date 2 rows
date 3 rows
...
```

同时生成 group offsets：

```text
[0, 300, 598, 897, ...]
```

例如：

```text
group 0 → rows [0, 300)
group 1 → rows [300, 598)
group 2 → rows [598, 897)
```

随后整个 production workload 只进行一次 native call：

```python
_core.grouped_spearman(
    values,
    offsets,
    min_obs,
)
```

没有采用：

```text
Python loop
→ C++
Python loop
→ C++
...
```

的 per-date calling pattern。

因此 pybind11 crossing overhead 只发生一次，而真正的 numerical loop 全部留在 native code 中。

---

## Contiguous Memory

传入 C++ 的 NumPy array 使用：

```text
float64
C-contiguous
row-major
```

假设有三个 factors：

```text
             factor_0  factor_1  factor_2

stock 0          x0        x1        x2
stock 1          x3        x4        x5
stock 2          x6        x7        x8
```

底层 memory layout 是：

```text
x0 x1 x2 x3 x4 x5 x6 x7 x8 ...
```

因此 C++ 可以直接通过：

```cpp
values[row * n_factors + factor]
```

访问 numerical buffer。

与 pandas / Python objects 相比，这种 representation：

- data layout 更简单
- object overhead 更低
- sequential scanning 更直接
- 更适合 native numerical loop
- 更容易利用 CPU cache / hardware prefetch

本项目没有进一步进行手写 cache optimization、SIMD 或 manual prefetch。

---

## Spearman Correlation

Spearman correlation 可以理解为：

```text
Raw values
→ Rank
→ Pearson correlation on ranks
```

即：

```text
Spearman(X, Y)
=
Pearson(rank(X), rank(Y))
```

C++ kernel 因此分为三步：

```text
pairwise valid observations
        ↓
average ranking
        ↓
Pearson(rank(X), rank(Y))
```

---

## Pairwise Missing-Data Semantics

这里必须严格保持原 pandas behavior。

假设：

```text
        A       B       C

s1      1       5      NaN
s2      2      NaN      8
s3      3       7       9
s4      4       8      10
```

计算：

```text
A vs B
```

使用：

```text
s1, s3, s4
```

计算：

```text
A vs C
```

使用：

```text
s2, s3, s4
```

因此 Factor Correlation 使用的是：

```text
pairwise valid observations
```

而不是：

```text
complete-case filtering
```

不能简单先删除“任何 factor 有 NaN”的整行。

C++ kernel 使用：

```cpp
std::isfinite(left_value)
&&
std::isfinite(right_value)
```

同时过滤：

```text
NaN
+inf
-inf
```

从而保持 legacy pandas semantics。

---

## Tie Handling

Spearman ranking 必须正确处理 ties。

例如：

```text
values = [10, 20, 20, 40]
```

两个 `20` 分别占排序位置 `2` 和 `3`。

使用 average rank：

```text
(2 + 3) / 2 = 2.5
```

因此：

```text
rank = [1, 2.5, 2.5, 4]
```

C++ implementation 使用 index sorting，并将 average rank 写回原 observation order。

这样保持 pandas Spearman 的 average-rank tie semantics。

---

## Constant Factor

若某个 factor 为：

```text
[5, 5, 5, 5, 5]
```

所有 ranks 相同。

其 centered rank variance 为 `0`，因此 correlation denominator 为 `0`。

C++ implementation 返回：

```text
NaN
```

保持 legacy behavior。

---

## Correlation Matrix Symmetry

Correlation 满足：

```text
Corr(A, B) = Corr(B, A)
```

因此 C++ 只计算 matrix 的 upper triangle：

```text
A,A
A,B
A,C
B,B
B,C
C,C
```

再将结果复制到对应 lower triangle。

三个 factors 时：

```text
9 matrix cells
→ only 6 calculations
```

如果 factor 数量扩大，这种优化会更加明显。

---

## GIL

进入纯 C++ numerical loop 后：

```cpp
py::gil_scoped_release release;
```

暂时释放 Python GIL。

这意味着 C++ computation 不需要继续占有 Python interpreter lock。

需要注意：

```text
release GIL
≠
automatic multithreading
```

当前 implementation 仍然是 single-threaded C++。

Day 17 没有加入：

- OpenMP
- thread pool
- SIMD intrinsics
- manual vectorization

保持 native kernel 简单和容易解释。

---

## Build Integration

项目使用：

```text
uv
→ scikit-build-core
→ CMake
→ pybind11
→ C++17 compiler
```

CMake configuration：

```cmake
cmake_minimum_required(VERSION 3.20)

project(alphaforge LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(
    Python
    COMPONENTS Interpreter Development.Module
    REQUIRED
)

execute_process(
    COMMAND "${Python_EXECUTABLE}" -m pybind11 --cmakedir
    OUTPUT_VARIABLE pybind11_DIR
    OUTPUT_STRIP_TRAILING_WHITESPACE
)

find_package(pybind11 CONFIG REQUIRED)

pybind11_add_module(
    _core
    cpp/bindings.cpp
)

install(
    TARGETS _core
    LIBRARY DESTINATION alphaforge
    RUNTIME DESTINATION alphaforge
)
```

Windows 本地最终生成：

```text
_core.cp312-win_amd64.pyd
```

Production benchmark 实际加载：

```text
C:\Projects\alphaforge\.venv\Lib\site-packages\alphaforge\_core.cp312-win_amd64.pyd
```

因此 benchmark 确认实际执行的是 native extension，而不是 Python fallback。

---

## Correctness Oracle

为了避免 C++ optimization 修改 Quant semantics，保留 Day 16 以前的 pandas implementation：

```python
_legacy_factor_correlation(...)
```

作为 correctness oracle。

测试模式：

```text
legacy pandas implementation
            ↓
        expected
            ↑
native C++ implementation
```

通过：

```python
pd.testing.assert_frame_equal(
    result,
    expected,
    check_exact=False,
    rtol=1e-12,
    atol=1e-12,
)
```

验证 numerical equivalence。

---

## Correctness Coverage

测试覆盖：

- perfect positive correlation
- perfect negative correlation
- daily equal-weight aggregation
- pairwise NaN handling
- insufficient observations
- average-rank ties
- constant factors
- sparse factors
- all-NaN factors
- all-NaN dates
- `+inf / -inf`
- factor ordering
- symmetric output
- shuffled input rows
- input immutability
- empty input
- invalid `min_obs`

其中专门构造 difficult test case，包括：

```text
ties
constant
sparse
all NaN
non-finite
pairwise missing data
```

并与 legacy pandas implementation 直接比较。

---

## Local Validation

Native extension rebuild：

```bash
uv sync --reinstall-package alphaforge
```

成功完成：

```text
Built alphaforge
Installed alphaforge==0.1.0
```

Targeted tests：

```bash
uv run pytest tests/test_correlation.py tests/test_pipeline.py
```

结果：

```text
21 passed in 22.51s
```

Full regression：

```bash
uv run pytest
```

结果：

```text
206 passed in 3.33s
```

因此 C++ integration 没有发现 factor / research / portfolio / backtest 等下游 regression。

---

# Production-Scale Benchmark

Benchmark command：

```bash
uv run python benchmarks/benchmark_factor_correlation.py --repeats 3
```

Workload：

```text
352,215 rows
1,212 formation dates
3 frozen baseline factors
```

计时范围不包括：

```text
Market Data loading
Factor calculation
```

只比较 Factor Correlation implementation。

Benchmark 正式计时前首先执行：

```text
native result
vs
legacy pandas result
```

production-scale correctness comparison。

结果通过后才进行 timing。

---

## Legacy pandas

Runs：

```text
0.650164 s
0.601746 s
0.635728 s
```

| Metric | Runtime |
|---|---:|
| Min | 0.601746 s |
| Median | 0.635728 s |
| Mean | 0.629213 s |

---

## C++ / pybind11

Runs：

```text
0.114587 s
0.114827 s
0.115605 s
```

| Metric | Runtime |
|---|---:|
| Min | 0.114587 s |
| Median | 0.114827 s |
| Mean | 0.115006 s |

---

## Performance Result

Median runtime：

```text
0.635728 s
→
0.114827 s
```

Speedup：

```text
~5.54x
```

Runtime reduction：

```text
~81.94%
```

这组结果来自正常的 unprofiled wall-clock benchmark。

不与 Day 16 的 cProfile cumulative runtime 直接比较，因为 profiler instrumentation 本身会产生额外 overhead。

因此：

```text
cProfile
→ hotspot attribution

perf_counter benchmark
→ real runtime comparison
```

两者用途不同。

---

# Day 15 → Day 17 Performance Story

至此，AlphaForge 已形成完整 performance optimization chain：

```text
Day 15
Profiling
↓
compute_daily_ic() identified as primary hotspot
↓
repeated pandas / scipy daily Spearman operations


Day 16
Python algorithmic optimization
↓
grouped ranking
+
grouped sufficient statistics
↓
Daily IC targeted median:
3.500689 s → 0.484047 s
≈ 7.23x

Full pipeline median:
5.947762 s → 2.270816 s
≈ 2.62x
↓
re-profile
↓
bottleneck migration confirmed


Day 17
New real hotspot:
compute_factor_correlation()
↓
C++17 + pybind11
↓
batched native grouped Spearman kernel
↓
legacy pandas correctness oracle
↓
206-test regression suite
↓
0.635728 s → 0.114827 s
≈ 5.54x
```

这体现的重点不是单纯：

```text
Python → C++
```

而是：

```text
measure first
→ choose correct optimization level
→ preserve semantics
→ validate
→ measure again
```

---

# Python vs C++ Trade-off

C++ 带来的优势：

- lower Python object overhead
- direct contiguous memory access
- native tight loops
- fewer pandas temporary objects
- fewer Python function calls
- compiler optimization opportunities
- predictable data layout

但也增加：

- build complexity
- platform-specific toolchain requirements
- CMake / pybind11 dependency
- binary extension packaging
- debugging complexity
- maintenance cost

因此项目原则仍然是：

```text
simple correct Python
→ profile
→ optimize Python when sufficient
→ C++ only for justified hot paths
```

而不是：

```text
C++ everywhere
```

---

# Cache / Memory Locality

Day 17 同时学习了：

- L1 / L2 / L3 cache
- cache line
- spatial locality
- temporal locality
- row-major memory
- contiguous memory
- strided access

这些概念可以直接映射到当前 native kernel：

```cpp
values[row * n_factors + factor]
```

输入采用：

```text
C-contiguous float64 matrix
```

数据按 row-major 顺序连续存放，因此 sequential row scanning 具有较好的 spatial locality。

原计划考虑额外加入一个 cache-locality educational benchmark，最终决定跳过。

原因：

- 不直接提高当前 Quant workflow correctness
- 当前没有 profiling evidence 表明 cache behavior 是实际 bottleneck
- 不希望为了展示知识增加低价值 project artifacts
- cache concepts 已可以通过现有 C++ kernel 解释

继续遵循项目 scope 原则：

> 新功能只有在明显增加 Quant Developer 面试价值时才加入。

---

# Day 17 核心结论

Day 17 最终完成了一个真实、可验证的 C++ integration：

```text
Real profiling evidence
→ select factor correlation
→ preserve existing pandas semantics
→ Python orchestration
→ contiguous NumPy buffer
→ single batched pybind11 call
→ C++17 numerical kernel
→ legacy correctness oracle
→ full regression
→ production benchmark
```

最终结果：

```text
Factor Correlation median runtime

0.635728 s
→
0.114827 s

≈ 5.54x speedup
≈ 81.94% runtime reduction
```

同时：

```text
206 tests passed
```

没有修改：

- factor definitions
- forward-return semantics
- IC semantics
- quantile semantics
- portfolio construction
- execution timing
- turnover
- transaction cost
- slippage
- return / NAV accounting
- frozen baseline config

Day 17 的价值不是单纯证明：

> C++ 比 Python 快。

而是形成完整的 performance engineering methodology：

```text
Profile
→ identify real bottleneck
→ choose the simplest suitable optimization
→ preserve Quant correctness
→ benchmark
→ re-profile
→ only then consider the next optimization
```

这也是 AlphaForge Week 3 最重要的 Quant Developer engineering story 之一。