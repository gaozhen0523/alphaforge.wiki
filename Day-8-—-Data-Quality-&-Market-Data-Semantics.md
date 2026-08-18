# AlphaForge Day 8 — Data Quality & Market Data Semantics

## 1. 目标

Day 8 的目标不是增加复杂的数据清洗框架，而是让 Week 1 使用的 OHLCV 数据具备更清晰的 **Data Quality contract**。

核心问题是：

> 在进入 Factor / Research / Backtest 之前，如何确认 market data 本身不会破坏 Quant correctness？

本阶段重点覆盖：

* duplicate observations
* invalid OHLCV
* missing observations
* unbalanced panel
* adjusted price semantics
* suspension / missing-data handling
* survivorship / membership bias limitation

项目继续遵循：

```text
Correctness > Return
```

---

# 2. Data Quality Layer

整体数据流程现在可以理解为：

```text
Raw Market Data
        ↓
Normalization
        ↓
Hard Validation
        ↓
Data Quality Diagnostics
        ↓
Canonical Observed OHLCV Panel
        ↓
Factor / Research / Portfolio / Backtest
```

Data Quality 被分成两类。

## 2.1 Hard Validation

Hard validation 用于发现明确违反 canonical market-data contract 的 observation。

如果发现这些问题，程序直接失败，而不是自动：

* drop
* fill
* deduplicate
* repair

原则是：

> 不应该静默修改可能影响研究结果的数据。

---

## 2.2 Diagnostics

Diagnostics 用于描述：

```text
数据是什么样的？
```

而不是判断：

```text
数据是不是一定错误？
```

例如 missing observation 可能来自：

* suspension
* IPO / listing boundary
* historical coverage boundary
* provider gap
* delisting
* 其他市场状态

因此 missing row 本身不会被当成 invalid data。

---

# 3. Canonical OHLCV Validation

核心 API：

```python
validate_ohlcv(frame)
```

当前 canonical schema：

```text
date
symbol
open
high
low
close
volume
```

---

## 3.1 `(date, symbol)` Uniqueness

每只股票在一个交易日最多只能存在一个 observation：

```text
(date, symbol) → unique
```

例如：

```text
2025-01-02  600000.SH
2025-01-02  600000.SH
```

属于 invalid data。

Duplicate observation 可能导致：

* rolling factor window 错位
* forward-return alignment 错误
* cross-sectional rank 重复股票
* portfolio selection 重复计算

因此 duplicate 是一个 **hard correctness invariant**。

---

# 4. Numeric Validation

所有 OHLCV numeric values 必须为 finite：

```text
NaN  → invalid
+inf → invalid
-inf → invalid
```

Canonical observed row 不允许缺失 OHLCV value。

注意：

```text
missing row
```

和：

```text
row exists but OHLCV = NaN
```

是两个不同概念。

本项目允许前者，但拒绝后者。

---

# 5. Price / Volume Rules

OHLC prices 必须满足：

```text
open  > 0
high  > 0
low   > 0
close > 0
```

Volume 满足：

```text
volume >= 0
```

这里没有要求：

```text
volume > 0
```

因为 zero-volume observation 可能具有真实市场语义，不应该由 schema layer 自动判定为错误。

---

# 6. OHLC Relationship Invariants

一个合法 daily bar 必须满足：

```text
low <= open <= high
low <= close <= high
```

等价于：

```text
high >= low
high >= open
high >= close

low <= open
low <= close
```

例如：

```text
open  = 10
high  = 9
low   = 8
close = 9
```

明显违反：

```text
high >= open
```

因此会被 validation 拒绝。

---

# 7. Unbalanced Panel

AlphaForge 的 Data Layer 保持：

```text
observed rows only
```

而不是强制生成：

```text
global trading dates × all symbols
```

的完整 OHLCV matrix。

也就是说：

```text
missing observation
```

不会自动生成 synthetic row。

这是一个重要设计选择。

因为：

```text
不存在 observation
```

不应该被静默转换成：

```text
存在 observation，但价格没有变化
```

两者的 market semantics 完全不同。

---

# 8. Data Quality Summary

新增 API：

```python
summarize_ohlcv_quality(df)
```

返回：

```text
rows
symbols
global_dates

expected_panel_rows
observed_unique_rows
missing_observations
coverage_ratio

duplicate_pairs
invalid_observations

internal_missing_observations
boundary_missing_observations
```

该 API：

* 不修改 dataframe
* 不 forward fill
* 不创建 synthetic rows
* 不自动修复数据
* 不推断 missing 的真实经济原因

---

# 9. Expected Panel

为了衡量 coverage，定义：

```text
Expected Panel
=
All Observed Global Dates
×
All Observed Symbols
```

因此：

```text
expected_panel_rows
=
number_of_global_dates
×
number_of_symbols
```

Production data：

```text
global dates = 1,212
symbols      = 300
```

所以：

```text
expected panel rows
= 1,212 × 300
= 363,600
```

实际 observed：

```text
352,215
```

因此：

```text
missing observations
= 363,600 - 352,215
= 11,385
```

---

# 10. Coverage Ratio

定义：

```text
coverage_ratio
=
observed_unique_rows / expected_panel_rows
```

Production result：

```text
352,215 / 363,600
≈ 96.8688%
```

需要注意：

> 96.8688% 不能直接解释成“数据供应商的数据完整率”。

因为当前 universe 使用的是 frozen current-membership CSI300 snapshot。

部分 boundary missing 可能来自：

* 股票尚未上市
* historical coverage boundary
* index membership construction

而不一定是 provider error。

---

# 11. Internal Missing vs Boundary Missing

为了更好地理解 unbalanced panel，missing observation 被进一步分成：

```text
Internal Missing
Boundary Missing
```

---

## 11.1 Internal Missing

对于某个 symbol，如果 missing date 位于：

```text
first observed global date
```

和：

```text
last observed global date
```

之间，则称为：

```text
internal missing
```

例如：

```text
Date     Observation

Day 1       ✓
Day 2       ✓
Day 3       X
Day 4       ✓
Day 5       ✓
```

Day 3 是 internal missing。

可能原因包括：

* suspension
* provider gap
* trading interruption

但当前系统**不会自动推断具体原因**。

---

## 11.2 Boundary Missing

如果 missing observation 位于某 symbol 的：

```text
first observation 之前
```

或者：

```text
last observation 之后
```

则属于：

```text
boundary missing
```

例如：

```text
Day 1       X
Day 2       X
Day 3       ✓
Day 4       ✓
Day 5       ✓
```

前两个 observation 属于 boundary missing。

可能来自：

* IPO
* insufficient historical coverage
* universe construction
* delisting

同样只做位置分类，不推断原因。

---

# 12. Internal Missing Calculation

实现没有为每只股票显式生成完整 panel。

先将 global dates 转为连续 position：

```text
Date 1 → 0
Date 2 → 1
Date 3 → 2
Date 4 → 3
```

对每个 symbol 统计：

```text
min_position
max_position
observed_count
```

则：

```text
expected observations inside span
=
max_position - min_position + 1
```

因此：

```text
internal missing
=
max_position
- min_position
+ 1
- observed_count
```

最后对所有 symbols 求和。

这种方法避免了为了计算 missing diagnostics 构造巨大的 synthetic OHLCV panel。

---

# 13. Production Data Quality Result

运行：

```bash
uv run python scripts/run_data_quality.py
```

得到：

```text
Production data quality

dataset: data\processed\ohlcv_hfq.parquet

rows: 352,215
symbols: 300
global dates: 1,212

duplicate pairs: 0
invalid observations: 0

expected panel rows: 363,600
observed unique rows: 352,215

missing observations: 11,385
coverage ratio: 96.8688%

internal missing observations: 380
boundary missing observations: 11,005
```

结果表明：

```text
duplicate = 0
invalid OHLCV = 0
```

Production dataset 满足当前 canonical hard-validation contract。

---

# 14. Missing Data Interpretation

当前：

```text
total missing    = 11,385
internal missing =    380
boundary missing = 11,005
```

绝大部分 missing 属于 boundary missing。

但项目不会进一步自动标记：

```text
internal missing = suspension
```

或：

```text
boundary missing = IPO
```

因为仅凭 OHLCV panel 无法可靠确定真实原因。

正确处理方式是：

```text
observe
→ classify structurally
→ document
```

而不是：

```text
guess economic cause
```

---

# 15. Adjusted Price

Production dataset 使用：

```text
hfq
```

即后复权 OHLC。

Factor 和 return research 使用 adjusted price，主要是为了避免：

```text
Corporate Action
→ mechanical price jump
→ fake return
```

例如股票发生拆股：

```text
Before split close = 100
After split close  = 10
```

如果直接使用 raw price：

```text
return = 10 / 100 - 1
       = -90%
```

但投资者并没有真正亏损 90%。

因此 Momentum / Reversal / Forward Return 等研究需要使用能够正确反映 economic return 的 adjusted price series。

---

# 16. Adjusted Price != Historical Quote

虽然研究使用：

```text
hfq adjusted OHLC
```

但需要区分：

```text
research price
```

和：

```text
historical quoted execution price
```

Adjusted historical prices 是为了构造连续 return series。

它们不应该被解释为：

> 当天市场真实看到的 quoted price。

这是 research representation 和 execution representation 的区别。

---

# 17. Suspension / Missing Observation Semantics

假设：

```text
Monday     close = 10
Tuesday    missing
Wednesday  missing
Thursday   close = 11
```

Data Layer 保持：

```text
Monday     10
Tuesday    no row
Wednesday  no row
Thursday   11
```

不会主动补：

```text
Tuesday    10
Wednesday  10
```

---

# 18. Factor Layer Semantics

Factor rolling window 仍然使用：

```text
available observations
```

而不是 strict exchange-calendar sessions。

例如：

```text
20-day Momentum
```

目前实际含义更准确地说是：

```text
20 observed bars
```

而不一定是：

```text
20 consecutive exchange sessions
```

这是当前项目明确保留的 limitation。

---

# 19. Research Forward Return

Research 中的：

```text
forward_return(t, h)
```

同样使用 future available observation：

```text
price(t+h observed bar)
------------------------
price(t)
- 1
```

而不是严格向未来移动 `h` 个 exchange-calendar session。

---

# 20. Backtest Marking

Backtest 对 unbalanced close panel 使用：

```text
past-only forward fill
```

进行 valuation marking。

例如：

```text
Monday     10
Tuesday    missing
Wednesday  missing
Thursday   11
```

marking 后：

```text
Monday     10
Tuesday    10
Wednesday  10
Thursday   11
```

因此 return 表现为：

```text
Tuesday      0%
Wednesday    0%
Thursday    +10%
```

也就是说：

> missing period 不产生新的 mark-to-market change，下一次真实 close 出现时一次体现累计价格变化。

---

# 21. Valuation != Tradability

这是一个重要的 Quant correctness distinction：

```text
Forward-fill for valuation
```

并不意味着：

```text
Forward-fill for execution
```

真实情况下，如果股票停牌：

```text
marking price may remain unchanged
```

但：

```text
stock may not be tradable
```

当前 Week 1 MVP 的 execution engine 仍然理想化假设：

```text
marked close 可以成交
```

因此暂未模拟：

* suspension execution constraints
* limit up / limit down
* bid / ask spread
* liquidity
* volume participation
* market impact

这是明确的 modeling limitation，而不是将 valuation assumption 误认为 realistic execution。

---

# 22. Survivorship / Membership Bias

当前 universe：

```text
CSI300 current-membership snapshot
2026-08-14
```

但研究区间：

```text
2021-01-04
~
2025-12-31
```

因此存在：

```text
survivorship / membership bias
```

当前研究实际上更接近：

> 今天仍属于 CSI300 的股票，在过去几年表现如何？

而不是：

> 每一个历史时间点，当时真实属于 CSI300 的股票表现如何？

严格解决这一问题需要：

```text
point-in-time historical index membership
```

当前 MVP 暂不实现，但作为 Known Limitation 明确记录。

---

# 23. Tests

Day 8 增加了少量但针对 Quant correctness 的 tests。

覆盖：

```text
clean valid OHLCV
duplicate (date, symbol)
invalid OHLC relationship
non-positive price
negative volume
infinite OHLCV value
```

以及 deterministic unbalanced panel：

```text
expected rows        = 12
observed rows        = 6
missing              = 6
coverage             = 0.5
internal missing     = 1
boundary missing     = 5
```

---

# 24. Test Results

Data schema / quality tests：

```bash
uv run pytest tests/test_data_schema.py tests/test_data_quality.py
```

Result：

```text
17 passed in 0.73s
```

Existing Data Layer regression tests：

```bash
uv run pytest \
    tests/test_market_data_loader.py \
    tests/test_bulk_download.py \
    tests/test_akshare_adapter.py
```

Result：

```text
27 passed in 1.25s
```

因此 Day 8 修改没有破坏原有：

* loader
* acquisition
* AkShare adapter

行为。

---

# 25. Day 8 Final Contract

当前 Data Layer 的核心 contract 可以总结为：

```text
Observed Market Data
        ↓
Normalize schema
        ↓
Reject invalid observations
        ↓
Keep unbalanced panel
        ↓
Describe missing structure
        ↓
Do not invent market observations
```

Hard validation：

```text
Bad observation
→ fail fast
```

Missing observation：

```text
Potentially meaningful market state
→ preserve + diagnose
```

---

# 26. Interview Takeaways

## Data Quality

> The data layer validates observed bars rather than forcing a balanced panel. Duplicate date-symbol keys, non-finite values and invalid OHLC relationships fail fast because they can contaminate rolling factors and forward-return alignment.

---

## Missing Data

> Missing observations are not automatically treated as bad data. The system distinguishes internal and boundary gaps structurally, but does not infer whether they represent suspensions, IPO boundaries or provider issues without additional information.

---

## Adjusted Price

> Return-based research uses adjusted OHLC so corporate actions do not create artificial return jumps, while adjusted research prices are not treated as historical quoted execution prices.

---

## Suspension / Marking

> The backtest uses past-only forward-filled prices for portfolio valuation, but valuation marking and tradability are separate concepts. The current MVP still assumes idealized close execution and documents suspension constraints as a limitation.

---

# 27. Day 8 Status

```text
Week 2 — Resume-Ready MVP

Day 8 — Data Quality: DONE
```

Completed:

```text
✓ duplicate validation
✓ invalid OHLCV validation
✓ missing-data diagnostics
✓ internal / boundary missing classification
✓ adjusted-price semantics
✓ suspension / valuation semantics
✓ production data-quality report
✓ correctness tests
```

Next:

```text
Day 9 — Research Robustness

Factor Decay
+
Multiple Forward Horizons
```
