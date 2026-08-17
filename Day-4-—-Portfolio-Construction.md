# Day 4 — Portfolio Construction

## 1. Overview

Day 4 将 Factor Research 的结果转换为真正可以交给 Backtest Engine 的 **Portfolio Target**。

本阶段完成：

```text
Factor
→ Cross-Sectional Signal
→ Stock Selection
→ Target Weights
```

当前 baseline：

- Factor：`momentum_20d`
- Direction：Higher is better
- Strategy：Long Only
- Selection：Top Quintile / Q5
- Weighting：Equal Weight
- Rebalance：Weekly

Day 4 **只负责 Portfolio Decision，不负责交易执行**。

当前完整流程：

```text
Market Data
→ Factor
→ Research
→ Signal
→ Target Portfolio
```

Day 5 才会继续：

```text
Target Portfolio
→ Execution
→ Actual Position
→ Turnover
→ Transaction Cost / Slippage
→ Portfolio Return
→ PnL
```

---

# 2. Factor → Signal → Target Weight

Portfolio Construction 最重要的是区分以下四个概念：

```text
Factor
≠ Signal
≠ Target Weight
≠ Actual Position
```

---

## 2.1 Factor

Factor 描述股票在某个时间点的特征。

例如 20-day Momentum：

```text
Momentum(i, t) = P(i, t) / P(i, t-20) - 1
```

其中：

- `i`：股票
- `t`：日期
- `P(i, t)`：股票 `i` 在日期 `t` 的价格
- `P(i, t-20)`：20 个 available observations 之前的价格

例如：

| Stock | Momentum |
|---|---:|
| A | 0.25 |
| B | 0.18 |
| C | 0.04 |
| D | -0.07 |

Factor 是一个连续数值，本身并不直接表示买入多少资金。

---

## 2.2 Signal

Signal 将 Factor 转换成 Portfolio Selection Decision。

AlphaForge 当前使用最简单的 binary signal：

```text
Signal(i, t) = 1    if stock i belongs to Q5 at date t
Signal(i, t) = 0    otherwise
```

其中 `Q5` 表示日期 `t` 横截面上 Factor 最高的 quintile。

因此：

```text
Factor
→ Cross-Sectional Ranking
→ Quantile Assignment
→ Select Q5
→ Binary Signal
```

例如：

| Stock | Momentum | Signal |
|---|---:|---:|
| A | 0.25 | 1 |
| B | 0.18 | 1 |
| C | 0.04 | 0 |
| D | -0.07 | 0 |

`Signal = 1` 只表示：

> 这只股票被 Portfolio 选中。

并不表示 100% 仓位。

---

## 2.3 Target Weight

Target Weight 回答：

> 如果完成下一次 Portfolio Rebalance，希望每只股票占总组合的多少比例？

假设某个 rebalance date 一共选中 `N(t)` 只股票：

```text
TargetWeight(i, t) = 1 / N(t)    if Signal(i, t) = 1
TargetWeight(i, t) = 0           if Signal(i, t) = 0
```

例如选中两只股票：

| Stock | Signal | Target Weight |
|---|---:|---:|
| A | 1 | 0.50 |
| B | 1 | 0.50 |
| C | 0 | 0.00 |
| D | 0 | 0.00 |

因为是 Long Only：

```text
TargetWeight(i, t) >= 0
```

对于 active portfolio：

```text
sum(TargetWeight(i, t)) across all stocks = 1
```

因此当前组合是：

```text
Long Only
+
Fully Invested
+
Equal Weight
```

---

# 3. Target Weight != Actual Position

这是 Day 4 和 Day 5 之间最重要的 architecture boundary。

**Target Weight** 表示：

> 策略希望持有什么。

**Actual Position / Actual Weight** 表示：

> 交易执行之后，当前实际上持有什么。

例如某次 rebalance target：

| Stock | Target Weight |
|---|---:|
| A | 50% |
| B | 50% |

之后如果 A 上涨而 B 下跌，真实 Portfolio 可能漂移成：

| Stock | Actual Weight |
|---|---:|
| A | 53% |
| B | 47% |

即使当前有效 target 仍然是：

```text
A = 50%
B = 50%
```

因此：

```text
Target Weight != Actual Portfolio Weight
```

Day 4 只产生 Target Weight。

以下内容全部留给 Day 5：

```text
Execution
Actual Position
Weight Drift
Turnover
Transaction Cost
Slippage
Return
PnL
```

---

# 4. Cross-Sectional Selection

AlphaForge 使用 **Cross-Sectional Ranking**。

在某一个 rebalance date，只比较当天不同股票之间的 Factor。

例如：

```text
2024-01-12

Stock    Momentum
A        0.30
B        0.20
C        0.05
D       -0.03
E       -0.12
```

排序逻辑：

```text
Same Date
→ Compare Stocks
→ Rank Factor
→ Assign Quantiles
→ Select Q5
```

概念上：

```text
Rank(i, t) = RankAcrossStocks(Factor(i, t))
```

这里比较的是：

```text
同一个 date
不同 stocks
```

不能把：

```text
Stock A 过去五年
Stock B 过去五年
Stock C 过去五年
```

所有 observations 混在一起排序。

这是典型的：

> Cross-Sectional Portfolio Construction

---

# 5. Reusing Day 3 Quantile Semantics

Day 3 已经实现：

```text
Factor
→ Cross-Sectional Rank
→ Q1 / Q2 / Q3 / Q4 / Q5
```

Day 4 继续使用相同的 quantile semantics：

```text
Q5
→ Selected
```

因此：

```text
Research Q5 == Portfolio Q5
```

这样 Factor Research 和 Portfolio Construction 不会使用两套不同的定义。

---

# 6. Factor Ties

如果多个股票拥有相同 Factor value，AlphaForge 延续 Day 3 的处理方式：

> 不为了强制得到严格 20% 的股票数量而人为拆分 ties。

理论上，如果当天有 300 只有效股票：

```text
300 × 20% = 60 stocks
```

但实际 selected count 不要求始终严格等于 60。

例如可能出现：

```text
58
59
60
```

这样可以避免为了凑固定数量而任意拆分具有相同 Factor value 的股票，同时保持：

```text
Research Semantics == Portfolio Semantics
```

---

# 7. Weekly Rebalance

Factor 每个 trading day 都可以变化：

```text
Factor Frequency = Daily
```

但 Portfolio 不需要每天交易。

当前 baseline：

```text
Portfolio Rebalance = Weekly
```

例如：

```text
Monday       factor changes
Tuesday      factor changes
Wednesday    factor changes
Thursday     factor changes
Friday       portfolio rebalance decision
```

Portfolio 只在 rebalance date 重新执行：

```text
Factor
→ Rank
→ Select Q5
→ New Target Weight
```

因此：

```text
Factor Frequency != Portfolio Rebalance Frequency
```

这是 Portfolio Construction 中非常重要的区别。

---

# 8. Global Trading Calendar

Weekly rebalance 不能简单实现成：

```text
每个 symbol 每 5 个 observations rebalance
```

因为当前 production dataset 是 **Unbalanced Panel**。

不同股票可能拥有不同数量的 observations。

如果每只股票使用自己的 observation count：

```text
Stock A → Friday rebalance
Stock B → Thursday rebalance
Stock C → Monday rebalance
```

就会产生错误的 Portfolio Timing。

因此 AlphaForge 首先建立统一的：

```text
Global Market Trading Dates
```

所有股票共享同一套 Portfolio Calendar。

---

# 9. Weekly Rebalance Date

AlphaForge 将：

> 每个 calendar week 中 dataset 实际存在的最后一个 global trading date

定义为该周的 rebalance decision date。

正常交易周：

```text
Mon
Tue
Wed
Thu
Fri  ← Rebalance
```

如果 Friday 因节假日不存在：

```text
Mon
Tue
Wed
Thu  ← Rebalance
```

逻辑等价于：

```text
Global Trading Dates
→ Group By Calendar Week
→ Max(Date)
```

因此 schedule 根据真实 market dates 决定，而不是硬编码 Friday。

---

# 10. Missing Factor

如果某股票在 rebalance date：

```text
factor = NaN
```

则当前没有有效 signal。

处理逻辑：

```text
factor = NaN
→ Not Eligible
→ signal = 0
→ target_weight = 0
```

Quantile ranking 只使用：

```text
factor != NaN
```

的 eligible stocks。

Week 1 暂时不进一步处理：

- Suspension
- Limit Up / Limit Down
- ST
- IPO Eligibility
- Historical Index Membership

这些属于后续 Data Quality / Robustness 阶段。

---

# 11. Complete Global-Date × Symbol Panel

原始 OHLCV 数据是 Unbalanced Panel：

```text
某些 date × symbol observations 不存在
```

Portfolio Layer 将其显式扩展为：

```text
Global Dates × Symbols
```

当前 production：

```text
1,212 trading dates × 300 symbols = 363,600 rows
```

因此 Portfolio dataset：

```text
rows = 363,600
```

即使某股票某一天缺失原始 observation，仍然会保留：

```text
date        symbol    factor
2024-01-12  S09       NaN
```

---

# 12. Why Missing Symbols Must Be Explicit

假设上一次 rebalance：

```text
S09
signal = 1
target_weight > 0
```

如果下一次 rebalance 时 S09 的数据行完全不存在，而 Portfolio Layer 直接使用原始 Unbalanced Panel，则旧 target 可能被错误地继续 carry。

完整 panel 会显式产生：

```text
S09
factor = NaN
```

因此新的 rebalance decision 可以正确得到：

```text
factor = NaN
→ signal = 0
→ target_weight = 0
```

这样可以防止旧 target 被错误延续。

这是重要的：

> Symbol / Date Alignment Correctness

---

# 13. Carry Target Between Rebalances

`signal` 和 `target_weight` 只在 weekly rebalance date 更新。

两个 rebalance dates 之间，继续保留上一次 Portfolio Decision。

例如 Friday：

```text
A = 50%
B = 50%
```

则 current target panel 可以表示为：

```text
Friday       A 50%    B 50%
Monday       A 50%    B 50%
Tuesday      A 50%    B 50%
Wednesday    A 50%    B 50%
Thursday     A 50%    B 50%
```

直到下一次 rebalance。

但这里非常重要：

```text
Carry Forward Target != Daily Rebalance
```

它只表示：

> 当前有效 Portfolio Target 没有发生变化。

并不表示每天都进行交易，把 Actual Weight 调回 Target Weight。

---

# 14. Portfolio API

核心 API：

```python
build_long_only_top_quantile_portfolio(
    df,
    factor_col,
    n_quantiles=5,
)
```

输入至少包含：

```text
date
symbol
factor
```

主要输出：

```text
date
symbol
factor
is_rebalance
signal
target_weight
```

---

## `factor`

当天的 Factor value。

Factor 可以每天变化。

---

## `is_rebalance`

表示该日期是否为 Portfolio Rebalance Decision Date。

```text
True
→ Generate New Signal / Target

False
→ Keep Current Target
```

---

## `signal`

当前有效 binary selection：

```text
1 = Selected
0 = Not Selected
```

---

## `target_weight`

当前策略希望持有的 Portfolio Allocation。

它是 Target State，而不是 Actual Trading Position。

---

# 15. Timing Semantics

Day 4 的时间逻辑严格停在：

```text
factor(t)
→ signal(t)
→ target_weight(t)
```

Day 4 **不执行 execution shift**。

也就是说不会在 Portfolio Builder 内部直接做：

```text
target(t)
→ position(t+1)
```

因为：

```text
Portfolio Construction
```

和：

```text
Execution / Backtesting
```

属于不同层。

Day 5 才会定义：

```text
Decision Time
→ Execution Time
→ Position
→ Return Accounting
```

---

# 16. Look-Ahead Boundary

假设 Factor 使用日期 `t` 的 close：

```text
close(t)
→ factor(t)
→ signal(t)
→ target(t)
```

那么不能同时假设：

```text
position(t)
```

已经根据这个 signal 完成交易。

否则相当于：

> 先看到当天收盘信息，再假设自己已经在当天相同的 close 完成交易。

这会造成 Timing Inconsistency，甚至 Look-Ahead Bias。

因此完整逻辑必须满足：

```text
Information at t
→ Decision at t
→ Execution after t
→ Position after execution
```

具体 Execution Convention 留到 Day 5 定义。

---

# 17. Production Results

运行：

```bash
uv run python scripts/run_portfolio.py
```

Production dataset：

```text
rows: 363,600
symbols: 300
date range: 2021-01-04 to 2025-12-31
```

Weekly rebalance：

```text
rebalance count: 256
first rebalance date: 2021-01-08
last rebalance date: 2025-12-31
```

Selected stock count：

```text
min / median / max = 0 / 59 / 60
```

其中：

```text
min = 0
```

来自 dataset 初期 Momentum 尚未满足 20-day lookback：

```text
factor = NaN
→ no eligible stocks
→ no active portfolio
```

并不是 Portfolio Construction bug。

---

# 18. Target Weight Sanity

Production：

```text
target weight min: 0.00000000
target weight max: 0.01851852
negative weight count: 0
```

最大 target weight：

```text
0.01851852 ≈ 1 / 54
```

表示某些 rebalance date 实际选中了约 54 只 eligible stocks。

所有 active portfolio dates：

```text
cross-sectional weight sum

min = 1.000000000000
max = 1.000000000000
```

因此：

```text
sum(TargetWeight(i, t)) = 1
```

Production：

```text
non-unit active dates = 0
```

---

# 19. Correctness Tests

运行：

```bash
uv run pytest tests/test_portfolio.py tests/test_quantiles.py tests/test_ranking.py
```

结果：

```text
38 passed in 0.69s
```

主要覆盖以下 Quant Correctness。

---

## 19.1 Cross-Sectional Selection

验证：

```text
Same Date
→ Compare Stocks
→ Select Q5
```

不会跨日期 pooling。

---

## 19.2 Global Weekly Rebalance

验证：

```text
One Calendar Week
→ One Global Rebalance Decision
```

同时验证 Friday 缺失时：

```text
Last Available Trading Date
```

成为 rebalance date。

---

## 19.3 No Daily Reselection

即使非 rebalance date：

```text
factor ranking changes dramatically
```

当前：

```text
signal
target_weight
```

也不会发生变化。

直到下一个 weekly rebalance 才更新 Portfolio。

---

## 19.4 Portfolio Invariants

Long-only：

```text
TargetWeight(i, t) >= 0
```

Fully invested：

```text
sum(TargetWeight(i, t)) = 1
```

同时验证：

```text
Selected
→ Equal Weight

Unselected
→ Weight = 0
```

---

## 19.5 Missing Factor

验证：

```text
factor = NaN
→ signal = 0
→ target_weight = 0
```

---

## 19.6 Missing Symbol at New Rebalance

如果某股票：

```text
previous target > 0
```

但在新的 rebalance date 缺少 observation：

```text
new factor = NaN
→ new signal = 0
→ new target = 0
```

旧 target 不会被错误延续。

---

# 20. Research Return vs Strategy PnL

Day 3 的 Quantile Analysis：

```text
factor(t)
→ Q1 ... Q5
→ forward return
```

回答：

> Factor 的不同横截面分组未来收益是否存在统计差异？

这是 **Factor Research**。

Day 4：

```text
factor(t)
→ signal(t)
→ target_weight(t)
```

回答：

> 如果使用这个 Factor 构建 Portfolio，希望买谁以及买多少？

这是 **Portfolio Construction**。

因此 Day 3 的：

```text
Q5 Mean Forward Return
```

不能直接当成：

```text
Strategy Return
```

真正的 Strategy PnL 必须经过：

```text
Target
→ Execution
→ Position
→ Turnover
→ Transaction Cost
→ Return Accounting
→ PnL
```

---

# 21. Why Equal Weight?

AlphaForge Week 1 使用最简单的 Equal Weight Portfolio，而不是复杂 Optimizer。

原因是保持 baseline：

```text
Simple
Correct
Explainable
```

如果现在加入：

- Mean-Variance Optimization
- Risk Parity
- Volatility Scaling
- Sector Neutralization
- Beta Neutralization
- Market-Cap Weighting

最终 performance 就可能同时来自：

```text
Factor
+
Portfolio Optimizer
```

从而很难判断 Factor 本身的效果。

因此当前遵循：

```text
Simple Correct Python
→ Production Run
→ Profiling
→ Optimize Real Bottlenecks
```

---

# 22. Key Interview Takeaways

## Factor != Signal

Factor 描述股票特征。

Signal 决定是否选择股票。

---

## Signal != Target Weight

Signal 决定：

> 买谁。

Target Weight 决定：

> 希望买多少。

---

## Target Weight != Actual Position

Target 表示策略目标。

Position 表示执行后的真实持仓状态。

---

## Factor Frequency != Rebalance Frequency

Factor 可以 Daily 更新。

Portfolio 可以 Weekly Rebalance。

---

## Portfolio Uses a Global Market Calendar

Cross-Sectional Portfolio 必须基于共同市场时间轴。

不能让每只股票拥有独立的 rebalance calendar。

---

## Carry Forward Target != Daily Rebalance

Forward-filled Target 只是当前 Portfolio Target State。

真正是否发生交易必须由 Execution Schedule 决定。

---

# 23. Day 4 Result

当前 AlphaForge：

```text
Day 1 — Data
DONE

Day 2 — Factors
DONE

Day 3 — Factor Research
DONE

Day 4 — Portfolio
DONE
```

已经完成：

```text
Market Data
→ Factor
→ Research
→ Signal
→ Weekly Target Portfolio
```

---

# Next — Day 5 Backtest

下一阶段实现：

```text
Target Portfolio
→ Execution
→ Actual Position
→ Weight Drift
→ Turnover
→ Transaction Cost
→ Slippage
→ Portfolio Return
→ Cumulative PnL
```

Day 5 的核心 correctness 问题：

```text
Decision Timing
Execution Timing
Return Indexing
Actual Position State
Weekly Rebalance
Turnover Accounting
Transaction Cost
```

继续保持：

> **Correctness > Return**