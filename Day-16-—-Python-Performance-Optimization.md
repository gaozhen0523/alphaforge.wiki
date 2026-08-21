# AlphaForge Day 16 — Python Performance Optimization

## 1. 今日目标

Day 15 profiling 已确认 AlphaForge 当前最主要的 CPU bottleneck 是：

```text
compute_daily_ic()
```

原始实现逐交易日调用：

```text
DataFrame / Series slicing
→ dropna
→ Series.corr(method="spearman")
→ scipy.stats.spearmanr
→ rankdata
→ Pearson correlation
```

Production profile 中：

```text
compute_daily_ic()
cumulative time ≈ 6.898 s
```

并观察到：

```text
Series.corr      ≈ 3,588 calls
spearmanr        ≈ 3,588 calls
rankdata         ≈ 7,176 calls
```

因此 Day 16 的目标不是修改 Quant logic，而是：

> 在严格保持 IC 数学与数据语义的前提下，减少 repeated pandas / SciPy high-level calls，优化 Python implementation。

---

## 2. 原始 IC 定义

每天计算横截面 Spearman Information Coefficient：

```text
IC(t) = Spearman(
    factor values across stocks on date t,
    forward returns across stocks on date t
)
```

这里 correlation 的维度是：

```text
stocks
```

而不是：

```text
time
```

因此必须保持：

```text
date 1 → IC 1
date 2 → IC 2
date 3 → IC 3
...
```

不能把所有日期的数据 pool 到一起计算一个 correlation。

---

## 3. 原始实现

原始逻辑：

```python
daily_ic = {}

for date, group in df.groupby("date", sort=True):
    paired = group.loc[:, [factor_col, return_col]].dropna()

    daily_ic[date] = (
        paired[factor_col].corr(
            paired[return_col],
            method="spearman",
        )
        if len(paired) >= min_obs
        else float("nan")
    )
```

数学逻辑正确，但每个日期都会重复进行：

```text
DataFrame slicing
→ temporary object creation
→ NaN filtering
→ pandas correlation API
→ SciPy Spearman
→ ranking
```

Production 数据约包含：

```text
1,212 trading dates
×
3 baseline factors
```

因此 repeated high-level API overhead 非常明显。

---

## 4. 核心数学等价关系

Spearman correlation 可以表示为：

```text
Spearman(X, Y)
=
Pearson(rank(X), rank(Y))
```

因此没有必要逐日期调用：

```text
scipy.stats.spearmanr()
```

可以改成：

```text
pairwise filtering
→ cross-sectional rank
→ Pearson correlation on ranks
```

IC 的数学定义没有改变。

---

## 5. Optimized Implementation

Day 16 最终采用：

```text
pairwise filtering
→ grouped average rank
→ grouped sufficient statistics
→ Pearson(rank(X), rank(Y))
```

### 5.1 Pairwise Filtering

先统一选择：

```text
date
factor
forward_return
```

只保留 factor 与 forward return 同时有效的 observation：

```text
valid =
factor is not NaN
AND
forward_return is not NaN
```

必须先形成 pairwise-valid observation set，再进行 ranking。

不能分别对 factor 和 return 做独立 filtering，否则可能破坏 symbol alignment。

---

### 5.2 Grouped Cross-Sectional Rank

使用：

```python
paired.groupby("date")[["factor", "return"]].rank(
    method="average"
)
```

其中：

```text
method="average"
```

用于保持标准 Spearman tie semantics。

例如：

```text
values:

10
10
20
30
```

对应 rank：

```text
1.5
1.5
3.0
4.0
```

而不是强制拆成：

```text
1
2
3
4
```

---

## 6. Sufficient Statistics

完成 ranking 后：

```text
x = factor rank
y = return rank
```

此时 Spearman correlation 已经转化成 ranks 之间的 Pearson correlation。

对于每个 date，只需要：

```text
n
sum(x)
sum(y)
sum(x^2)
sum(y^2)
sum(x*y)
```

Pearson numerator：

```text
numerator =
sum(x*y) - sum(x) * sum(y) / n
```

两个 variance term：

```text
x_variance =
sum(x^2) - sum(x)^2 / n

y_variance =
sum(y^2) - sum(y)^2 / n
```

最后：

```text
correlation =
numerator
/
sqrt(x_variance * y_variance)
```

因为输入已经是 ranks：

```text
Pearson(rank(X), rank(Y))
=
Spearman(X, Y)
```

---

## 7. Quant Semantics Preservation

本次 optimization 严格保留原有 Quant contract。

### Daily Cross-Sectional

仍然逐 date 计算股票横截面的 correlation。

### Pairwise NaN

rank 只在：

```text
factor valid
AND
return valid
```

的共同 observation set 中计算。

### Average-Rank Ties

ties 继续使用标准 Spearman average-rank semantics。

### `min_obs`

如果某日有效 pair 数：

```text
n < min_obs
```

则：

```text
IC = NaN
```

### Constant Group

如果某日 factor 或 return 是 constant：

```text
variance = 0
```

则：

```text
IC = NaN
```

### Invalid Date Retention

如果某个 date 存在于输入数据，但所有 factor / return pairs 都 invalid：

```text
date 仍保留
IC = NaN
```

### Output Contract

继续保持：

```text
dtype = float64
Series name = "ic"
index name = "date"
sorted date index
```

`summary_ic()` 与 `summarize_yearly_ic()` 未修改。

---

## 8. 为什么这属于 Vectorization Optimization

原始执行结构：

```text
for each date:
    pandas slicing
    temporary DataFrame
    Series.corr
    scipy.stats.spearmanr
    rankdata
```

优化后：

```text
whole DataFrame
→ grouped rank
→ grouped reductions
→ vectorized arithmetic
```

核心变化是：

> 从大量 small Python / pandas / SciPy calls，变成少量 bulk grouped numerical operations。

因此本次优化可以描述为：

```text
mathematical reformulation
+
grouped vectorization
+
reduction of Python / pandas / SciPy call overhead
```

---

## 9. NumPy 的作用

本次不是完整 NumPy rewrite。

显式 NumPy 主要用于类似：

```python
np.sqrt(...)
```

主要批量操作仍由：

```text
pandas groupby
pandas rank
pandas grouped reductions
```

完成。

这些操作底层会进入 C / Cython / NumPy numerical kernels，因此避免了大量 Python-level loops。

更准确的描述是：

> Vectorized pandas/grouped numerical optimization

而不是：

> Pure NumPy rewrite

---

## 10. Correctness Validation

Targeted regression：

```bash
uv run pytest tests/test_ic.py tests/test_research_robustness.py tests/test_out_of_sample.py tests/test_pipeline.py
```

结果：

```text
33 passed
```

完整 regression suite 最终结果：

```bash
uv run pytest
```

```text
200 passed in 3.14s
```

Regression tests 重点覆盖：

- normal multi-date IC
- pairwise NaN
- average-rank ties
- constant factor / return
- insufficient observations
- all-invalid date retention
- output index / name / dtype
- optimized vs legacy Spearman numerical-close equality

---

## 11. Targeted IC Benchmark

Production representative workload：

```text
352,215 rows
1,212 trading dates
3 frozen baseline factors
```

Timed region 不包含：

```text
data loading
factor computation
forward-return computation
```

只比较三个 baseline factors 的 daily IC calculation。

### Legacy

```text
runs:

3.637665 s
3.658929 s
3.700170 s
```

| Metric | Runtime |
|---|---:|
| Min | 3.637665 s |
| Median | 3.658929 s |
| Mean | 3.665588 s |

### Optimized

```text
runs:

0.490422 s
0.492538 s
0.494640 s
```

| Metric | Runtime |
|---|---:|
| Min | 0.490422 s |
| Median | 0.492538 s |
| Mean | 0.492533 s |

---

## 12. Targeted Speedup

以 median 比较：

```text
3.658929 / 0.492538
≈ 7.4x
```

因此 production daily IC workload 获得约：

```text
7.4x speedup
```

对应 runtime reduction 约：

```text
86%
```

正式 benchmark 前还进行了 correctness pre-check：

```text
optimized results
≈
legacy pandas/scipy Spearman results
```

在 numerical tolerance 内一致。

---

## 13. End-to-End Pipeline Benchmark

Day 15 baseline median：

```text
5.947762 s
```

Day 16 optimization 后重新 benchmark：

```text
2.440348 s
2.348662 s
2.292775 s
```

| Metric | Runtime |
|---|---:|
| Min | 2.292775 s |
| Median | 2.348662 s |
| Mean | 2.360595 s |

相对 Day 15 baseline：

```text
5.947762 / 2.348662
≈ 2.5x
```

因此完整：

```text
Market Data
→ Factor
→ Research
→ Portfolio
→ Backtest
→ Analytics
```

pipeline 获得约：

```text
2.5x end-to-end speedup
```

---

## 14. 为什么 Kernel 7.4x，但 Pipeline 只有 2.5x？

因为完整 pipeline 不只有 daily IC：

```text
Data loading
Factor calculation
Forward return
Factor correlation
Quantile research
Portfolio
Backtest
Analytics
```

只优化其中一个 component，即使该 component 大幅提速，其他部分 runtime 仍然存在。

这符合 Amdahl's Law 的基本直觉：

```text
Total speedup
取决于：

1. 被优化部分原本占总 runtime 的比例
2. 该部分本身被加速多少倍
```

因此 performance evaluation 同时保留：

```text
targeted kernel benchmark
+
end-to-end benchmark
```

不能只报告某个函数的局部 speedup。

---

## 15. Re-Profiling

Day 16 optimization 后重新运行完整 cProfile。

新的 profile：

```text
3,063,330 function calls
2,977,046 primitive calls
profiled runtime = 3.201 s
```

主要 application-level hotspots：

| Function | Cumulative Time |
|---|---:|
| `compute_factor_correlation()` | 1.264 s |
| `compute_baseline_factors()` | 0.619 s |
| `compute_daily_ic()` | 0.497 s |

Day 15：

```text
compute_daily_ic()
≈ 6.898 s cumulative
```

Day 16：

```text
compute_daily_ic()
≈ 0.497 s cumulative
```

说明 optimization 后发生了明确的：

```text
bottleneck migration
```

---

## 16. New Primary Hotspot

新的主要 application-level hotspot：

```text
compute_factor_correlation()
```

cumulative time：

```text
1.264 s
```

当前实现仍然逐 date 调用：

```python
group[factor_cols].corr(
    method="spearman"
)
```

新的 profile 中：

```text
DataFrame.corr
1,212 calls
```

因此下一阶段应该根据新的 profiling evidence 重新决定 optimization target，而不是继续优化已经不再是主要瓶颈的 `compute_daily_ic()`。

---

## 17. Memory

Day 16 tracemalloc：

| Object / Metric | Memory |
|---|---:|
| Python traced current | 56.756 MB |
| Python traced peak | 84.853 MB |
| Factor data | 32.582 MB |
| Portfolio | 14.954 MB |
| Positions | 26.050 MB |
| Daily backtest | 0.094 MB |

与 Day 15 基本一致。

因此本次 optimization 的结论是：

> CPU runtime 显著改善，但 memory footprint 没有 materially change。

需要继续注意：

```text
tracemalloc != process RSS
```

且 NumPy / native allocations 可能无法被完整统计。

---

## 18. Cache Optimization

Day 16 没有专门进行：

```text
L1 cache optimization
L2 cache optimization
L3 cache optimization
manual memory-layout optimization
```

Vectorized / grouped operations 通常会间接改善 memory locality，但本项目没有使用 hardware performance counters 验证 cache-miss reduction。

因此不能把 Day 16 描述为：

```text
CPU cache optimization
```

更准确的是：

```text
vectorization
+
reduced Python/pandas/SciPy call overhead
+
grouped numerical operations
```

L1 / L2 / L3、cache line、contiguous memory 与 locality 留到 Day 17 C++ Integration 中进一步研究。

---

## 19. Profiling Artifact Versioning

为了保留不同 optimization stage 的历史数据，profiling artifacts 不再覆盖。

初始文件：

```text
outputs/profiling/
    baseline_profile.prof
    baseline_profile.txt
    baseline_benchmark.json
```

下一次：

```text
outputs/profiling/
    baseline_profile_1.prof
    baseline_profile_1.txt
    baseline_benchmark_1.json
```

再次运行：

```text
outputs/profiling/
    baseline_profile_2.prof
    baseline_profile_2.txt
    baseline_benchmark_2.json
```

同一次 profiling run 的：

```text
.prof
.txt
.json
```

共享同一个 suffix。

如果某组中的任意 artifact 已经存在，则整组跳到下一个 suffix，避免历史 benchmark 被覆盖。

---

## 20. Day 16 Performance Story

Day 16 最终形成完整的 performance engineering workflow：

```text
Profile
↓
Identify real hotspot
↓
Understand mathematical semantics
↓
Replace repeated generic calls
↓
Vectorize grouped computation
↓
Regression test against legacy implementation
↓
Targeted benchmark
↓
End-to-end benchmark
↓
Re-profile
↓
Observe bottleneck migration
```

最终结果：

```text
Daily IC:
~7.4x faster

Full pipeline:
~2.5x faster

Regression:
200 tests passed

Memory:
essentially unchanged
```

---

## 21. 面试表述

可以概括为：

> Profiling identified repeated daily Spearman IC computation as the primary CPU bottleneck. The original implementation invoked pandas correlation and SciPy Spearman routines separately for every trading date. I preserved the exact daily cross-sectional Spearman semantics, including pairwise missing-value filtering and average-rank tie handling, but replaced the repeated high-level calls with grouped rank computation and sufficient-statistics Pearson correlation on the ranks. This reduced the production IC workload by roughly 7.4x and the full pipeline runtime by roughly 2.5x. After re-profiling, the bottleneck migrated to factor-correlation calculation, which became the next optimization candidate.

---

## 22. Day 16 Conclusion

Day 16 完成：

- Profiling-driven optimization
- Daily IC vectorization
- Exact Spearman semantics preservation
- Legacy regression comparison
- Production-scale targeted benchmark
- Full pipeline benchmark
- Re-profiling
- Bottleneck migration analysis
- Benchmark artifact versioning
- 200-test full regression validation

下一步：

```text
Day 17 — C++17 + pybind11 Integration
```

新的 profiling evidence 指向：

```text
compute_factor_correlation()
```

作为首要 optimization candidate。

Day 17 将进一步研究：

```text
Python ↔ C++ boundary
NumPy contiguous memory
L1 / L2 / L3 cache
cache line
memory locality
C++ hot-path specialization
pybind11 integration
```