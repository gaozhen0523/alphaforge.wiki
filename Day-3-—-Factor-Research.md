
# Day 3 — Factor Research

## Goal

Day 3 的目标是建立一套最小但完整的 **cross-sectional factor research workflow**，回答一个核心问题：

> 给定一个 factor，它是否对未来收益具有稳定的横截面预测能力？

本阶段不追求高收益，也不进行参数调优。

核心原则：

```text
Correctness > Return
```

研究流程：

```text
Factor
→ Forward Return
→ Cross-Sectional Rank
→ Daily Spearman IC
→ IC / ICIR
→ Quantile Analysis
→ Factor Correlation
```

---

# 1. Forward Return

## Definition

对于股票 `i`，forward horizon 为 `h`：

```text
forward_return(i, t, h)
= price(i, t+h) / price(i, t) - 1
```

当前 Day 3 baseline 使用：

```text
horizon = 1
price = close
```

因此：

```text
forward_return(t)
= close(t+1) / close(t) - 1
```

## Timing Semantics

Day 3 的 forward return 是 **research label**，用于评价 factor predictive power：

```text
factor(t)
↔
future return after t
```

它不等于真实可交易 PnL。

真实 backtest 会在 Day 5 强制：

```text
signal(t)
→ position(t+1)
```

因此：

```text
Research timing != Execution timing
```

## Current Limitation

当前 unbalanced panel 中：

```text
horizon = 1
```

表示：

```text
next available observation
```

而不是严格：

```text
next exchange-calendar session
```

Week 1 保持该简化，后续 Data Quality 阶段再考虑 calendar-aware implementation。

---

# 2. Cross-Sectional Rank

对于每个交易日，在当天 available stocks 中独立进行 factor percentile ranking：

```text
same date
↓
compare stocks
↓
cross-sectional rank
```

定义方向：

```text
low factor  → low rank
high factor → high rank
```

实现语义类似：

```python
df.groupby("date")[factor_col].rank(pct=True)
```

## Why Rank?

Factor 的绝对数值通常不如横截面相对位置重要。

例如：

```text
Stock A: momentum = 0.20
Stock B: momentum = 0.05
Stock C: momentum = -0.10
```

研究中更关心：

```text
A > B > C
```

也就是：

> 当天 factor 更高的股票，未来是否倾向于 outperform factor 更低的股票？

Rank 还能降低 extreme factor values 对研究统计结果的影响。

## Ties

相同 factor value 使用 average-rank semantics。

不会通过 ticker 或 row order 人为打破 tie。

---

# 3. Daily Spearman IC

Information Coefficient 用来衡量：

> 当天 factor ranking 与未来收益 ranking 是否一致？

定义：

```text
IC(t)
= Spearman(
    Factor(t),
    ForwardReturn(t)
)
```

这里直接使用：

```text
raw factor values
+
raw forward returns
```

Spearman correlation 自身会进行 rank transformation。

## Interpretation

```text
IC > 0
→ higher factor tends to correspond to higher future return

IC < 0
→ higher factor tends to correspond to lower future return

IC ≈ 0
→ little monotonic predictive relationship
```

IC 是 **每天一个值**：

```text
2024-01-02 → IC(1)
2024-01-03 → IC(2)
2024-01-04 → IC(3)
...
```

不能把五年所有股票 observations 混起来计算一个 pooled correlation。

## Missing Data

每个 date 只使用：

```text
valid factor
AND
valid forward return
```

即 paired valid observations。

---

# 4. IC Summary / ICIR

Daily IC time series 汇总为：

```text
mean_ic
ic_std
icir
n_obs
```

## Mean IC

```text
MeanIC
= average of valid daily IC observations
```

表示 factor 平均横截面预测方向。

## IC Standard Deviation

```text
ICStd
= sample standard deviation of daily IC
```

## ICIR

AlphaForge 当前定义：

```text
ICIR
= MeanIC / ICStd
```

Week 1 不进行 annualization：

```text
No sqrt(252)
```

这样避免不同 ICIR convention 导致定义含糊。

直觉上可以类比：

```text
Sharpe
→ return quality

ICIR
→ signal quality
```

---

# 5. Quantile Analysis

IC 给出的是整体 rank relationship。

Quantile analysis 更直观地检查：

> factor 从低到高时，future return 的形状是什么？

每天将股票分为：

```text
Q1
Q2
Q3
Q4
Q5
```

固定定义：

```text
Q1 = lowest factor
Q5 = highest factor
```

## Quantile Assignment

当前 quantile assignment 基于 cross-sectional percentile rank：

```text
quantile
= ceil(percentile_rank * number_of_quantiles)
```

当前：

```text
number_of_quantiles = 5
```

相同 factor value 不人为拆开。

因此实际每组股票数量不一定完全相同。

这是有意的 trade-off：

```text
Preserve factor tie semantics
>
Force exactly equal bucket sizes
```

---

# 6. Daily Quantile Returns

对于每个交易日和 quantile：

```text
quantile_return(q, t)
= mean forward return
  of stocks belonging to quantile q on date t
```

也就是：

```text
stocks
↓
date × quantile
↓
cross-sectional equal-weight mean
↓
daily quantile return
```

我们不会：

```text
把五年所有 Q5 股票 observations
全部 pool 后直接求一个平均值
```

原因是 production dataset 是 unbalanced panel。

先进行 daily aggregation 可以保证：

```text
each date receives equal time-series weight
```

而不是让拥有更多股票 observations 的日期得到更大的统计权重。

---

# 7. Top-minus-Bottom Spread

先定义 daily spread：

```text
spread(t)
= Q5_return(t) - Q1_return(t)
```

然后：

```text
mean_spread
= average of valid daily spread(t)
```

因此流程是：

```text
daily Q5 - daily Q1
↓
average across dates
```

不是：

```text
mean(Q5) - mean(Q1)
```

存在 missing observations 时，这两个计算可能产生不同结果。

当前 spread 仍然只是：

```text
factor research diagnostic
```

它不是：

```text
tradable long-short strategy PnL
```

因为尚未考虑：

* execution timing
* turnover
* transaction cost
* slippage
* actual positions

---

# 8. Factor Correlation

Factor correlation 用于回答：

> 不同 factors 是否在表达重复的信息？

对于每个交易日：

```text
factor_corr(A, B, t)
= Spearman(
    FactorA(t),
    FactorB(t)
)
```

然后：

```text
MeanFactorCorr(A, B)
= average of valid daily factor correlations
```

整体流程：

```text
daily cross-sectional Spearman correlation
↓
equal-weight average across dates
```

不是 five-year pooled correlation。

每个 factor pair 使用自己的 pairwise valid observations。

---

# 9. Production Baseline

Production dataset：

```text
Dataset:
data/processed/ohlcv_hfq.parquet

Rows:
352,215

Symbols:
300

Trading dates:
1,212

Date range:
2021-01-04 ~ 2025-12-31
```

研究 factors：

```text
20-day Momentum
5-day Reversal
20-day Volatility
```

Runner：

```text
scripts/run_factor_research.py
```

运行：

```bash
uv run python scripts/run_factor_research.py
```

---

# 10. Momentum 20d

IC results：

```text
Valid IC days: 1,191

Mean IC: -0.01432920
IC Std:   0.22927143
ICIR:    -0.06249886
```

Quantile results：

```text
Q1: 0.00057108
Q2: 0.00039494
Q3: 0.00036988
Q4: 0.00076541
Q5: 0.00086787

Q5 - Q1:
0.00029679
```

## Interpretation

Momentum 的 1-step rank predictive power 很弱：

```text
Mean IC ≈ 0
ICIR ≈ 0
```

Quantile profile：

```text
Q1
↓
Q2
↓
Q3
↑
Q4
↑
Q5
```

并不存在清晰的单调关系。

因此当前 baseline 不能支持：

```text
stable short-horizon momentum alpha
```

---

# 11. Reversal 5d

IC results：

```text
Valid IC days: 1,206

Mean IC: 0.02155429
IC Std:  0.20820682
ICIR:    0.10352345
```

Quantile results：

```text
Q1: 0.00079411
Q2: 0.00049486
Q3: 0.00055488
Q4: 0.00051615
Q5: 0.00058671

Q5 - Q1:
-0.00020740
```

## Interpretation

Daily rank IC 存在小幅正值：

```text
Mean IC > 0
```

说明存在一定 short-term reversal rank evidence。

但是：

```text
quantile profile is non-monotonic
```

同时：

```text
Q5 - Q1 < 0
```

因此更准确的描述是：

```text
weak / noisy reversal evidence
```

而不是稳定 alpha。

---

# 12. Volatility 20d

IC results：

```text
Valid IC days: 1,191

Mean IC: -0.03175493
IC Std:   0.25518219
ICIR:    -0.12444022
```

Quantile results：

```text
Q1: 0.00043811
Q2: 0.00023851
Q3: 0.00034920
Q4: 0.00069692
Q5: 0.00124019

Q5 - Q1:
0.00080208
```

## Interpretation

Volatility 的 rank IC 为弱负：

```text
higher volatility
→ slightly lower future return rank on average
```

但 high-volatility extreme quantile 的 arithmetic mean return 较高。

因此：

```text
Mean IC direction
!=
Q5 - Q1 mean return direction
```

这并不自动意味着存在 bug。

两者衡量的是不同性质：

```text
Spearman IC
→ overall rank relationship

Q5 - Q1 arithmetic return
→ extreme bucket return magnitude
```

当前不继续为了该现象增加额外 diagnostics。

保留为 baseline research observation。

---

# 13. Factor Correlation

Mean daily cross-sectional Spearman correlation：

```text
                momentum_20d  reversal_5d  volatility_20d
momentum_20d        1.000000    -0.437732        0.164410
reversal_5d        -0.437732     1.000000       -0.030020
volatility_20d      0.164410    -0.030020        1.000000
```

## Interpretation

Momentum 与 Reversal：

```text
correlation ≈ -0.44
```

存在中等负相关。

这与 factor construction 比较一致：

```text
Momentum:
past return higher
→ factor higher

Reversal:
recent past performance worse
→ factor higher
```

Volatility 与另外两个 factors 的相关性较弱，因此提供相对不同的信息维度。

---

# 14. Correctness Sanity Check

有效 IC days 与 factor lookback 和 forward-return timing 完全一致。

Momentum / Volatility：

```text
1212 trading dates
- 20 lookback observations
- 1 terminal forward-return observation
= 1191 valid IC days
```

实际：

```text
1191
```

Reversal：

```text
1212
- 5
- 1
= 1206
```

实际：

```text
1206
```

Paired observation counts 同样与：

```text
factor lookback NaN
+
terminal forward-return NaN
```

完全对齐。

因此目前没有发现明显的：

```text
factor timing bug
forward-return timing bug
date/symbol alignment bug
```

---

# 15. What We Learned

Day 3 最重要的学习不是记住某个 Pandas API。

而是理解完整 research flow：

```text
Factor(t)
↓
Forward Return
↓
Cross-Sectional Relationship
↓
Daily IC
↓
IC Stability
↓
Quantile Shape
↓
Factor Redundancy
```

## Factor Value Is Not the Main Point

更重要的是：

```text
cross-sectional ordering
```

是否与未来收益存在稳定关系。

## IC Is Not Portfolio PnL

IC 衡量：

```text
predictive relationship
```

Portfolio PnL 还取决于：

```text
selection
position sizing
rebalance frequency
execution timing
turnover
transaction cost
slippage
```

因此：

```text
weak IC
!=
complete strategy conclusion
```

同时：

```text
positive quantile forward return
!=
tradable strategy return
```

## Weak Result Is Still a Result

三个 baseline factors 都没有表现出很强、很稳定的 1-step predictive power。

我们没有因此进行：

```text
parameter tuning
horizon cherry-picking
factor redefinition
data snooping
```

这是有意的。

项目目标不是：

```text
find the prettiest backtest
```

而是：

```text
build a correct and explainable quant research process
```

---

# 16. Known Limitations

## Static Universe Bias

Week 1 使用 frozen CSI300 universe。

不是 historical point-in-time membership。

因此存在：

```text
survivorship bias
membership bias
```

## Available-Observation Timing

Rolling windows 和 forward horizon 当前基于：

```text
previous / future available observations
```

而不是 strict exchange-calendar sessions。

## Research Return != Execution Return

当前：

```text
close(t) → close(t+1)
```

只是 research label。

不能直接解释成真实 strategy return。

---

# 17. Day 3 Final Conclusion

Day 3 已完成完整 baseline factor research framework：

```text
Factor
→ Forward Return
→ Cross-Sectional Rank
→ IC
→ ICIR
→ Quantile Analysis
→ Factor Correlation
```

Production results 显示：

```text
baseline signals are weak and noisy
```

但 timing、sample counts 和数据 alignment 与设计一致，目前没有发现明显 correctness bug。

因此不会继续为了获得漂亮结果进行参数调优。

继续坚持：

```text
Correctness > Return
```

---

# Next — Day 4 Portfolio

下一阶段：

```text
factor
→ signal
→ target weights
```

Day 4 scope：

```text
Weekly rebalance
Long only
Top quantile
Equal weight
```

Day 4 主要回答：

```text
Given today's signal,
what should the target portfolio be?
```

暂时不处理：

```text
Execution
Transaction Cost
Slippage
PnL
```

这些留给 Day 5。

后续继续保持 timing discipline：

```text
signal(t)
→ position(t+1)
```
