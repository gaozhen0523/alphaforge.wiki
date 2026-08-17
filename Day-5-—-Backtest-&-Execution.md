# Day 5 — Backtest & Execution

## 1. Goal

Day 5 将 Day 4 产生的 `target_weight` 转换成真正可交易的 portfolio simulation：

```text
Target Weight
→ Execution
→ Actual Position
→ Weight Drift
→ Turnover
→ Transaction Cost / Slippage
→ Portfolio Return
→ NAV / PnL
```

核心目标不是模拟复杂交易所细节，而是保证：

* execution timing 正确
* 不产生 look-ahead bias
* `target_weight` 与 actual portfolio state 分离
* 正确处理 weight drift
* turnover 基于真实 pre-trade position
* transaction cost / slippage 与真实交易量挂钩
* return 与 NAV accounting 自洽

Day 5 是整个 pipeline 从：

```text
Factor Research
```

真正进入：

```text
Tradable Strategy Simulation
```

的关键一步。

---

# 2. Target Weight vs Actual Weight

Day 4 输出：

```text
target_weight
```

表示策略希望持有的目标配置。

它不是当前账户里的真实权重。

例如某次 rebalance 后目标为：

```text
A    50%
B    50%
```

如果之后：

```text
A return = +10%
B return = 0%
```

虽然没有发生任何交易，实际权重仍然会发生变化。

A 的新权重：

```math
w_A
=
\frac{0.5(1+0.10)}
{0.5(1+0.10)+0.5}
=
52.38\%
```

B 的新权重：

```math
w_B
=
\frac{0.5}
{0.5(1+0.10)+0.5}
=
47.62\%
```

因此：

```text
Target:
A    50%
B    50%

Actual:
A    52.38%
B    47.62%
```

这种由于资产价格变化导致的权重变化称为：

**Weight Drift**

所以：

> Carry-forward target does not imply daily rebalance.

非 rebalance 日不会为了维持 equal weight 而重新交易。

---

# 3. Why Weight Drift Matters

如果把 Day 4 forward-filled `target_weight` 直接当作每天的真实持仓：

```text
Monday      50% / 50%
Tuesday     50% / 50%
Wednesday   50% / 50%
```

就等价于假设：

> 每一天收盘都自动交易，把已经 drift 的 portfolio 重新调回 target。

这会人为制造大量交易，并错误计算：

* turnover
* transaction cost
* slippage
* portfolio return
* NAV

因此 Day 5 必须单独维护 actual portfolio state。

---

# 4. Execution Timing

Backtest 使用明确的：

**next-global-trading-date close execution**

时间逻辑：

```text
factor(t)
→ signal(t)
→ target_weight(t)
→ execute at close(t+1)
```

这里的 `t+1` 表示：

> 下一个 global trading date

而不是某个 symbol 自己的下一条 available observation。

例如：

```text
Friday close:
calculate factor
→ generate target

Monday close:
execute Friday target
```

关键点在于：

```text
Friday close → Monday close
```

这一段收益在 Monday close execution 之前已经发生。

所以它必须由旧 portfolio 获得。

不能让 Monday close 才买到的新股票获得 Friday → Monday 的收益。

---

# 5. Daily Backtest Order

每天严格按照下面的状态顺序推进：

```text
previous post-trade weights
        ↓
today's asset return
        ↓
gross portfolio return
        ↓
weight drift
        ↓
pre-trade actual weights
        ↓
scheduled execution, if any
        ↓
trade weights
        ↓
turnover
        ↓
transaction cost / slippage
        ↓
post-trade actual weights
        ↓
net return / NAV
        ↓
next trading day
```

顺序不能反过来。

错误版本：

```text
generate Friday target

Monday:
install new target
→ calculate Monday return
```

如果 Monday return 定义为：

```text
Friday close → Monday close
```

这会让 Monday close 才建立的新 position 获得已经发生的收益。

这是典型的：

**Look-Ahead Bias**

---

# 6. Asset Return

使用 close-to-close return：

```math
r_{i,t}
=
\frac{P_{i,t}}
{P_{i,t-1}}
-1
```

其中：

* `P_{i,t}`：symbol `i` 在 date `t` 的 marked close
* `r_{i,t}`：previous global close 到当前 global close 的收益

Backtest 中的 return timing 可以理解为：

```text
close(t-1)
→ close(t)
```

---

# 7. Missing Observation / Marking

原始数据是 unbalanced panel。

某个 symbol 在某个 global trading date 可能没有 observation。

Week 1 使用简单的：

**Past-Only Forward-Fill Marking**

流程：

```text
Observed Close
→ forward fill using past observations only
→ calculate close-to-close return
```

例如：

```text
Date       Observed Close    Marked Close    Return

Monday     10                10              -
Tuesday    missing           10              0%
Wednesday  11                11              10%
```

因此：

Tuesday：

```math
r_{Tue}
=
\frac{10}{10}-1
=
0
```

Wednesday：

```math
r_{Wed}
=
\frac{11}{10}-1
=
10\%
```

这里仅使用历史 observation 做 forward fill。

不会使用：

```text
backfill
```

因此不存在用未来价格填补过去日期的问题。

---

# 8. Missing Observation Assumption

当前设计相当于：

> 如果某一天股票没有新的 observation，则先按上一 observed close mark portfolio。

下一次新的 close 出现时，再一次性体现累计价格变化。

这是 portfolio accounting 的简化处理。

Week 1 尚未模拟：

* trading halt
* suspension
* limit-up / limit-down
* 无法成交
* bid / ask spread
* liquidity
* market impact
* volume participation

因此当前 execution model 是：

**Idealized Close Execution**

这是已知 limitation，而不是 backtest bug。

---

# 9. Gross Portfolio Return

设上一交易日交易后的真实股票权重为：

```math
w^{post}_{i,t-1}
```

今天股票收益为：

```math
r_{i,t}
```

则今天 portfolio gross return 为：

```math
R^{gross}_t
=
\sum_i
w^{post}_{i,t-1}
r_{i,t}
```

注意这里使用的是：

```text
previous post-trade actual weights
```

而不是：

```text
target_weight
```

这是 actual portfolio accounting 的基础。

---

# 10. Cash Weight

当前实现不需要在 position panel 中显式创建一个 `CASH` symbol。

股票权重之和小于 1 时：

```math
w_{cash,t}
=
1-\sum_i w_{i,t}
```

剩余部分自动视为 cash。

Week 1 默认：

```math
r_{cash}=0
```

因此 portfolio 可以自然支持：

```text
100% cash
→ partially invested
→ fully invested
→ cash
```

而无需显式增加 cash instrument。

---

# 11. Weight Drift Formula

今天市场收益发生后、交易发生前：

```math
w^{pre}_{i,t}
=
\frac{
w^{post}_{i,t-1}(1+r_{i,t})
}{
1+R^{gross}_t
}
```

其中：

* `post-trade weight(t-1)`：昨天交易完成后的实际持仓
* `pre-trade weight(t)`：今天市场涨跌发生后、交易前的实际持仓

状态变化：

```text
posttrade_weight(t-1)
        ↓
asset return(t)
        ↓
pretrade_weight(t)
```

这就是 weight drift。

---

# 12. Weight Drift Example

假设：

```text
A    50%
B    50%
```

今天：

```text
A    +10%
B      0%
```

portfolio gross return：

```math
R^{gross}
=
0.5(0.10)+0.5(0)
=
5\%
```

A 的 pre-trade weight：

```math
w^{pre}_A
=
\frac{0.5(1.10)}
{1.05}
=
52.38\%
```

B：

```math
w^{pre}_B
=
\frac{0.5}
{1.05}
=
47.62\%
```

没有交易，但实际 portfolio 已经变成：

```text
A    52.38%
B    47.62%
```

---

# 13. Decision vs Execution

Day 4 使用显式字段：

```text
is_rebalance
```

表示：

> 当前日期是否是 weekly portfolio decision date。

例如：

```text
Friday:
is_rebalance = True
```

因为采用 one-global-date execution lag：

```text
Monday:
is_execution = True
```

即：

```text
decision(t)
→ execution(t+1 global trading date)
```

---

# 14. Why Explicit Rebalance Event Is Necessary

不能通过：

```text
target(t) != target(t-1)
```

判断是否应该交易。

假设连续两周选中的股票完全一样：

```text
Week 1 target:
A 50%
B 50%

Week 2 target:
A 50%
B 50%
```

由于中间一周的 price movement，实际持仓可能已经 drift 成：

```text
A 55%
B 45%
```

第二个 weekly rebalance date 虽然 target 没变：

```text
50% / 50%
```

仍然需要把 actual portfolio 调回 target。

所以：

```text
rebalance event
```

和：

```text
target vector changed
```

不是同一个概念。

---

# 15. Execution Target

如果今天 `t` 是 execution date：

```math
w^{exec-target}_{i,t}
=
w^{target}_{i,t-1}
```

即：

```text
previous global trading date target
→ today's execution target
```

例如：

```text
Friday target
→ Monday execution target
```

---

# 16. Non-Execution Day

如果今天没有 execution event：

```text
trade_weight = 0

gross_traded_weight = 0

turnover = 0

transaction_cost = 0

slippage_cost = 0
```

同时：

```text
posttrade_weight
=
pretrade_weight
```

也就是说：

> Market move 改变 actual weights，但没有 scheduled execution 就不交易。

---

# 17. Trade Weight

执行时，实际需要交易的 weight 为：

```math
\Delta w_{i,t}
=
w^{exec-target}_{i,t}
-
w^{pre}_{i,t}
```

这里比较的是：

```text
execution target
vs
pre-trade actual weight
```

而不是：

```text
new target
vs
previous target
```

---

# 18. Trade Example

假设 Monday close execution 前：

```text
Pre-Trade:

A    51.63%
B    48.37%
C     0.00%
```

Friday 产生的 target：

```text
Execution Target:

A     0%
B    50%
C    50%
```

则：

```math
\Delta w_A
=
0-51.63\%
=
-51.63\%
```

```math
\Delta w_B
=
50\%-48.37\%
=
1.63\%
```

```math
\Delta w_C
=
50\%-0
=
50\%
```

因此：

```text
Sell A    51.63%
Buy B      1.63%
Buy C     50.00%
```

---

# 19. Gross Traded Weight

股票交易总 notional 相对于 pre-trade NAV 的比例定义为：

```math
GrossTradedWeight_t
=
\sum_i
|\Delta w_{i,t}|
```

上述例子：

```math
GrossTradedWeight
=
51.63\%
+
1.63\%
+
50\%
=
103.26\%
```

这个量主要用于：

```text
transaction cost
slippage
```

计算。

---

# 20. Turnover

Turnover 使用包含 cash leg 的 half-L1 定义。

Cash weight：

```math
w_{cash}
=
1-\sum_i w_i
```

因此：

```math
Turnover_t
=
\frac{1}{2}
\left(
\sum_i |\Delta w_{i,t}|
+
|\Delta w_{cash,t}|
\right)
```

---

# 21. Turnover Example — Fully Invested Rebalance

假设：

```text
Sell stocks    50%
Buy stocks     50%
```

则：

```math
GrossTradedWeight
=
100\%
```

由于交易前后都 fully invested：

```math
\Delta w_{cash}=0
```

因此：

```math
Turnover
=
\frac12
(100\%+0)
=
50\%
```

含义可以理解为：

> 50% 的 portfolio capital 被重新配置。

---

# 22. Turnover Example — Cash to Stocks

初始：

```text
Cash      100%
Stocks      0%
```

第一次建仓：

```text
Cash        0%
Stocks    100%
```

股票交易：

```math
GrossTradedWeight=100\%
```

Cash change：

```math
|\Delta w_{cash}|
=
100\%
```

因此：

```math
Turnover
=
\frac12
(100\%+100\%)
=
100\%
```

所以第一次完整建仓的 turnover 是 100%，而不是 50%。

---

# 23. Gross Traded Weight vs Turnover

两者含义不同。

### Gross Traded Weight

```math
GrossTradedWeight
=
\sum_i |\Delta w_i|
```

表示：

> 实际股票交易 notional / portfolio NAV

主要用于：

* transaction cost
* slippage
* execution volume

---

### Turnover

```math
Turnover
=
\frac12
\left(
\sum_i |\Delta w_i|
+
|\Delta w_{cash}|
\right)
```

表示：

> portfolio capital reallocation 程度

因此：

```text
gross_traded_weight
!=
turnover
```

---

# 24. Transaction Cost Model

Week 1 使用简单的 linear bps model。

Baseline：

```text
transaction_cost_bps = 5
slippage_bps         = 5
```

一个 basis point：

```math
1\text{ bps}
=
0.0001
```

因此：

```math
5\text{ bps}
=
0.0005
```

---

# 25. Transaction Cost

Transaction cost：

```math
TC_t
=
GrossTradedWeight_t
\times
\frac{
transaction\_cost\_bps
}{
10000
}
```

例如：

```text
gross_traded_weight = 1.0
transaction cost    = 5 bps
```

则：

```math
TC
=
1.0
\times
\frac{5}{10000}
=
0.0005
```

即：

```text
0.05% NAV
```

---

# 26. Slippage

Slippage：

```math
SC_t
=
GrossTradedWeight_t
\times
\frac{
slippage\_bps
}{
10000
}
```

总成本：

```math
C_t
=
TC_t
+
SC_t
```

Baseline 5 bps + 5 bps 时：

```math
C_t
=
GrossTradedWeight_t
\times
0.001
```

即每 100% gross traded notional 对应 10 bps 的总 execution drag。

---

# 27. Why Cost Uses Gross Traded Weight

Cost 根据：

```text
stock traded notional
```

计算，而不是根据 turnover。

原因是：

> Cash leg 是 portfolio accounting 中的资金变化，但并不是额外的一笔股票交易。

因此：

```text
Cost base:
gross_traded_weight
```

而：

```text
Turnover:
capital reallocation metric
```

---

# 28. Gross Return → Net Return

假设上一交易日 NAV：

```math
NAV_{t-1}
```

今天市场涨跌后：

```math
NAV^{pre}_t
=
NAV_{t-1}
(1+R^{gross}_t)
```

如果今天发生交易，扣除 cost：

```math
NAV_t
=
NAV^{pre}_t
(1-C_t)
```

因此：

```math
NAV_t
=
NAV_{t-1}
(1+R^{gross}_t)
(1-C_t)
```

---

# 29. Net Return

Daily net return 为：

```math
R^{net}_t
=
(1+R^{gross}_t)
(1-C_t)
-1
```

当前实现使用完整 multiplicative accounting。

不是简单：

```math
R^{net}_t
=
R^{gross}_t-C_t
```

虽然 cost 很小时：

```math
R^{net}_t
\approx
R^{gross}_t-C_t
```

但精确实现没有增加额外复杂度，因此直接使用 multiplicative form。

---

# 30. NAV

初始：

```math
NAV_0=1
```

每天：

```math
NAV_t
=
NAV_{t-1}
(1+R^{net}_t)
```

累计到最终日期：

```math
NAV_T
=
\prod_{t=1}^{T}
(1+R^{net}_t)
```

---

# 31. Cumulative PnL

使用 normalized NAV，因此：

```math
CumulativePnL_t
=
NAV_t-1
```

例如：

```text
Ending NAV = 1.67713085
```

则：

```math
CumulativePnL
=
1.67713085-1
=
0.67713085
```

即：

```text
67.713085%
```

---

# 32. Cost Modeling Assumption

当前 MVP 中：

```text
execute target
→ normalized post-trade weights exactly equal target
→ cost deducted from portfolio NAV
```

也就是说：

> Cost 作为 portfolio-level NAV drag 处理。

没有进一步模拟：

```text
交易手续费占用 cash
→ 导致无法精确买到 target
```

例如 target 是：

```text
A 50%
B 50%
```

当前实现仍然让 post-trade normalized weights 精确保持：

```text
50% / 50%
```

同时单独降低 NAV。

---

# 33. Why This Simplification Is Acceptable

更真实的 execution engine 可以显式维护：

* shares
* cash balance
* execution price
* fees
* position value
* partial fills
* bid / ask
* post-cost sizing

但 Week 1 的重点是：

```text
timing
drift
turnover
cost
return
NAV
```

而不是构建 broker simulator。

因此当前设计在保持 accounting clarity 的同时避免过度工程化。

---

# 34. Position Panel

Backtest 返回完整的：

```text
global trading date × symbol
```

position panel。

核心字段：

```text
date
symbol
asset_return
target_weight
execution_target_weight
pretrade_weight
trade_weight
posttrade_weight
is_rebalance
is_execution
```

---

# 35. Position State Relationship

核心状态关系：

```text
target_weight(t-1)
        ↓
next global trading date
        ↓
execution_target_weight(t)
```

以及：

```text
posttrade_weight(t-1)
        ↓
asset_return(t)
        ↓
pretrade_weight(t)
```

如果有 execution：

```text
pretrade_weight(t)
        ↓
trade
        ↓
posttrade_weight(t)
```

如果没有 execution：

```text
posttrade_weight(t)
=
pretrade_weight(t)
```

---

# 36. Daily Portfolio Summary

Backtest 同时返回 daily summary。

每个 trading date 一行：

```text
date
is_execution
gross_return
gross_traded_weight
turnover
transaction_cost
slippage_cost
total_cost
net_return
nav
cumulative_pnl
```

这个 daily summary 将直接作为 Day 6 Analytics 的输入。

---

# 37. Example Timeline

假设 Thursday close：

```text
Actual Position:

A    50%
B    50%
C     0%
```

Friday：

```text
A    +10%
B      0%
```

Friday close 后 drift：

```text
A    52.38%
B    47.62%
C     0%
```

同时 Friday close 产生新 target：

```text
A     0%
B    50%
C    50%
```

但不立即执行。

---

Monday：

先让旧 position 获得：

```text
Friday close → Monday close
```

的收益。

假设：

```text
A    -2%
B    +1%
C    +4%
```

因为 Friday target 尚未执行：

```text
C 的 +4%
```

不能进入 portfolio return。

Monday close market move 后：

```text
Pre-Trade:

A    51.63%
B    48.37%
C     0%
```

然后才执行 Friday target：

```text
Execution Target:

A     0%
B    50%
C    50%
```

交易：

```text
A   -51.63%
B    +1.63%
C   +50.00%
```

Monday close 之后：

```text
Post-Trade:

A     0%
B    50%
C    50%
```

新的 B/C portfolio 从：

```text
Monday close → Tuesday close
```

开始承担收益。

---

# 38. No Look-Ahead Test

Day 5 最关键的 correctness test：

```text
Friday decision:
Buy C

Monday:
C +100%
```

因为 C 直到 Monday close 才被买入：

```text
Friday close → Monday close
```

这段 C return 不允许进入 portfolio return。

只有：

```text
Monday close → Tuesday close
```

之后 C 的 return 才属于新 portfolio。

---

# 39. Weight Drift Test

初始：

```text
A    50%
B    50%
```

市场：

```text
A    +10%
B      0%
```

无 execution。

正确结果：

```text
A    52.38095%
B    47.61905%
```

同时：

```text
trade_weight = 0
gross_traded_weight = 0
turnover = 0
cost = 0
```

---

# 40. Pre-Trade Turnover Test

Turnover 必须基于：

```text
pretrade_weight
```

而不是：

```text
previous target
```

因为两个 rebalance dates 之间 portfolio 已经发生 drift。

正确逻辑：

```text
previous target
        ↓
market moves
        ↓
actual portfolio drifts
        ↓
new target vs actual pre-trade position
        ↓
trade
```

---

# 41. Initial Cash Test

初始状态：

```text
Cash      100%
Stocks      0%
```

第一次执行：

```text
Stocks    100%
Cash        0%
```

验证：

```text
gross_traded_weight = 1.0
turnover = 1.0
```

并产生正确 transaction cost 和 slippage。

---

# 42. No Daily Rebalance Test

假设 target 在多天内 carry forward：

```text
Monday      A 50% / B 50%
Tuesday     A 50% / B 50%
Wednesday   A 50% / B 50%
```

如果 Tuesday / Wednesday 没有 scheduled execution：

```text
trade = 0
```

即使 actual weights 已经 drift。

这保证：

> Forward-filled target is a strategy state, not a daily trading instruction.

---

# 43. Missing Observation Test

例如：

```text
Monday      close = 10
Tuesday     missing
Wednesday   close = 11
```

正确 marked close：

```text
Monday      10
Tuesday     10
Wednesday   11
```

正确 return：

```text
Tuesday      0%
Wednesday   10%
```

并验证：

> 不使用未来 Wednesday close 填充 Tuesday。

---

# 44. Production Dataset

Production 数据：

```text
Universe:
CSI300 frozen current-membership snapshot

Symbols:
300

Date range:
2021-01-04 → 2025-12-31

Global trading dates:
1,212
```

Portfolio panel：

```text
1,212 × 300
=
363,600 rows
```

---

# 45. Production Backtest Result

Production runner：

```bash
uv run python scripts/run_backtest.py
```

输出：

```text
Production backtest

position rows: 363,600
symbols: 300
date range: 2021-01-04 to 2025-12-31

decision count: 256
execution count: 255
```

---

# 46. Why 256 Decisions but 255 Executions

最后一个 decision date 位于 dataset 最后一个 global trading date。

由于 execution contract 是：

```text
decision(t)
→ execute(t+1)
```

最后一个 decision 后已经没有：

```text
next global trading date
```

因此：

```text
256 decisions
→ 255 executions
```

这是正确 timing。

不是 bug。

---

# 47. Production Trading Statistics

Gross traded weight：

```text
total: 186.24369232
mean:    0.15366641
max:     1.37753248
```

Turnover：

```text
total: 93.62184616
mean:   0.07724575
max:    1.00000000
```

其中：

```text
mean
```

是对所有 trading dates 的 daily mean。

包括大量非 execution dates 的 0 turnover。

---

# 48. Production Cost Load

Transaction cost load：

```text
0.09312185
```

Slippage cost load：

```text
0.09312185
```

这里的数字表示：

> daily cost rate 的简单求和。

不能直接理解为：

```text
final NAV 被降低 9.31%
```

因为不同日期 cost rate 对应的是不同的 pre-trade NAV。

---

# 49. Production Performance

Gross cumulative return：

```text
102.06138410%
```

Net cumulative return：

```text
67.71308486%
```

Ending NAV：

```text
1.67713085
```

因此：

```math
CumulativePnL
=
1.67713085-1
=
67.713085\%
```

---

# 50. Gross vs Net Performance

Gross return：

```text
+102.06%
```

Net return：

```text
+67.71%
```

两者差距明显。

这说明交易成本对高-turnover portfolio 可以产生显著影响。

可以概括为：

> A strategy can look substantially better before execution costs than after realistic trading frictions.

这也是 Quant backtesting 中不能只看 factor return 或 gross strategy return 的原因。

---

# 51. Important Interpretation

当前结果不能直接解释成：

```text
Momentum generated 102% alpha
```

原因是当前 portfolio：

* long-only
* fully invested
* CSI300 current-member universe
* 没有 market-neutral hedge
* 没有 benchmark subtraction

因此 strategy return 中包含大量：

```text
market beta
```

---

# 52. Relation to Day 3 Research

Day 3 中 Momentum 的 1-step Mean IC：

```text
Mean IC ≈ -0.0143
```

本身并没有显示很强的稳定 predictive power。

但 Day 5 long-only portfolio 仍然可能获得正收益。

原因之一是：

```text
long-only portfolio return
=
market exposure
+
factor tilting effect
```

所以：

```text
positive portfolio return
```

并不自动意味着：

```text
positive factor alpha
```

---

# 53. Benchmark Requirement

后续如果要进一步讨论 alpha，需要比较：

```text
Strategy
vs
Equal-Weight Universe
vs
CSI300 Benchmark
```

才能讨论：

* excess return
* tracking error
* information ratio
* alpha
* factor contribution

但这不属于 Day 5 的核心 scope。

Week 1 当前目标仍然是：

> Correctness > Return

---

# 54. Core API

核心 Backtest API：

```python
run_backtest(
    market_data,
    portfolio,
    transaction_cost_bps=5.0,
    slippage_bps=5.0,
)
```

返回：

```text
positions
daily_summary
```

其中：

```text
positions
```

用于 position-level debugging 和 correctness。

```text
daily_summary
```

用于：

* NAV
* PnL
* turnover
* cost
* Day 6 metrics

---

# 55. Implementation Style

Day 5 保持：

```text
simple correct Python
```

而没有提前进行：

* vectorized state-machine complexity
* numba
* C++
* pybind11
* parallelism
* execution simulator abstraction

原因是 backtest 本身具有 sequential state：

```text
today's portfolio
depends on
yesterday's portfolio
```

因此先保证逻辑透明、容易 debug。

后续 Week 3 再进行 profiling。

---

# 56. Correctness Principles

Day 5 最重要的 correctness contract：

```text
1. target != actual position

2. target(t)
   executes at next global trading date close

3. old position earns return before new close execution

4. actual weights drift between rebalance dates

5. carry-forward target does not mean daily rebalance

6. trade compares target against pre-trade actual weights

7. turnover and gross traded weight are different metrics

8. cost is based on actual stock traded notional

9. net return uses multiplicative cost accounting

10. missing prices use past-only marking
```

---

# 57. Local Tests

执行：

```bash
uv run pytest tests/test_backtest.py tests/test_portfolio.py
```

结果：

```text
10 passed in 0.73s
```

测试覆盖：

* no look-ahead
* weight drift
* scheduled rebalance
* pre-trade turnover calculation
* initial cash → stock
* transaction cost
* NAV accounting
* carry-forward target does not trigger daily rebalance
* past-only missing observation marking
* final decision without execution

---

# 58. End-to-End Flow After Day 5

项目当前完整链路已经达到：

```text
Market Data
    ↓
Factors
    ↓
Forward Return / IC / Quantile Research
    ↓
Signal
    ↓
Target Portfolio
    ↓
Delayed Execution
    ↓
Actual Portfolio
    ↓
Weight Drift
    ↓
Turnover
    ↓
Transaction Cost / Slippage
    ↓
Portfolio Return
    ↓
NAV / PnL
```

---

# 59. Day 5 Summary

Day 5 完成了：

```text
Target Weight
→ Execution
→ Actual Position
→ Weight Drift
→ Turnover
→ Cost
→ Return
→ NAV
```

最终确认：

* next-global-trading-date execution
* no look-ahead
* target weight 与 actual weight 分离
* non-rebalance day weight drift
* scheduled rebalance only
* carry-forward target 不触发 daily trading
* turnover 基于 pre-trade actual position
* transaction cost / slippage 基于 gross traded notional
* cash leg 纳入 turnover
* multiplicative NAV accounting
* past-only forward-fill marking
* final decision without next-date execution 正确处理

Day 5 Backtest 已完成。

---

# 60. Next — Day 6 Analytics & Tests

Day 5 已经产生可靠的：

```text
daily gross return
daily net return
NAV
turnover
transaction cost
slippage
```

Day 6 将在这些结果上实现：

```text
Annualized Return
Annualized Volatility
Sharpe Ratio
Max Drawdown
Turnover Analytics
```

整体流程：

```text
Backtest Daily Summary
        ↓
Performance Metrics
        ↓
Strategy Analytics
```

Day 6 的重点将从：

```text
portfolio state accounting
```

转向：

```text
performance measurement
```
