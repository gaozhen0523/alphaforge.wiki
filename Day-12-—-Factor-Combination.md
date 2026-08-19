# Day 12 — Factor Combination

## 1. 目标

Day 12 在已有三个基础因子上构造简单的多因子组合：

- `momentum_20d`
- `reversal_5d`
- `volatility_20d`

目标不是通过调参寻找最高收益，而是研究：

> 不同弱因子经过统一尺度和方向后进行简单组合，能否提高 cross-sectional signal 的稳定性，并改善组合的风险收益特征。

本阶段继续遵循：

```text
Correctness > Return
```

不进行：

- ML
- IC weighting
- factor weight optimization
- parameter tuning
- direction tuning
- winsorization
- 根据 OOS 结果修改 baseline

Day 11 已冻结的 portfolio、execution、cost、slippage 和 PnL semantics 均保持不变。

---

## 2. Factor Combination Pipeline

本阶段新增流程：

```text
Raw Factors
    ↓
Cross-Sectional Normalization
    ↓
Direction Alignment
    ↓
Equal-Weight Combination
    ↓
Composite Factor
    ↓
Research
    ↓
Portfolio
    ↓
Backtest
    ↓
Analytics
```

实现两种 normalization：

1. Rank Combination
2. Z-score Combination

生成：

```text
combined_rank
combined_zscore
```

---

## 3. Factor Direction

组合前统一所有 factor 的方向：

> higher composite score = more desirable stock

本项目使用：

| Factor | Direction | Interpretation |
|---|---:|---|
| `momentum_20d` | +1 | higher momentum is better |
| `reversal_5d` | +1 | higher value represents stronger reversal candidate |
| `volatility_20d` | -1 | lower volatility is preferred |

当前 reversal 定义为：

`reversal_5d = -(close_t / close_{t-5} - 1)`

因此过去跌幅越大：

```text
past return ↓
→ negative past return ↑
→ reversal factor ↑
```

所以 `reversal_5d` 不需要再次取反。

Factor direction 来自 **ex-ante factor definition / economic interpretation**，而不是根据历史 IC sign 自动决定，从而避免 data snooping。

---

## 4. Rank Combination

首先对每个交易日分别进行 cross-sectional percentile ranking。

对于股票 `i`、日期 `t` 和 factor `f`：

`R(i,t,f) = cross-sectional rank of factor f on date t`

方向统一：

- positive factor：使用 `rank`
- negative factor：使用 `1 - rank`

因此：

`oriented_rank = rank`，当 `direction = +1`

`oriented_rank = 1 - rank`，当 `direction = -1`

最终三个 factor 严格等权：

`combined_rank = mean(oriented ranks)`

本项目直接复用 Day 3 已有的 `cross_sectional_rank()`，不创建第二套 ranking semantics。

### Rank 的特点

优点：

- 不受原始 factor scale 影响
- 对 extreme values 更 robust
- 不要求 factor distribution 接近正态
- 非常适合 cross-sectional equity factors

缺点：

- 主要保留 ordering
- 会损失原始 factor magnitude 信息

---

## 5. Z-score Combination

另一种方法是在每个 date 的横截面内计算：

`z(i,t) = (x(i,t) - mean_t) / std_t`

其中：

- `mean_t` 是该日 factor 的 cross-sectional mean
- `std_t` 是该日 factor 的 cross-sectional population standard deviation
- 当前实现使用 `ddof=0`

方向调整后：

`oriented_z = direction × z`

最终：

`combined_zscore = mean(oriented z-scores)`

如果某个 date 的 factor 横截面标准差为 0，则对应 z-score 为 `NaN`，不人为生成 signal。

### Z-score 的特点

相较 rank：

- 同样解决不同 factor scale 问题
- 保留 relative magnitude
- 但更容易受到 extreme values 影响

因此 Rank 与 Z-score 提供了两种不同但简单透明的 combination baseline。

---

## 6. Missing Data Semantics

本阶段使用严格 **complete-case** rule。

只有某个 `date × symbol` 上三个 required factors 全部有效时，才生成 composite factor。

如果任意一个 factor 为 `NaN`：

```text
combined_rank = NaN
combined_zscore = NaN
```

不进行：

- zero fill
- mean fill
- forward fill
- 使用剩余两个 factor 自动重新加权

这样保证不同股票和不同日期始终使用完全相同的 factor set 和 equal-weight semantics。

---

## 7. Full-Sample Factor Research

2021–2025 production results：

| Factor | Mean IC | ICIR | Q1 Mean | Q2 Mean | Q3 Mean | Q4 Mean | Q5 Mean | Q5−Q1 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Momentum | -0.01433 | -0.06250 | 0.000571 | 0.000395 | 0.000370 | 0.000765 | 0.000868 | 0.000297 |
| Reversal | 0.02155 | 0.10352 | 0.000794 | 0.000495 | 0.000555 | 0.000516 | 0.000587 | -0.000207 |
| Volatility | -0.03175 | -0.12444 | 0.000438 | 0.000239 | 0.000349 | 0.000697 | 0.001240 | 0.000802 |
| **Combined Rank** | **0.03008** | **0.14233** | 0.001141 | 0.000433 | 0.000362 | 0.000372 | 0.000664 | -0.000477 |
| **Combined Z-score** | **0.02848** | **0.13182** | 0.001208 | 0.000466 | 0.000406 | 0.000297 | 0.000596 | -0.000612 |

---

## 8. Composite IC Stability

Composite factors 最明显的 improvement 出现在 IC stability。

### Combined Rank

| Period | Mean IC | ICIR |
|---|---:|---:|
| IS 2021–2023 | 0.02775 | 0.14793 |
| OOS 2024 | 0.04042 | 0.16007 |
| OOS 2025 | 0.02402 | 0.10446 |

### Combined Z-score

| Period | Mean IC | ICIR |
|---|---:|---:|
| IS 2021–2023 | 0.02442 | 0.12751 |
| OOS 2024 | 0.04101 | 0.15805 |
| OOS 2025 | 0.02539 | 0.10838 |

两个 composite factor 在：

```text
IS
2024
2025
```

三个 chronological periods 中均保持 positive mean IC。

这说明组合结果没有明显依赖单个时期，也没有明显依赖 Rank 或 Z-score normalization 的选择。

---

## 9. Positive IC vs Negative Q5−Q1

一个重要结果是：

```text
Combined Rank:
Mean IC = +0.03008
Q5 − Q1 = -0.000477

Combined Z-score:
Mean IC = +0.02848
Q5 − Q1 = -0.000612
```

这并不矛盾。

### IC

Spearman IC 衡量整个横截面的 rank relationship：

`IC_t = Corr(rank(factor_t), rank(forward_return_t))`

它利用所有股票的横截面 ordering。

### Q5−Q1

Quantile spread 只比较两个 extreme buckets：

`Q5−Q1 = mean(Q5 return) - mean(Q1 return)`

它不使用 Q2、Q3、Q4 的完整排序信息。

因此：

```text
Positive IC
```

并不要求：

```text
Q1 < Q2 < Q3 < Q4 < Q5
```

---

## 10. Quantile Profile

### Combined Rank — FULL

```text
Q1  0.1141%
Q2  0.0433%
Q3  0.0362%
Q4  0.0372%
Q5  0.0664%
```

### Combined Z-score — FULL

```text
Q1  0.1208%
Q2  0.0466%
Q3  0.0406%
Q4  0.0297%
Q5  0.0596%
```

两个 composite factor 都表现出明显的：

```text
non-monotonic quantile profile
```

整体大致表现为：

```text
high Q1
↓
lower middle quantiles
↓
Q5 partially recovers
```

因此当前数据支持：

> Composite factors exhibit relatively stable positive cross-sectional rank association, but do not provide a monotonic extreme-quantile alpha profile.

不能据此宣称发现稳定的 Q5−Q1 tradable alpha。

---

## 11. Strategy Comparison

所有 strategy 都继续使用完全相同的：

```text
Weekly Q5
→ Equal Weight
→ Next Global Trading Date Execution
→ Weight Drift
→ 5 bps Transaction Cost
→ 5 bps Slippage
→ Net PnL
```

Full-sample results：

| Strategy | Annualized Return | Volatility | Sharpe | Max Drawdown | Total Turnover |
|---|---:|---:|---:|---:|---:|
| Momentum Baseline | **11.35%** | 24.30% | 0.564 | -35.64% | **93.62** |
| Combined Rank | 10.39% | 15.91% | **0.701** | **-23.09%** | 142.79 |
| Combined Z-score | 9.52% | **15.52%** | 0.663 | -24.17% | 133.48 |

---

## 12. Strategy Interpretation

Factor combination 并没有提高 absolute return。

Momentum：

```text
Annualized Return = 11.35%
```

Combined Rank：

```text
Annualized Return = 10.39%
```

Combined Z-score：

```text
Annualized Return = 9.52%
```

但是 combination 明显降低了 portfolio risk。

### Combined Rank

相较 Momentum：

- volatility 明显降低
- max drawdown 明显改善
- Sharpe 从 `0.564` 提高到 `0.701`

### Combined Z-score

同样表现出：

- 更低 volatility
- 更小 drawdown
- 更高 Sharpe

因此 Day 12 最重要的 strategy finding 不是：

> Multi-factor generated higher raw return.

而是：

> **Factor combination improved portfolio diversification and risk-adjusted performance.**

---

## 13. Turnover Trade-off

组合的代价是 turnover 明显增加：

```text
Momentum        93.62
Combined Rank  142.79
Combined Z     133.48
```

原因是多个 factor 同时参与 cross-sectional ranking 后，股票的 composite ordering 会更加频繁变化，从而增加 weekly rebalance 时的 portfolio replacement。

当前结果已经包含 frozen：

```text
5 bps transaction cost
+
5 bps slippage
```

因此这是 cost-adjusted performance。

但本阶段没有对 composite strategies 再进行完整的 cost sensitivity grid。

所以只能说：

> Composite strategies remain viable under the frozen 10 bps friction assumption.

不能进一步宣称它们对高交易成本具有 robustness。

---

## 14. Chronological Strategy Results

### IS 2021–2023

| Strategy | Annualized Return | Sharpe |
|---|---:|---:|
| Momentum | -2.46% | 0.003 |
| Combined Rank | 1.56% | 0.179 |
| Combined Z-score | -0.30% | 0.050 |

### OOS 2024

| Strategy | Annualized Return | Sharpe |
|---|---:|---:|
| Momentum | 20.62% | 0.807 |
| Combined Rank | 39.65% | 1.752 |
| Combined Z-score | 39.64% | 1.782 |

Combination 在 2024 明显优于 momentum。

### OOS 2025

| Strategy | Annualized Return | Sharpe |
|---|---:|---:|
| Momentum | **52.81%** | **1.808** |
| Combined Rank | 12.09% | 0.847 |
| Combined Z-score | 13.88% | 0.980 |

2025 则由 Momentum 显著占优。

这说明：

> Different factor exposures can perform very differently across market regimes.

组合降低了对单一 momentum exposure 的依赖，这在 2024 有明显帮助，但也使组合没有完全获得 2025 momentum 的强表现。

这些结果仅作为：

```text
retrospective chronological robustness evidence
```

而不是 permanently untouched holdout。

---

## 15. Rank vs Z-score

两种 combination 的结果整体非常接近。

### Rank

略高：

- Full-sample mean IC
- ICIR
- Full-sample Sharpe
- Annualized return

### Z-score

略低：

- Volatility
- Turnover

但差异不足以支持根据本次 realized results 选择其中一种作为“最优方法”。

因此更合理的结论是：

> Rank and z-score combinations produced broadly similar results, suggesting that the main findings were not highly sensitive to the normalization method.

不继续根据 realized Sharpe 对 normalization 方法进行 tuning。

---

## 16. Correctness Tests

Day 12 新增测试覆盖：

- normalization 按 date 做 cross-sectional calculation
- zero cross-sectional std → `NaN`
- positive / negative factor direction
- volatility orientation
- strict complete-case semantics
- no look-ahead
- composite factor 与既有 portfolio / backtest timing integration

Targeted tests：

```text
31 passed
```

Full suite：

```text
196 passed
2 expected ConstantInputWarning
```

没有修改 Day 1–11 frozen semantics。

---

## 17. Key Interview Takeaways

### Why normalize factors before combining?

因为不同 factor 具有不同 scale 和 distribution，直接相加会让数值尺度较大的 factor 主导 composite score。

### Rank vs Z-score?

Rank：

- robust to outliers
- 只强调 ordering
- 丢失 magnitude

Z-score：

- 保留 relative magnitude
- 但更加容易受到 extreme values 影响

### Why equal weights?

为了减少 free parameters 和 data snooping。

在只有约五年数据、单因子 signal 较弱的情况下，根据 realized IC / Sharpe 优化 factor weights 很容易 overfit。

### Why can positive IC coexist with negative Q5−Q1?

因为 IC 衡量整个横截面的 rank relationship，而 Q5−Q1 只比较两个 extreme buckets 的 arithmetic mean return。

二者衡量的是不同统计性质。

### What did factor combination improve?

主要改善：

```text
signal stability
+
portfolio diversification
+
volatility
+
drawdown
+
Sharpe
```

而不是简单提高：

```text
absolute return
```

同时付出了：

```text
higher turnover
```

的代价。

---

## 18. Final Conclusion

Day 12 的核心结论：

> Equal-weight rank and z-score factor combinations produced more stable positive IC across chronological periods and materially improved portfolio risk characteristics. However, the quantile return profiles remained non-monotonic, absolute return did not improve, and turnover increased substantially.

因此本阶段不继续：

- 调 factor weights
- flip directions
- 删除表现不好的 factor
- 针对 OOS 调参数
- 根据 Q1/Q5 结果优化 strategy

保持：

```text
Correctness > Return
```

Day 12 至此完成。

下一阶段：

```text
Day 13 — Engineering Cleanup
```