# AlphaForge — Iteration 1: Final Code & Performance Wrap-up

## Overview

Iteration 1 是 AlphaForge 的最后一次代码与性能收尾。

此前项目已经完成：

- 完整 Quant research / backtesting pipeline
- Research robustness
- Out-of-sample evaluation
- Cost sensitivity
- Factor combination
- Engineering cleanup
- Profiling
- Python optimization
- C++17 + pybind11 integration

本轮不再扩展功能，而是完成：

1. Final performance benchmark
2. Full regression / canonical pipeline validation
3. Final repository review
4. Documentation consistency cleanup
5. Code Freeze

核心原则：

> 不再追求新的优化或功能，只确认当前实现正确、稳定、可解释，并冻结最终结果。

---

## 1. Performance Optimization Overview

整个性能优化过程遵循：

```text
Measure
→ Optimize real hotspot
→ Validate correctness
→ Re-profile
→ Identify migrated bottleneck
→ Optimize again
→ Measure end-to-end impact
```

完整演进：

```text
Original Python Pipeline
        ↓
Profiling
        ↓
Daily IC identified as primary hotspot
        ↓
Grouped Python Optimization
        ↓
Re-profile
        ↓
Factor Correlation becomes new hotspot
        ↓
C++17 + pybind11
        ↓
Final Pipeline
```

---

## 2. Original Python Baseline

Day 15 首先对完整 canonical pipeline 做 profiling。

Pipeline：

```text
Market Data
→ Factor
→ Research
→ Portfolio
→ Backtest
→ Analytics
```

Production workload：

- 300 stocks
- 2021–2025
- 352,215 observations
- 1,212 global trading dates
- 3 baseline factors

Original full-pipeline unprofiled wall-clock：

| Run | Runtime |
|---|---:|
| Run 1 | 6.574651 s |
| Run 2 | 5.492006 s |
| Run 3 | 5.947762 s |

Summary：

| Metric | Runtime |
|---|---:|
| Min | 5.492006 s |
| Median | **5.947762 s** |
| Mean | 6.004806 s |

正式 engineering baseline：

```text
5.947762 s
```

Profiling 发现：

```text
compute_daily_ic()
```

是第一大 application-level hotspot。

主要成本来自：

- repeated pandas indexing / alignment
- temporary Series / DataFrame operations
- repeated `Series.corr(method="spearman")`
- scipy `spearmanr`
- repeated ranking

因此优化目标来自真实 profiling evidence，而不是根据代码外观猜测。

---

## 3. Python Optimization

### 3.1 Daily IC Optimization

原始实现逐 formation date 调用 pandas / scipy Spearman correlation。

优化后改为：

```text
pairwise filtering
→ grouped average rank
→ grouped sufficient statistics
→ Pearson correlation on ranks
```

Spearman correlation 本质上可以表示为：

```text
Spearman(X, Y)
=
Pearson(rank(X), rank(Y))
```

因此 production implementation 不再逐日调用：

```text
Series.corr(method="spearman")
scipy.stats.spearmanr
rankdata
```

而是一次性使用 grouped operations 完成计算。

### 3.2 Preserved Semantics

优化严格保持原 Quant semantics：

- daily cross-sectional calculation
- pairwise NaN filtering
- average-rank tie handling
- `min_obs`
- constant factor / return → `NaN`
- missing dates retained as `NaN`
- sorted date index
- `float64` output
- no change to factor timing
- no change to forward-return timing
- no look-ahead introduced

Production-scale output 在 benchmark 前与 legacy pandas / scipy implementation 做 numerical equivalence check。

### 3.3 Targeted Daily IC Benchmark

Production workload：

```text
352,215 rows
1,212 dates
3 baseline factors
```

Factor loading、factor calculation 和 forward-return calculation 均排除在 timed region 外。

| Implementation | Median Runtime |
|---|---:|
| Legacy pandas / scipy | 3.500689 s |
| Optimized grouped Python | 0.484047 s |

Result：

```text
3.500689 s
→ 0.484047 s
```

即：

- **7.23x speedup**
- **86.17% runtime reduction**

---

## 4. Full-Pipeline Impact After Python Optimization

Python optimization 后重新运行完整 pipeline：

| Version | Median Runtime |
|---|---:|
| Original Python | 5.947762 s |
| Optimized Python | 2.270816 s |

Result：

```text
5.947762 s
→ 2.270816 s
```

即：

- **2.62x end-to-end speedup**
- **61.82% runtime reduction**

Targeted hotspot 的优化成功转化为完整 pipeline 的实际收益。

---

## 5. Bottleneck Migration

Python optimization 完成后重新 profiling。

新的主要 application-level hotspot 变为：

```text
compute_factor_correlation()
```

Post-optimization profile：

| Function | Cumulative Time |
|---|---:|
| `run_pipeline()` | 3.201 s |
| `compute_factor_correlation()` | 1.264 s |
| `compute_baseline_factors()` | 0.619 s |
| `compute_daily_ic()` | 0.497 s |

原来的 `compute_daily_ic()` 已经不再是第一大 hotspot。

因此形成：

```text
optimize
→ re-profile
→ bottleneck migration
```

下一步没有继续优化已经足够快的 Daily IC，也没有随意选择 Backtest，而是继续处理新的 profiling-backed bottleneck。

---

## 6. C++17 + pybind11 Integration

### 6.1 Why C++

Factor correlation 需要：

- 按 formation date 分组
- 对多个 factor pair 做 cross-sectional Spearman
- pairwise filtering
- ranking
- correlation
- 对 daily correlation matrix 求平均

原 pandas implementation 会对 1,212 个 formation dates 重复执行 DataFrame correlation。

在 Python optimization 完成后，该 workload 成为适合 native implementation 的真实 hot path。

因此引入：

```text
C++17 + pybind11
```

而不是为了展示 C++ 人为制造一个 native module。

---

## 7. Python / C++ Boundary

设计原则：

> Python 负责 orchestration 和 pandas-facing semantics，C++ 只负责 numerical kernel。

Python 负责：

- factor column selection
- date grouping
- row reordering
- contiguous `float64` matrix
- `int64` group offsets
- pandas DataFrame packaging

C++ 负责：

```text
grouped cross-sectional Spearman kernel
```

完整 workload 通过一次 pybind11 call 进入 native layer，而不是对每个 date 反复跨 Python / C++ boundary。

结构：

```text
pandas DataFrame
        ↓
Python preprocessing
        ↓
contiguous float64 matrix
+ group offsets
        ↓
single pybind11 call
        ↓
C++ grouped Spearman kernel
        ↓
NumPy result
        ↓
pandas DataFrame packaging
```

C++ 中不直接操作 pandas objects。

---

## 8. C++ Correctness Semantics

Native implementation 保持：

- per-date cross-sectional Spearman
- independent finite-pair filtering for each factor pair
- average-rank ties
- `min_obs`
- constant input → `NaN`
- insufficient observations → `NaN`
- all-NaN → `NaN`
- NaN-skipping daily matrix average
- symmetric matrix
- factor order
- diagonal semantics
- `float64` dtype
- shuffled-row invariance

Legacy pandas implementation 保留为 private correctness / benchmark oracle，而不是 production fallback。

Native extension 缺失时明确 import failure，不做 silent fallback。

---

## 9. Factor Correlation Benchmark

Production workload：

```text
352,215 rows
1,212 dates
3 factors
```

Input loading 和 factor calculation 不计入 benchmark。

Final rerun：

### Legacy pandas

```text
0.719629 s
0.669511 s
0.649369 s
```

### Native C++

```text
0.117255 s
0.116491 s
0.120625 s
```

Summary：

| Implementation | Median Runtime |
|---|---:|
| Legacy pandas | 0.669511 s |
| Native C++ | 0.117255 s |

Result：

```text
0.669511 s
→ 0.117255 s
```

即：

- **5.71x speedup**
- **82.49% runtime reduction**

Day 17 首次 benchmark 为约 `5.54x`。

两次结果的轻微差异属于正常 wall-clock noise，因此在简历和面试中统一描述为：

```text
~5.5x C++ kernel speedup
```

计时前 native output 已通过 legacy pandas Spearman numerical correctness check。

---

## 10. Final Full-Pipeline Benchmark

C++ integration 完成后再次运行完整 canonical pipeline。

Final runs：

| Run | Runtime |
|---|---:|
| Run 1 | 1.952293 s |
| Run 2 | 1.858202 s |
| Run 3 | 1.813878 s |

Summary：

| Metric | Runtime |
|---|---:|
| Min | 1.813878 s |
| Median | **1.858202 s** |
| Mean | 1.874791 s |

---

## 11. Final End-to-End Performance

完整性能演进：

| Version | Median Runtime | Speedup vs Original |
|---|---:|---:|
| Original Python | 5.947762 s | 1.00x |
| Optimized Python | 2.270816 s | 2.62x |
| Final Python + C++ | 1.858202 s | **3.20x** |

最终：

```text
5.947762 s
→ 1.858202 s
```

即：

- **3.20x overall speedup**
- **68.76% runtime reduction**

C++ integration 相比 optimized Python：

```text
2.270816 s
→ 1.858202 s
```

即：

- **1.22x additional end-to-end speedup**
- **18.17% additional runtime reduction**

---

## 12. Kernel Speedup vs End-to-End Speedup

Factor-correlation kernel 本身获得约：

```text
5.7x
```

的加速，但完整 pipeline 只从：

```text
2.27 s
→ 1.86 s
```

进一步提升约 `1.22x`。

这是典型的 Amdahl's Law 场景。

完整 pipeline 仍然包含：

```text
Data
Factor Calculation
Daily IC
Quantile Research
Portfolio
Backtest
Analytics
I/O
```

只有其中一部分进入 C++。

因此：

```text
Kernel speedup != Pipeline speedup
```

局部优化能够产生的最终收益受到剩余未优化部分限制。

这也是为什么项目同时记录 targeted benchmark 和 end-to-end benchmark，而不是只展示 microbenchmark。

---

## 13. Final Validation

性能优化全部完成后运行完整 regression suite：

```bash
uv run pytest
```

Final result：

```text
206 passed in 4.52s
```

测试覆盖包括：

- factors
- forward returns
- IC
- quantiles
- factor correlation
- portfolio
- backtest
- transaction cost
- analytics
- OOS
- robustness
- factor combination
- pipeline
- native C++ correctness

---

## 14. Canonical Pipeline Validation

执行：

```bash
uv run python scripts/run_pipeline.py configs/baseline.toml
```

Pipeline 正常完成：

```text
Market Data
→ Factors
→ Research
→ Portfolio
→ Backtest
→ Analytics
→ Outputs
```

Production dataset：

```text
Rows: 352,215
Symbols: 300
Date range: 2021-01-04 to 2025-12-31
```

Portfolio / Execution：

```text
Decision count: 256
Execution count: 255
```

Baseline performance：

| Metric | Result |
|---|---:|
| Annualized return | 11.3505% |
| Annualized volatility | 24.3017% |
| Sharpe | 0.5635 |
| Max drawdown | -35.6364% |
| Cumulative return | 67.7131% |
| Ending NAV | 1.6771 |
| Total turnover | 93.6218 |
| Annualized turnover | 19.4659 |

Outputs 正常生成：

```text
outputs/baseline/factor_research.csv
outputs/baseline/daily_backtest.parquet
outputs/baseline/performance.json
```

---

## 15. Final Repository Review

最后进行一次 conservative repository review。

检查范围：

- stale documentation
- obsolete code
- inconsistent commands
- README / implementation mismatch
- native build instructions
- benchmark documentation

最终修复：

### Documentation

- 更新 STATUS 中旧的 phase / next-day 信息
- 修正 README 中“C++ optimization 尚未开始”的过时描述
- 修正 canonical baseline artifact naming 描述
- 标记 Roadmap Day 18 完成
- 补充最终 benchmark、validation 与 Code Freeze 状态

### Dead Code

删除 unused legacy function：

```text
old_compute_daily_ic()
```

删除未进入 CMake target 的 placeholder：

```text
cpp/hello.cpp
```

没有进行新的 architecture refactor 或 performance optimization。

`git diff --check` 通过。

---

## 16. Correctness Review

Final review 未发现新的：

- Quant correctness issue
- architecture issue
- timing bug
- look-ahead bug
- portfolio accounting bug
- execution bug
- cost accounting bug

以下 frozen semantics 未修改：

```text
factor(t)
→ signal(t)
→ target_weight(t)
→ next-global-trading-date execution
→ actual position
→ return
→ turnover
→ cost
→ PnL
```

Optimization 只改变 implementation performance，不改变 Quant definitions。

---

## 17. Final Performance Summary

最值得保留的数据：

| Item | Before | Final | Improvement |
|---|---:|---:|---:|
| Daily IC | 3.5007 s | 0.4840 s | **7.23x** |
| Factor Correlation | 0.6695 s | 0.1173 s | **~5.7x** |
| Full Pipeline | 5.9478 s | 1.8582 s | **3.20x** |
| Full Pipeline Runtime Reduction | — | — | **68.76%** |
| Regression Tests | — | — | **206 passed** |

用于简历 / 面试可以简化为：

```text
352K+ observations
300 stocks
5 years

~7.2x Python hotspot speedup
~5.5x C++ kernel speedup
~3.2x end-to-end pipeline speedup
206 regression tests
```

---

## 18. Performance Story

AlphaForge 最终形成了一条完整的 Quant Developer performance optimization story：

```text
Profile
↓
Identify repeated daily pandas/scipy Spearman as primary hotspot
↓
Replace it with mathematically equivalent grouped Python implementation
↓
7.23x targeted Daily IC speedup
↓
2.62x full-pipeline speedup
↓
Run regression tests
↓
Re-profile
↓
Observe bottleneck migration to factor correlation
↓
Implement batched C++17 + pybind11 numerical kernel
↓
~5.5x focused factor-correlation speedup
↓
Validate native output against legacy pandas oracle
↓
Measure final full pipeline
↓
3.20x overall speedup
↓
206-test regression suite
↓
Code Freeze
```

核心不是：

> “用了 C++，所以更快。”

而是：

> **Measure first, optimize the real bottleneck, preserve Quant semantics, validate correctness, re-profile, and evaluate end-to-end impact.**

---

## 19. Trade-offs

### Python Optimization

优势：

- 开发成本低
- 与 pandas ecosystem 接近
- 易维护
- 易验证
- 获得了最大的第一阶段性能收益

代价：

- grouped implementation 比原始 pandas 写法更复杂
- 需要明确维护 rank / NaN / constant semantics

### C++ Optimization

优势：

- 对 numerical hot path 提供进一步明显加速
- 减少 repeated pandas object overhead
- 展示 Python / native boundary design

代价：

- build complexity 增加
- native extension 成为正式 dependency
- debug 成本更高
- correctness validation 更重要
- 并非所有 pipeline 模块都值得 native 化

因此项目采用：

```text
simple correct Python
→ profiling
→ optimized Python
→ re-profile
→ C++ only where justified
```

而不是从一开始就使用 C++。

---

## 20. Intentionally Out of Scope

完成最终 benchmark 后不继续进行：

- cache locality experiments
- SIMD
- OpenMP
- additional C++ kernels
- Backtest native rewrite
- Factor Engine native rewrite
- new performance experiments
- new factors
- new research modules
- low-value edge-case tests

原因：

> 当前项目已经具备完整的 Quant、correctness 和 performance story，继续扩展的面试边际价值较低。

---

## 21. Code Freeze

Iteration 1 完成后正式进入：

> **CODE FREEZE**

当前 implementation 不再主动扩展。

只有以下情况允许重新修改代码：

```text
real correctness bug
critical documentation mismatch
interview reveals an important implementation flaw
```

不会因为：

```text
“还能再快一点”
“还能多一个 feature”
“还能再写一个 C++ kernel”
```

继续扩大项目。

---

## 22. Iteration 1 Final Status

```text
Final Benchmark             DONE
Regression Validation       DONE
Canonical Pipeline          DONE
C++ Correctness Check       DONE
Repository Review           DONE
Documentation Cleanup       DONE
Code Freeze                 DONE
```

AlphaForge 的 implementation 阶段到此结束。

下一阶段不再扩项目，而是进入：

```text
Documentation
→ Resume
→ Interview Cheat Sheet
→ Project Story
→ Mock Interview
```

目标从：

> Build the project

正式转变为：

> **Explain the project clearly and convert it into interview value.**