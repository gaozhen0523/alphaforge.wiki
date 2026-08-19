# Day 11 — Cost Analysis

## 1. 今日目标

Day 11 主要完成：

- Transaction Cost / Slippage Sensitivity
- Turnover 对策略净收益的影响分析

这一阶段不修改策略本身，而是在完全相同的交易路径下改变交易摩擦假设，观察策略表现如何变化。

Frozen baseline 保持不变：

- Factor：`momentum_20d`
- Long-only
- Top quintile / Q5
- Equal weight
- Weekly rebalance
- Next-global-trading-date close execution
- Existing weight drift semantics
- Existing turnover semantics

Day 11 要回答的核心问题：

> 同一个 frozen strategy，在不同 transaction cost / slippage 假设下，最终还能保留多少收益？

本阶段是 **robustness / realism analysis**，不是 strategy optimization。

---

## 2. Trading Friction Model

当前 backtest 将交易摩擦拆为：

- Transaction cost
- Slippage

两者都使用简单的 linear bps model。

总交易摩擦：

```math
\text{Total Friction Bps}
=
\text{Transaction Cost Bps}
+
\text{Slippage Bps}
```

每日 cost load：

```math
C_t
=
\text{Gross Traded Weight}_t
\times
\text{Total Friction Bps}
\times
10^{-4}
```

其中 gross stock traded weight 为：

```math
\text{Gross Traded Weight}_t
=
\sum_i
\left|
w^{post}_{i,t}
-
w^{pre}_{i,t}
\right|
```

净收益继续沿用 Day 5 accounting：

```math
R_t^{net}
=
(1+R_t^{gross})(1-C_t)-1
```

NAV 更新：

```math
NAV_t
=
NAV_{t-1}(1+R_t^{net})
```

Day 11 不修改这些已有 definitions。

---

## 3. Transaction Cost 与 Slippage

虽然当前实现中二者最终都表现为 bps cost load，但金融含义不同。

### Transaction Cost

主要代表显式交易成本，例如：

- broker commission
- exchange fee
- clearing fee
- transaction tax

### Slippage

主要代表理论成交价格和实际成交价格之间的差异，例如：

- bid-ask spread
- execution delay
- liquidity
- market movement during execution

当前 AlphaForge 不建立真实 execution model。

以下内容仍然属于 out of scope：

- market impact
- liquidity model
- participation rate
- explicit bid/ask spread
- suspension tradability
- limit up / limit down
- execution algorithm

当前模型的目的不是精确模拟真实交易成本，而是分析：

> Strategy performance 对 trading friction assumption 有多敏感。

---

## 4. Cost Sensitivity Scenarios

Day 11 使用六组 friction assumptions：

| Transaction Cost | Slippage | Total Friction |
|---:|---:|---:|
| 0 bps | 0 bps | 0 bps |
| 2.5 bps | 2.5 bps | 5 bps |
| 5 bps | 5 bps | **10 bps — baseline** |
| 10 bps | 10 bps | 20 bps |
| 15 bps | 15 bps | 30 bps |
| 25 bps | 25 bps | 50 bps |

Frozen baseline：

```text
Transaction cost = 5 bps
Slippage         = 5 bps
Total friction   = 10 bps
```

不同 scenario 中只有 friction assumption 改变。

以下全部保持一致：

```text
Factor
→ Signal
→ Target Portfolio
→ Execution Schedule
→ Actual Trading Path
→ Turnover
```

因此：

```text
Gross return         不变
Gross traded weight  不变
Turnover             不变
Net return           改变
```

---

## 5. Implementation

Day 11 新增：

```python
run_cost_sensitivity(...)
summarize_turnover(...)
```

实现位置：

```text
src/alphaforge/analytics/cost_analysis.py
```

### run_cost_sensitivity()

对每一个 cost scenario，直接复用已有：

```text
run_backtest(...)
→ summarize_performance(...)
```

完整流程：

```text
Frozen Market Data
        ↓
Frozen Portfolio
        ↓
run_backtest(...)
        ↓
Existing Cost / Return Accounting
        ↓
summarize_performance(...)
        ↓
Cost Sensitivity Result
```

没有重新实现另一套 transaction cost、return 或 NAV accounting。

因此 Day 5 backtest engine 继续作为：

> execution / turnover / cost / PnL 的 single source of truth。

---

## 6. Cost Sensitivity Output

Production runner 生成：

```text
outputs/baseline/cost_sensitivity.csv
```

主要字段：

```text
transaction_cost_bps
slippage_bps
total_friction_bps

annualized_return
annualized_volatility
sharpe
max_drawdown
cumulative_return
ending_nav

gross_cumulative_return
gross_ending_nav
gross_net_cumulative_return_gap

total_gross_traded_weight
total_turnover
average_daily_turnover
annualized_turnover

total_cost_load
```

Gross ending NAV 由 daily gross return 复利：

```math
NAV_T^{gross}
=
\prod_{t=1}^{T}(1+R_t^{gross})
```

因此 gross cumulative return：

```math
R_{cum}^{gross}
=
NAV_T^{gross}-1
```

Gross 与 Net cumulative return gap：

```math
\text{Gross-Net Gap}
=
R_{cum}^{gross}
-
R_{cum}^{net}
```

需要注意：

> `gross_net_cumulative_return_gap` 是最终 gross / net performance 的差值，不等于实际支付的 transaction cost 总额。

---

## 7. Total Cost Load

代码同时记录：

```math
\text{Total Cost Load}
=
\sum_t C_t
```

这里的 `total_cost_load` 只是 daily cost rates 的 arithmetic sum。

它不能直接解释为最终 NAV 损失。

原因是交易成本会在不同日期发生，并持续影响之后的 capital base：

```text
Day 1 Cost
→ Lower NAV
→ Future Return Compounds From Lower Capital
→ Day 2 Cost
→ Lower NAV Again
→ ...
```

因此长期收益损失包含明显的 **compounding drag**。

---

## 8. Turnover Summary

Day 11 同时生成：

```text
outputs/baseline/turnover_summary.csv
```

主要统计：

```text
execution_count
total_gross_traded_weight
mean_execution_gross_traded_weight
median_execution_gross_traded_weight
max_execution_gross_traded_weight

total_turnover
average_daily_turnover
annualized_turnover
```

Baseline production result：

```text
Total turnover:             93.62184616
Total gross traded weight: 186.24369232
```

已有 Analytics：

```text
Average daily turnover ≈ 0.07725
Annualized turnover    ≈ 19.47
```

这说明五年 backtest 中存在相当明显的累计换仓。

---

## 9. Production Results

运行：

```bash
uv run python scripts/run_cost_analysis.py
```

结果：

| Total Friction | Annualized Return | Sharpe | Cumulative Return | Ending NAV |
|---:|---:|---:|---:|---:|
| 0 bps | 15.7488% | 0.7223 | 102.0614% | 2.0206 |
| 5 bps | 13.5288% | 0.6430 | 84.0912% | 1.8409 |
| **10 bps** | **11.3505%** | **0.5635** | **67.7131%** | **1.6771** |
| 20 bps | 7.1161% | 0.4041 | 39.1832% | 1.3918 |
| 30 bps | 3.0396% | 0.2443 | 15.4897% | 1.1549 |
| 50 bps | -4.6627% | -0.0757 | -20.5188% | 0.7948 |

Gross performance：

```text
Gross cumulative return: 102.06138410%
Gross ending NAV:        2.02061384
```

Frozen baseline 10 bps friction 下：

```text
Annualized return: 11.35049130%
Sharpe:             0.56351490
Cumulative return:  67.71308486%
Ending NAV:         1.67713085
```

Gross vs Net cumulative return gap：

```text
34.34829925 percentage points
```

---

## 10. Baseline Cost Impact

无交易摩擦：

```math
AnnualizedReturn_{gross}
=
15.75\%
```

Baseline 10 bps friction：

```math
AnnualizedReturn_{net}
=
11.35\%
```

因此 annualized return drag：

```math
15.75\%-11.35\%
\approx
4.40\%
```

更准确地说：

```text
约 4.40 percentage points
```

五年 cumulative return：

```text
Gross cumulative return = 102.06%
Net cumulative return   = 67.71%
```

两者差值：

```math
102.06\%-67.71\%
\approx
34.35\%
```

即：

```text
约 34.35 percentage points
```

这说明即使单次 trading friction 很小，在较高 turnover 下，长期影响仍然非常明显。

---

## 11. 为什么 10 bps 会产生明显的长期影响

Baseline：

```text
Total gross traded weight ≈ 186.24
Total turnover            ≈ 93.62
```

策略每周 rebalance，同时 actual portfolio weights 在持有期间发生 drift。

整个五年不断重复：

```text
Return
→ Weight Drift
→ Rebalance
→ Trading
→ Cost
→ Lower NAV
→ Continue Compounding
→ Next Rebalance
```

10 bps 相当于：

```math
10\text{ bps}
=
0.1\%
```

虽然单次交易摩擦很小，但在大量重复换仓和长期复利后会产生明显 performance drag。

因此：

> Small per-trade friction does not imply small long-run performance impact.

---

## 12. Gross Performance 为什么不随 Cost 改变

这是 Day 11 一个重要 correctness property。

当前 strategy 不是 cost-aware strategy。

Cost 不参与：

```text
Factor
Signal
Portfolio Construction
Execution Decision
```

因此无论：

```text
0 bps
10 bps
30 bps
50 bps
```

trading decisions 都完全相同。

Gross performance：

```math
R_{gross}^{(0bps)}
=
R_{gross}^{(10bps)}
=
R_{gross}^{(50bps)}
```

Turnover：

```math
Turnover^{(0bps)}
=
Turnover^{(10bps)}
=
Turnover^{(50bps)}
```

变化的只有：

```text
Gross Return
     ↓
Trading Friction
     ↓
Net Return
```

如果只改变 cost assumption，却发现 gross return 或 turnover 改变，则说明 implementation 出现了错误。

---

## 13. Approximate Break-Even Friction

Sensitivity results：

```text
30 bps → +3.04% annualized return
50 bps → -4.66% annualized return
```

因此 strategy 的 break-even friction 位于：

```text
30–50 bps
```

简单插值后大致位于 high-30-bps range。

约为：

```text
~38 bps
```

这里只作为 rough robustness observation。

没有进一步精确求 root，因为当前 cost model 本身只是 simplified linear friction assumption，没有必要制造类似 `37.83 bps` 的虚假精度。

核心结论：

> 当 trading friction 上升到 high-30-bps 附近时，这个 frozen strategy 的收益优势大致会被完全侵蚀。

---

## 14. Tests

Day 11 新增：

```text
tests/test_cost_analysis.py
```

覆盖四类核心 correctness。

### 14.1 Zero Cost

当：

```text
transaction cost = 0
slippage = 0
```

验证：

```math
R_t^{net}
=
R_t^{gross}
```

以及：

```math
NAV^{net}
=
NAV^{gross}
```

---

### 14.2 Higher Cost Reduces Performance

对于相同 deterministic trading path：

```text
0 bps
→ 10 bps
→ 20 bps
```

验证：

```text
Ending NAV 不增加
Cumulative Return 不增加
```

不要求 Max Drawdown 等 path-dependent metrics 严格单调。

---

### 14.3 Cost Does Not Change Trading

不同 friction assumptions 下验证：

```text
gross_traded_weight identical
turnover identical
```

保证：

> Cost sensitivity 改变的是 performance accounting，而不是 trading strategy。

---

### 14.4 Frozen Baseline Reproduction

Sensitivity 中：

```text
transaction_cost_bps = 5
slippage_bps = 5
```

必须与直接运行：

```python
run_backtest(
    ...,
    transaction_cost_bps=5.0,
    slippage_bps=5.0,
)
```

再经过现有 analytics 得到一致结果。

这样可以避免 Day 11 无意中建立第二套 cost accounting semantics。

---

## 15. Verification

本地测试：

```bash
uv run pytest tests/test_cost_analysis.py tests/test_backtest.py tests/test_analytics.py
```

结果：

```text
16 passed in 0.98s
```

Production runner：

```bash
uv run python scripts/run_cost_analysis.py
```

成功生成：

```text
outputs/baseline/cost_sensitivity.csv
outputs/baseline/turnover_summary.csv
```

---

## 16. Key Takeaways

Day 11 得到以下几个主要结论。

### 1. Gross Performance 不等于 Realizable Performance

Zero-cost：

```text
Annualized return = 15.75%
```

Frozen 10 bps friction：

```text
Annualized return = 11.35%
```

交易摩擦明显侵蚀最终收益。

### 2. Turnover 决定 Cost Sensitivity

单次 trading friction 很小，并不意味着长期影响很小。

较高 turnover 会不断累积交易成本，并通过 compounding 放大长期 performance drag。

### 3. Cost Analysis 应做 Sensitivity

单独选择一个：

```text
10 bps
```

无法判断策略是否对 cost assumption robust。

因此固定 strategy，只改变：

```text
0 / 5 / 10 / 20 / 30 / 50 bps
```

观察整个 performance curve。

### 4. Cost Sensitivity 不是 Strategy Optimization

Day 11 不根据结果修改：

- factor
- factor window
- rebalance frequency
- Q5 selection
- portfolio construction
- execution timing

避免观察结果后反向调整 baseline，产生 data snooping。

---

## 17. Final Conclusion

Frozen baseline 对交易摩擦具有明显敏感性。

```text
0 bps  → 15.75% annualized return
5 bps  → 13.53%
10 bps → 11.35%
20 bps → 7.12%
30 bps → 3.04%
50 bps → -4.66%
```

Baseline 10 bps friction 将 annualized return 从：

```text
15.75% gross
```

下降到：

```text
11.35% net
```

五年 cumulative return 从：

```text
102.06%
```

下降到：

```text
67.71%
```

因此 Day 11 的核心结论：

> 当前 frozen strategy 具有较高 turnover，因此即使 moderate transaction cost / slippage 也会形成明显的长期 compounding drag。策略在 30 bps friction 下仍保持正收益，但在 50 bps 下已经转为负收益，说明交易成本是策略从 theoretical alpha 转化为 realizable performance 时不可忽略的重要因素。

Day 11 至此完成。