# Day 10 — Out-of-Sample Evaluation

## 1. Goal

Day 10 的目标是对已经冻结的 baseline 做一次完整的 chronological out-of-sample evaluation：

```text
Factor Research
→ Portfolio
→ Backtest
→ Analytics
```

重点不是寻找更高收益，而是回答：

> 已经观察到的 factor relationship 和 baseline strategy performance，到了未来时间段是否仍然存在？

本阶段坚持：

```text
Evaluate, not optimize.
```

Day 10 的结果只用于分析，不根据 OOS performance 回头修改：

- factor definition
- factor window
- factor direction
- portfolio rule
- rebalance frequency
- execution timing
- transaction cost / slippage assumption

---

## 2. Chronological Split

完整数据范围：

```text
2021-01-04 ~ 2025-12-31
```

固定划分：

```text
2021–2023
↓
IS / In-Sample

2024
↓
OOS 1

2025
↓
OOS 2
```

这里的 `IS` 不表示机器学习意义上的 `model.fit()`。

AlphaForge 当前没有 ML model。

更准确地说：

```text
IS
→ historical research / reference period

OOS
→ future chronological robustness evaluation
```

Quant research 不应使用 random row split，因为真实交易的信息流始终是：

```text
past information
→ decision
→ future outcome
```

---

## 3. Factor Timing

Baseline factors：

- `momentum_20d`
- `reversal_5d`
- `volatility_20d`

Factor 必须首先在完整 chronological history 上计算：

```text
2021
→ 2022
→ 2023
→ 2024
→ 2025
```

并继续满足：

```text
factor(t)
only uses information available at or before t
```

然后再按照 factor formation date 切分 IS / OOS。

因此：

```text
factor(2024-01-02)
```

可以合法使用 2023 年已经发生的 historical observations。

如果先把 2024 单独切出来再计算 rolling factor，会人为造成新的 warm-up NaN，并丢失当时真实可用的历史信息。

---

## 4. Research Label Boundary

Factor lookback 可以向过去跨 period，但 forward-return label 不允许向未来跨 research boundary。

错误流程：

```text
full 2021–2025 data
→ compute all forward returns
→ split by formation date
```

这可能产生：

```text
factor(2023 last date)
→ return using 2024 price

factor(2024 last date)
→ return using 2025 price
```

这样 IS / OOS 的 label boundary 就被破坏。

AlphaForge Day 10 使用：

```text
full history
→ compute past-only factors
→ split by formation period
→ compute forward return inside each period
```

因此：

```text
IS forward-return labels
do not consume 2024 prices

2024 forward-return labels
do not consume 2025 prices
```

Baseline research horizon：

```text
horizon = 1
```

并继续使用：

```text
per-symbol available-observation semantics
```

而不是 strict exchange-calendar session offset。

---

## 5. Factor OOS Research

对每个 factor，在三个 chronological periods 中分别计算：

- Valid IC Days
- Mean IC
- ICIR
- Q1 Mean Return
- Q5 Mean Return
- Q5 − Q1

其中：

```text
Q5 − Q1
=
mean(Q5 return) - mean(Q1 return)
```

不是：

```text
mean(daily Q5 − Q1)
```

---

## 5.1 Production Results

| Factor | Period | Valid IC Days | Mean IC | ICIR | Q1 Mean | Q5 Mean | Q5 − Q1 |
|---|---:|---:|---:|---:|---:|---:|---:|
| `momentum_20d` | IS 2021–2023 | 706 | -0.014044 | -0.062008 | 0.000340 | 0.000365 | 0.000026 |
| `momentum_20d` | OOS 2024 | 241 | -0.003007 | -0.011963 | 0.000782 | 0.001526 | 0.000745 |
| `momentum_20d` | OOS 2025 | 242 | -0.027401 | -0.127638 | 0.001221 | 0.001847 | 0.000626 |
| `reversal_5d` | IS 2021–2023 | 721 | 0.018963 | 0.097146 | 0.000454 | 0.000290 | -0.000164 |
| `reversal_5d` | OOS 2024 | 241 | 0.004869 | 0.019627 | 0.001491 | 0.000830 | -0.000661 |
| `reversal_5d` | OOS 2025 | 242 | 0.045359 | 0.225319 | 0.001331 | 0.001364 | 0.000032 |
| `volatility_20d` | IS 2021–2023 | 706 | -0.030114 | -0.135706 | 0.000195 | 0.000858 | 0.000663 |
| `volatility_20d` | OOS 2024 | 241 | -0.049394 | -0.167192 | 0.001312 | 0.001391 | 0.000078 |
| `volatility_20d` | OOS 2025 | 242 | -0.016344 | -0.054755 | 0.000369 | 0.002457 | 0.002088 |

---

## 6. Factor Findings

### Momentum

Mean IC：

```text
IS 2021–2023    -0.0140
OOS 2024        -0.0030
OOS 2025        -0.0274
```

`momentum_20d` 在三个时期中的 IC sign 都为 negative。

但 magnitude 较弱，而且存在明显 time variation：

```text
2024
→ relationship almost disappears

2025
→ negative relationship becomes stronger again
```

因此更准确的结论是：

> `momentum_20d` exhibits a weak and noisy negative cross-sectional rank relationship.

不能把它解释为稳定、强预测能力的 factor。

---

### Reversal

Mean IC：

```text
IS 2021–2023     +0.0190
OOS 2024         +0.0049
OOS 2025         +0.0454
```

Reversal 的 sign 保持 positive，但 magnitude variation 很大。

结合 Day 9 factor decay：

```text
stronger at short horizon
→ rapidly decays with lag
```

Day 10 又说明：

```text
predictive relationship
→ also varies substantially across time periods
```

因此 `reversal_5d` 同时具有：

- short-horizon decay
- time / regime variation

---

### Volatility

Mean IC：

```text
IS 2021–2023     -0.0301
OOS 2024         -0.0494
OOS 2025         -0.0163
```

三个时期全部保持 negative。

在三个 baseline factors 中，`volatility_20d` 表现出最 persistent 的 rank association。

但 magnitude 同样不是稳定常数：

```text
2024 strongest
2025 weaker
```

---

## 7. IC vs Quantile Spread

一个重要现象是：

```text
Mean IC sign
```

和：

```text
Q5 − Q1 sign
```

经常不同。

例如 `momentum_20d`：

```text
Mean IC < 0
Q5 − Q1 > 0
```

而 `volatility_20d`：

```text
Mean IC < 0
Q5 − Q1 > 0
```

这不是 contradiction。

Mean IC 使用 Spearman correlation，衡量整个 daily cross-section：

```text
factor rank
vs
future-return rank
```

而 Q5 − Q1 只比较：

```text
highest factor quintile
vs
lowest factor quintile
```

并使用 raw mean return。

因此如果 quantile profile 是 non-monotonic：

```text
Q1
Q2
Q3
Q4
Q5
```

并不按照 factor 单调变化，那么：

```text
IC sign
```

和：

```text
Q5 − Q1 sign
```

完全可能不同。

Day 10 的结果进一步说明 baseline factors 并不存在非常干净的 monotonic quantile structure。

---

## 8. Strategy OOS Evaluation

Factor Research 和 Strategy Backtest 是两个不同层次。

Baseline strategy 已在 Week 1 冻结：

```text
momentum_20d
→ Q5
→ weekly rebalance
→ long-only
→ equal weight
→ next-global-date close execution
→ transaction cost
→ slippage
→ PnL
```

Day 10 不重新选择 portfolio rule。

---

## 9. Continuous Backtest

Strategy 不按照：

```text
2021–2023
2024
2025
```

分别重新启动。

完整 strategy 只连续回测一次：

```text
2021
→ 2022
→ 2023
→ 2024
→ 2025
```

因此：

```text
decision at end of 2023
→ execution in early 2024
```

如果 decision 当时只使用已经可见的信息，就是合法 execution。

这与 Factor Research 的 label boundary 不同。

Research boundary 关注：

```text
which period owns the future label?
```

Backtest timing 关注：

```text
was the information available when the decision was made?
```

因此 analytics period boundary 不会：

- clear positions
- reset cash
- force liquidation
- restart the strategy
- delete valid delayed execution events

---

## 10. Period Performance

完整 continuous backtest 得到 daily return stream 后，再分别统计：

```text
2021–2023
2024
2025
```

Period performance。

每个 period 的 cumulative return 使用：

```text
period cumulative return
=
product(1 + daily net return) - 1
```

对应 period-local ending NAV：

```text
ending NAV
=
1 + cumulative return
```

这里 NAV 从 1 开始只是为了报告该 period 的 standalone growth。

底层 actual portfolio state 仍然来自同一个 continuous backtest。

---

## 10.1 Production Results

| Period | Annualized Return | Annualized Volatility | Sharpe | Max Drawdown | Total Turnover | Annualized Turnover | Ending NAV |
|---|---:|---:|---:|---:|---:|---:|---:|
| IS 2021–2023 | -2.46% | 22.60% | 0.003 | -35.64% | 55.83 | 19.35 | 0.9307 |
| OOS 2024 | 20.62% | 27.98% | 0.807 | -16.45% | 19.62 | 20.43 | 1.1972 |
| OOS 2025 | 52.81% | 25.24% | 1.808 | -15.77% | 18.18 | 18.85 | 1.5051 |

Period cumulative returns：

```text
IS 2021–2023    -6.93%
OOS 2024       +19.72%
OOS 2025       +50.51%
```

---

## 11. Strategy Findings

一个明显现象是：

```text
IS performance
→ poor

OOS performance
→ much stronger
```

特别是：

```text
2025 Sharpe ≈ 1.81
```

但不能因此简单得出：

> `momentum_20d` is a strong predictive factor.

因为 Factor Research 与 Strategy 的时间结构不同。

Factor Research 当前主要研究：

```text
factor(t)
→ next available observation return
```

而 baseline strategy 是：

```text
weekly factor observation
→ Q5 selection
→ next trading-date execution
→ multi-day holding
→ weight drift
→ weekly rebalance
→ costs
```

因此：

```text
weak / negative next-day IC
```

和：

```text
positive weekly portfolio PnL
```

并不构成逻辑矛盾。

它们衡量的是不同对象。

---

## 12. Turnover Observation

Annualized turnover：

```text
IS 2021–2023    19.35
OOS 2024        20.43
OOS 2025        18.85
```

三个时期的 turnover 接近。

因此 OOS performance improvement 不能简单解释为：

```text
less trading
→ lower transaction costs
→ higher return
```

2024 的 turnover 甚至略高于 IS。

这为 Day 11 Cost Analysis 提供了自然的下一步：

```text
transaction cost
+
slippage sensitivity
+
turnover
→ strategy net performance
```

---

## 13. Accounting Sanity Check

Period-local NAV：

```text
2021–2023    0.93072212
2024         1.19721273
2025         1.50513545
```

满足：

```text
0.93072212
× 1.19721273
× 1.50513545
≈ 1.67713085
```

而完整 Week 1 backtest 的 final NAV 为：

```text
1.67713085
```

说明：

```text
continuous backtest
+
period-local return compounding
```

在 accounting 上保持一致。

---

## 14. Correctness Tests

Day 10 新增 OOS correctness tests，并与现有 Backtest / Analytics / Quantile tests 一起运行：

```bash
uv run pytest tests/test_out_of_sample.py tests/test_backtest.py tests/test_analytics.py tests/test_quantiles.py
```

Result：

```text
46 passed in 2.13s
```

重点覆盖：

- chronological period assignment
- same-date cross-sectional period consistency
- factor historical lookback preservation
- research forward-return boundary
- continuous backtest state across period boundaries
- period-local performance compounding
- OOS output structure

---

## 15. Production Runner

运行：

```bash
uv run python scripts/run_out_of_sample.py
```

生成：

```text
outputs/baseline/oos_factor_research.csv
outputs/baseline/oos_performance.csv
```

---

## 16. Limitations

Day 10 的 OOS 分析主要用于练习完整 Quant research workflow，而不是构造严格的 academic statistical study。

### 16.1 Reuse of Historical Data

2024 / 2025 results 已被观察。

后续 Factor Combination 仍可能继续使用相同历史数据，因此：

```text
OOS results
≠ permanently untouched final holdout
```

应将其解释为：

```text
retrospective chronological robustness analysis
```

而不是完全 unbiased future-performance estimate。

---

### 16.2 No Parameter Search

当前 baseline 本身并未经过系统性 parameter optimization。

因此 Day 10 的重点不是解决复杂 multiple-testing problem，而是理解：

- chronological evaluation
- IS vs OOS
- data snooping
- factor stability
- signal vs portfolio performance

---

### 16.3 Existing Universe Bias

当前仍使用 frozen current-membership CSI300 universe，因此存在：

```text
survivorship / membership bias
```

---

### 16.4 Simplified Execution

Backtest 继续采用 Week 1 assumptions：

- past-only marked close
- next-global-date close execution
- linear transaction cost
- linear slippage

暂未模拟：

- suspension tradability
- limit up / limit down
- bid / ask spread
- market impact
- volume participation
- liquidity constraints

---

## 17. Day 10 Takeaways

Day 10 最重要的结论不是某个 Sharpe 数字，而是理解完整 research chain：

```text
Factor predictive relationship
        ↓
Quantile structure
        ↓
Portfolio construction
        ↓
Execution timing
        ↓
Turnover / cost
        ↓
PnL
```

当前三个 baseline factors：

```text
IC signs
→ relatively stable

IC magnitude
→ strongly time-varying

quantile profiles
→ non-monotonic

strategy performance
→ strongly regime-dependent
```

因此：

> Factor effectiveness should not be judged from a single full-sample IC or a single backtest Sharpe.

Day 10 完成后，AlphaForge 已具备：

```text
Data Quality
→ Research Robustness
→ Chronological OOS Evaluation
```

下一步进入：

```text
Day 11 — Cost Analysis
```

重点分析：

```text
turnover
×
transaction cost / slippage
→
net strategy performance
```