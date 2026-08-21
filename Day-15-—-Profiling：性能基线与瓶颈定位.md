# Day 15 — Profiling：性能基线与瓶颈定位

## 1. 今日目标

Week 3 开始进入 AlphaForge 的性能优化阶段。

前两周重点解决的是：

```text
Can it run correctly?
Can the research and backtest results be trusted?
```

Week 3 开始关注：

```text
Where is the runtime spent?
What is actually worth optimizing?
Can optimization decisions be justified by measurements?
```

Day 15 的目标不是直接优化代码，而是：

1. 建立完整 pipeline 的性能 baseline
2. 定位主要 CPU bottleneck
3. 粗略观察 memory usage
4. 为 Day 16 Python Optimization 选择真实 hot path

核心原则：

> Measure, don't guess.

性能优化流程：

```text
Simple Correct Python
        ↓
Production Benchmark
        ↓
Profiling
        ↓
Identify Real Bottleneck
        ↓
Python Optimization
        ↓
Re-profile
        ↓
C++ / pybind11 Only If Justified
```

---

## 2. Benchmark 与 Profiling

### Benchmark

Benchmark 回答：

> 整个程序到底跑多快？

例如：

```text
Full pipeline runtime = 5.95 seconds
```

它提供后续优化前后的比较基准。

### Profiling

Profiling 回答：

> 这些运行时间到底花在哪里？

例如：

```text
Pipeline
├── Factor
├── Research
│   └── Daily IC       ← hotspot
├── Portfolio
├── Backtest
└── Analytics
```

可以简单理解为：

```text
Benchmark → How fast?
Profiling → Why is it slow?
```

两者不能混为一谈。

---

## 3. 为什么 Benchmark 和 cProfile 分开运行

`cProfile` 本身会增加程序执行开销。

因此 Day 15 将性能测量拆成三组独立运行：

```text
Unprofiled Pipeline × 3
        ↓
Wall-clock Baseline

Pipeline under cProfile × 1
        ↓
CPU Attribution

Pipeline under tracemalloc × 1
        ↓
Lightweight Memory Diagnostic
```

本次结果中：

```text
Unprofiled median runtime ≈ 5.95 s

cProfile runtime ≈ 9.67 s
```

不能把 `9.67 s` 当作真实 production runtime，因为其中包含 profiling instrumentation overhead。

因此：

- unprofiled runtime 用作性能 baseline
- cProfile 用于分析时间分布
- tracemalloc 用于粗粒度 memory diagnostics

---

## 4. Benchmark 实现

新增：

```text
benchmarks/profile_pipeline.py
```

Benchmark runner 直接复用现有：

```python
load_pipeline_config(...)
run_pipeline(...)
```

没有复制或修改任何 Quant logic。

运行：

```bash
uv run python benchmarks/profile_pipeline.py
```

测试对象仍然是完整 canonical pipeline：

```text
Market Data
→ Factor
→ Research
→ Portfolio
→ Backtest
→ Analytics
```

---

## 5. Wall-Clock Baseline

使用：

```python
time.perf_counter()
```

独立运行完整 pipeline 三次。

结果：

```text
repeat 1: 6.574651 s
repeat 2: 5.492006 s
repeat 3: 5.947762 s

min:     5.492006 s
median:  5.947762 s
mean:    6.004806 s
```

因此当前 AlphaForge 的正式性能 baseline 记录为：

```text
Median wall-clock runtime = 5.947762 s
```

这里优先记录 median，而不是单独使用最快的一次结果。

运行时间可能受到以下因素影响：

- OS filesystem cache
- Python / pandas initialization
- background processes
- CPU scheduling
- memory state

因此这属于：

```text
Engineering Benchmark
```

而不是严格的 microbenchmark。

---

## 6. CPU Profiling

使用 Python 标准库：

```python
cProfile
pstats
```

完整 pipeline profiling 结果：

```text
13,363,714 function calls
13,077,881 primitive calls

profiled runtime = 9.671 s
```

再次强调：

```text
9.671 s
```

只用于 profiling attribution，不作为 production runtime baseline。

---

## 7. Primary CPU Bottleneck：Daily IC

最明显的 hotspot：

```text
compute_daily_ic

calls:   3
tottime: 0.075 s
cumtime: 6.898 s
```

在 cProfile run 中：

```text
6.898 / 9.671 ≈ 71%
```

因此 `compute_daily_ic()` 所在调用链是当前最主要的 CPU hotspot。

这里的约 `71%` 只用于 profiler 环境下的 hotspot attribution。

它不能被解释为：

```text
真实 unprofiled pipeline 中 compute_daily_ic
严格占用了 71% wall-clock time
```

但该结果已经足以确定优化优先级。

---

## 8. `tottime` 与 `cumtime`

理解这两个指标非常重要。

### `tottime`

表示：

```text
函数自身执行代码消耗的时间
```

不包括它调用的其他函数。

### `cumtime`

表示：

```text
函数自身
+
所有下层函数调用
```

的累计时间。

本次结果：

```text
compute_daily_ic

tottime = 0.075 s
cumtime = 6.898 s
```

说明 `compute_daily_ic()` 自身少量 Python statements 并不慢。

真正昂贵的是它调用的 pandas / scipy operations。

因此优化重点不是：

```text
减少几个 if
修改几行普通 Python 语句
```

而是：

```text
改变内部 data-processing pattern
减少高开销 pandas / scipy 调用
```

---

## 9. Pandas Indexing / Alignment Overhead

Profiling 中大量 cumulative time 出现在：

```text
__getitem__                3.659 s
_getitem_tuple             3.399 s
_getitem_lowerdim          3.371 s
_getitem_axis              3.077 s
_getitem_iterable          2.831 s
_get_listlike_indexer      2.417 s
_get_indexer_strict        2.407 s
```

这些 pandas 内部函数不需要逐个记忆。

它们共同说明：

> Daily IC calculation 中存在大量重复 DataFrame / Series indexing 和 index alignment。

当前计算模式大致可以抽象为：

```text
For each trading date
        ↓
Extract daily cross-section
        ↓
Select factor / forward return
        ↓
Align Series
        ↓
Drop missing observations
        ↓
Run Spearman correlation
        ↓
Repeat for next date
```

这种实现非常直观，适合作为第一版 correct Python。

但性能上会带来大量：

```text
index lookup
Series construction
temporary object creation
reindexing
dtype handling
Python function calls
```

---

## 10. Spearman Correlation 的开销

Profiling 结果：

```text
Series.corr
calls:   3588
cumtime: 2.225 s

scipy.stats.spearmanr
calls:   3588
cumtime: 1.753 s

rankdata
calls:   7176
cumtime: 1.040 s
```

为什么大约有 3588 次 correlation？

AlphaForge 当前有：

```text
3 baseline factors
×
约 1,200 trading dates
```

因此大约需要：

```text
3 × 1,200 ≈ 3,600
```

次 daily cross-sectional IC calculation。

当前实现会对每个日期重复执行一次 Spearman calculation。

---

## 11. Spearman IC 的数学本质

Spearman correlation 本质上可以理解为：

```text
Spearman(x, y)
=
Pearson(rank(x), rank(y))
```

也就是先对两个变量分别排名：

```text
Factor Values
        ↓
Cross-sectional Rank

Forward Returns
        ↓
Cross-sectional Rank
```

然后计算两组 rank 之间的 Pearson correlation。

例如：

```text
Stock     Factor     Factor Rank

A           10            1
B           30            3
C           20            2
```

未来收益：

```text
Stock     Return     Return Rank

A           5%            1
B           9%            3
C           7%            2
```

两组 rank 完全一致，因此：

```text
Spearman IC = 1
```

这也给 Day 16 提供了自然的优化方向：

```text
Repeated per-date Spearman
        ↓
Cross-sectional Ranking
        ↓
Grouped / Vectorized Ranked Data
        ↓
Pearson Correlation of Ranks
```

目标是在保持完全相同 Quant semantics 的前提下，减少重复 pandas / scipy 调用。

---

## 12. Function Call Overhead

完整 profiling 过程中出现：

```text
13.36 million function calls
```

例如：

```text
builtins.isinstance
≈ 2.7 million calls
```

这并不意味着应该直接优化 `isinstance()`。

它更多反映的是 pandas object machinery 的运行成本，例如：

```text
indexing
dtype handling
alignment
Series construction
array conversion
temporary object management
```

因此正确的优化方向不是：

```text
优化某一个 pandas internal function
```

而是：

> 减少高层 DataFrame / Series 操作发生的次数。

---

## 13. Secondary Hotspots

其他较明显的函数包括：

```text
compute_factor_correlation
cumtime = 1.241 s
```

以及：

```text
compute_baseline_factors
cumtime = 0.628 s
```

但与 Daily IC 相比明显更小。

因此当前优化优先级为：

```text
P0: compute_daily_ic
P1: re-profile after P0 optimization
```

而不是同时优化多个模块。

---

## 14. 一个重要发现：Backtest 不是当前瓶颈

在 profiling 前，一个自然猜测是：

```text
Backtest 有 daily state update
还有 position drift / turnover / execution
并且包含 Python-level control flow

所以 Backtest 可能很慢
```

但实际 profiling 中：

```text
run_backtest()
```

没有进入 cumulative-time top 30。

因此目前没有 profiling evidence 支持：

```text
优先优化 Backtest
```

更没有证据支持：

```text
直接将 Backtest 重写为 C++
```

这正是 profiling 的价值。

仅根据代码外观判断：

```text
Python loop = slow
```

很容易优化错误的地方。

真实结果说明：

```text
Research / Daily IC
```

才是目前更值得处理的性能路径。

---

## 15. Memory Profiling

Day 15 同时使用：

```python
tracemalloc
```

进行了 lightweight memory measurement。

结果：

```text
python_traced_current_memory_mb = 56.886 MB
python_traced_peak_memory_mb    = 84.983 MB
```

主要 DataFrame deep memory：

| DataFrame | Memory |
|---|---:|
| `factor_data` | 32.582 MB |
| `portfolio` | 14.954 MB |
| `positions` | 26.050 MB |
| `daily_backtest` | 0.094 MB |

当前 workload：

```text
~300 stocks
~5 years
~1,212 global trading dates
```

在这个规模下，没有明显 memory pressure。

---

## 16. Memory Measurement Limitations

这些数字不能理解为：

```text
完整 Python process 的真实 RAM 使用量
```

原因包括：

### `tracemalloc` 不等于 RSS

`tracemalloc` 主要追踪 Python allocator 可见的 memory allocation。

NumPy / native code 的 allocation 未必全部反映在其中。

### DataFrame Memory 不等于 Process Memory

```python
df.memory_usage(deep=True).sum()
```

主要用于观察 DataFrame 自身大小。

多个对象之间可能存在：

- shared memory
- shared arrays
- duplicated metadata

因此这些数字只是：

```text
Lightweight Memory Diagnostic
```

而不是严格的 process memory accounting。

---

## 17. CPU vs Memory：当前应该优化谁？

Day 15 的 profiling evidence 很明确：

```text
CPU
↑
存在明显 concentrated hotspot

Memory
↑
当前 workload 没有明显 pressure
```

因此：

```text
CPU Optimization     YES
Memory Optimization  NO
```

目前没有理由投入时间做：

- manual memory layout redesign
- memory compression
- chunk processing
- streaming pipeline

因为这些工作没有 profiling evidence 支持。

---

## 18. Day 15 Production Summary

当前正式性能 baseline：

```text
Median wall-clock runtime
5.947762 s
```

Memory：

```text
Python-traced peak memory
84.983 MB
```

Primary CPU hotspot：

```text
compute_daily_ic()
```

Profiled cumulative time：

```text
6.898 s
```

主要底层成本：

```text
Repeated pandas indexing
Index alignment / reindexing
Temporary Series / DataFrame operations
Per-date Series.corr(method="spearman")
Repeated scipy.stats.spearmanr
Repeated rankdata
```

Secondary observed hotspot：

```text
compute_factor_correlation()
```

当前没有 profiling evidence 支持作为主要优化目标的模块：

```text
Backtest
Portfolio
Factor Engine
Analytics
Memory
```

---

## 19. Generated Profiling Artifacts

新增 benchmark runner：

```text
benchmarks/profile_pipeline.py
```

运行后生成：

```text
outputs/profiling/
├── baseline_profile.prof
├── baseline_profile.txt
└── baseline_benchmark.json
```

### `baseline_profile.prof`

原始 `cProfile` statistics，可继续使用 `pstats` 等工具分析。

### `baseline_profile.txt`

包含：

```text
Top functions by cumulative time
Top functions by total / self time
```

### `baseline_benchmark.json`

记录 machine-readable baseline：

```json
{
  "benchmark": {
    "repeats_seconds": [
      6.574651,
      5.492006,
      5.947762
    ],
    "min_seconds": 5.492006,
    "median_seconds": 5.947762,
    "mean_seconds": 6.004806
  },
  "memory": {
    "python_traced_current_mb": 56.886,
    "python_traced_peak_mb": 84.983
  }
}
```

后续 Day 16 / Day 18 可以直接使用这些结果作为优化比较 baseline。

---

## 20. Day 16 Optimization Target

Day 16 不进行 broad optimization。

第一个明确目标固定为：

```text
compute_daily_ic()
```

目标：

```text
Preserve Exact Quant Semantics
        +
Reduce Runtime
```

必须保持：

- daily cross-sectional calculation
- Spearman semantics
- NaN handling
- tie handling
- symbol/date alignment
- output index
- output naming
- no look-ahead
- existing tests

重点研究：

```text
Repeated pandas slicing
        ↓
Cross-sectional rank representation
        ↓
Vectorized / grouped calculation
        ↓
Less pandas object overhead
```

暂时不做：

```text
Backtest optimization
Portfolio optimization
Memory optimization
C++
pybind11
Multiprocessing
Numba
Polars
```

---

## 21. C++ Target 现在还不能决定

Week 3 的最终目标之一是形成 C++ / pybind11 performance story。

但 Day 15 的结论并不是：

```text
Daily IC → C++
```

而是：

```text
Python baseline
        ↓
Profiling
        ↓
Daily IC hotspot
        ↓
Day 16 Python optimization
        ↓
Re-profile
        ↓
Observe new hotspot
        ↓
Only then choose C++ target
```

如果 Day 16 的 NumPy / vectorization 已经大幅优化 Daily IC，那么新的 bottleneck 可能完全改变。

因此 C++ integration 必须由新的 profiling evidence 决定。

---

## 22. 今日结论

Day 15 完成了从：

```text
“I think this code may be slow.”
```

到：

```text
“I measured where the program actually spends its time.”
```

的转换。

最重要的发现不是某一个具体 runtime 数字，而是：

> AlphaForge 当前的主要性能问题并不在看起来更“循环密集”的 Backtest，而在 daily cross-sectional IC research 中反复发生的 pandas indexing、alignment 和 Spearman calculation。

这为 Day 16 提供了明确且有数据支持的 optimization target：

```text
compute_daily_ic()
```

后续继续坚持：

```text
Correctness
    ↓
Measurement
    ↓
Optimization
    ↓
Measurement Again
```

而不是为了展示技术栈而提前加入 C++。