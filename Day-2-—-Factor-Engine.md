# Day 2 — Factor Engine

## 1. Overview

Day 2 完成了 AlphaForge 第一版 **Factor Engine**。

这一层负责把标准化后的 OHLCV market data 转换为 factor values：

```text
Canonical OHLCV
    ↓
Time-series Factor Calculation
    ↓
Factor Values
```

当前实现三个基础 price-based factors：

- 20-day Momentum
- 5-day Reversal
- 20-day Volatility

Day 2 的重点不是判断 factor 是否赚钱，而是保证：

- factor definition 正确
- time-series calculation 不跨 symbol
- timing semantics 清晰
- 不引入 look-ahead bias
- warm-up period 正确处理
- 输出能够稳定接入后续 research pipeline

Day 3 才会进一步研究：

```text
Factor
→ Cross-sectional Rank
→ Forward Return
→ IC / ICIR
→ Quantile Analysis
```

---

## 2. Implemented Factors

### 2.1 20-day Momentum

Definition:

```text
momentum_20d(t) = close(t) / close(t-20) - 1
```

代码语义：

```python
close / close.shift(20) - 1
```

其中计算严格限制在同一个 `symbol` 内。

Momentum 描述过去一段时间的 cumulative return。

直觉：

```text
过去涨得越多
→ Momentum 越高
```

当前 `20-day` 更准确地表示：

> Previous 20 available observations for the same symbol.

由于当前 dataset 是 unbalanced panel，它不一定严格对应 exchange calendar 上连续的 20 个 trading sessions。

---

### 2.2 5-day Reversal

Definition:

```text
reversal_5d(t) = -(close(t) / close(t-5) - 1)
```

代码语义：

```python
-(close / close.shift(5) - 1)
```

也就是过去 5 个 observations cumulative return 的相反数。

因此：

```text
最近涨得越多
→ Reversal 越低

最近跌得越多
→ Reversal 越高
```

例如过去 5 个 observations 收益为：

```text
+10%
```

则：

```text
reversal_5d = -10%
```

当前定义使 Reversal 可以直接解释为一个 short-term reversal score。

---

### 2.3 20-day Volatility

首先计算 one-day return：

```text
return(t) = close(t) / close(t-1) - 1
```

然后计算最近 20 个 daily returns 的 rolling standard deviation：

```text
volatility_20d(t)
    = std(return(t-19), ..., return(t))
```

代码语义：

```python
daily_return = close / close.shift(1) - 1
volatility = daily_return.rolling(20).std()
```

当前使用：

- rolling sample standard deviation
- 20 one-day returns
- 不 annualize
- 不对 volatility 取负号

因此保存的是 raw volatility measure，而不是最终 bullish / bearish signal。

后续 Research Layer 再决定如何进行 cross-sectional ranking。

---

## 3. Factor API

当前 Factor Engine 提供统一 API：

```python
momentum(df, window=20) -> pd.Series
reversal(df, window=5) -> pd.Series
volatility(df, window=20) -> pd.Series
```

Input 为 canonical long-form OHLCV DataFrame。

主要使用：

```text
date
symbol
close
```

Output 为：

```python
pd.Series
```

并保证：

```text
output index == input DataFrame index
```

因此可以直接：

```python
df["momentum_20d"] = momentum(df)
df["reversal_5d"] = reversal(df)
df["volatility_20d"] = volatility(df)
```

---

## 4. Timing Semantics

Factor Layer 的核心 timing contract：

```text
factor(t) can only use data available at or before t
```

即：

```text
factor(t) = f(data <= t)
```

例如 Momentum 可以使用：

```text
close(t)
close(t-20)
```

但不能使用：

```text
close(t+1)
```

否则就会产生 **look-ahead bias**。

### Execution Shift

Factor Layer 不负责 execution timing。

AlphaForge 当前统一采用：

```text
signal(t)
    ↓
trade / position(t+1)
```

因此不会在 factor implementation 内额外加入：

```python
shift(1)
```

职责边界为：

```text
Factor Layer

market data through t
        ↓
     factor(t)


Portfolio / Backtest Layer

     signal(t)
        ↓
   position(t+1)
```

这样可以避免 execution timing 被隐藏在 factor implementation 内。

---

## 5. Symbol Isolation

Factor calculation 属于 time-series operation。

因此所有计算必须严格限制在同一个 `symbol` 内。

核心 invariant：

```text
One symbol's historical prices must never participate
in another symbol's factor calculation.
```

实现过程：

```text
Input DataFrame
      ↓
sort by symbol + date
      ↓
group by symbol
      ↓
shift / rolling
      ↓
restore original input order
```

例如输入即使是：

```text
BBB  2024-01-03
AAA  2024-01-01
BBB  2024-01-01
AAA  2024-01-02
```

也会先按照：

```text
symbol
+
date ascending
```

进行 factor calculation。

计算完成后再恢复到原始 input rows。

---

## 6. Warm-up Period

Rolling / trailing factors 需要足够的 historical observations。

如果历史数据不足：

```text
insufficient history
→ NaN
```

不会：

```text
fillna(0)
```

因为：

```text
insufficient history != zero factor value
```

### Momentum 20D

需要前 20 个 observations。

因此每个 symbol：

```text
first 20 rows
→ NaN
```

### Reversal 5D

每个 symbol：

```text
first 5 rows
→ NaN
```

### Volatility 20D

Volatility 首先需要计算 daily return。

例如：

```text
Price 1
Price 2 → Return 1
Price 3 → Return 2
...
Price 21 → Return 20
```

因此第 21 个 price observation 才能第一次得到有效的：

```text
volatility_20d
```

也就是每个 symbol 前 20 个 rows 为 `NaN`。

---

## 7. Window Validation

Factor API 要求：

```text
window > 0
```

`window = 0` 没有合理的 factor meaning。

例如 Momentum：

```text
close(t) / close(t) - 1 = 0
```

虽然程序可以计算，但结果没有研究意义。

更重要的是：

```text
window < 0
```

会产生 future-data access。

例如：

```python
close.shift(-1)
```

实际上读取：

```text
close(t+1)
```

这会直接引入 look-ahead bias。

因此所有 factor 都拒绝：

```text
window <= 0
```

---

## 8. Production Dataset

Production sanity check 使用：

```text
data/processed/ohlcv_hfq.parquet
```

Dataset summary：

| Metric | Value |
|---|---:|
| Rows | 352,215 |
| Symbols | 300 |
| Date Range | 2021-01-04 ~ 2025-12-31 |
| Universe | Frozen CSI300 |
| Price Convention | `hfq` |
| Panel | Unbalanced |

---

## 9. Production Sanity Check

### Factor Summary

| Factor | Non-null | NaN | NaN Ratio | Min | Median | Mean | Max | Inf |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Momentum 20D | 346,215 | 6,000 | 1.7035% | -0.477787 | -0.001575 | 0.011835 | 4.249959 | 0 |
| Reversal 5D | 350,715 | 1,500 | 0.4259% | -1.489715 | 0.001377 | -0.003069 | 0.384615 | 0 |
| Volatility 20D | 346,215 | 6,000 | 1.7035% | 0.002219 | 0.020000 | 0.022450 | 0.117649 | 0 |

---

## 10. Warm-up Validation

Momentum NaN count：

```text
300 symbols × 20 observations
= 6,000 NaN
```

Reversal：

```text
300 × 5
= 1,500 NaN
```

Volatility：

```text
300 × 20
= 6,000 NaN
```

实际 production result 与预期完全一致。

同时：

```text
inf count = 0
```

三个 factor 均未发现额外 missing values 或 infinite values。

---

## 11. Factor Distribution

### Momentum 20D

```text
min     = -47.78%
median  =  -0.16%
mean    =  +1.18%
max     = +425.00%
```

整体大部分 observations 分布在 0 附近，同时存在明显 right tail。

极端 positive momentum 主要来自少数真实的大幅上涨事件。

---

### Reversal 5D

```text
min     = -148.97%
median  =   +0.14%
mean    =   -0.31%
max     =  +38.46%
```

由于：

```text
reversal = - trailing return
```

所以：

```text
reversal = -1.49
```

意味着过去 5 个 observations cumulative return 大约是：

```text
+149%
```

例如连续 5 次上涨 20%：

```text
1.2 ^ 5 - 1
≈ 148.8%
```

与 production dataset 中的 extreme value 非常接近。

这也验证了 factor 使用的是 compounded cumulative return，而不是简单地把 daily returns 相加。

---

### Volatility 20D

```text
min     = 0.22%
median  = 2.00%
mean    = 2.25%
max     = 11.76%
```

这里表示的是：

```text
daily return volatility
```

不是 annualized volatility。

例如：

```text
volatility_20d = 0.02
```

表示过去窗口中的 daily return standard deviation 大约为：

```text
2%
```

Factor Research 阶段暂时没有必要 annualize。

即使乘上：

```text
sqrt(252)
```

也只是改变 scale，不会改变 cross-sectional ordering。

---

## 12. Extreme Value Inspection

Sanity check 同时检查了：

```text
Top absolute Momentum
Top absolute Reversal
Top Volatility
```

极端 observations 主要集中在少数 high-volatility / limit-up market events 中。

目前没有发现明显迹象表明 extreme values 来源于：

- cross-symbol contamination
- divide-by-zero
- infinite values
- incorrect rolling window
- unexpected NaN propagation
- accidental future-data access

因此 Factor Engine 在 production dataset 上的 numerical behavior 基本符合预期。

---

## 13. Correctness Tests

当前 Factor Engine tests 重点覆盖 quant correctness。

### Known Value

使用人工构造的价格序列检查：

```text
Momentum formula
Reversal sign
Volatility rolling std
```

### Warm-up NaN

确认：

```text
insufficient lookback
→ NaN
```

### Symbol Isolation

确认：

```text
AAA factor calculation
```

不会读取：

```text
BBB prices
```

### Index Alignment

确认：

```text
result.index == input.index
```

### Shuffled Input

将 input rows 真正打乱后，确认：

```text
calculation order
= symbol + chronological date
```

同时：

```text
output order
= original input row order
```

### Invalid Window

确认：

```text
window <= 0
```

会被拒绝。

特别是避免 negative window 引入 future data。

---

## 14. Known Limitations

### 14.1 Unbalanced Panel

当前 dataset 是 unbalanced panel。

因此：

```python
close.shift(20)
```

准确含义是：

```text
previous 20 available observations
```

而不是严格的：

```text
previous 20 exchange-calendar sessions
```

例如：

```text
Day 1
Day 2
Day 3
Suspended
Suspended
Day 6
```

当前：

```text
shift(1) at Day 6
```

会直接对应：

```text
Day 3
```

因此 rolling window 覆盖的真实 calendar time 可能更长。

该问题暂时接受，留到 Week 2 Data Quality 阶段进一步处理。

---

### 14.2 Historical Ticker Mapping

当前 data provider 可能会使用 current ticker backfill historical observations。

即证券代码发生变化后：

```text
old ticker
    ↓
new ticker
```

早期 historical rows 也可能显示为新的 ticker。

这不会直接破坏当前 price-based factor calculation，但属于需要明确记录的 data semantics limitation。

---

### 14.3 Static Universe

Week 1 当前使用：

```text
Frozen CSI300 Universe
snapshot_date = 2026-08-14
```

历史研究并没有使用 point-in-time historical CSI300 membership。

因此存在：

```text
survivorship bias
membership bias
```

Week 1 明确接受这一 limitation，后续再讨论 Point-in-Time Universe。

---

## 15. Day 2 Result

Day 2 已完成：

```text
[Done] 20-day Momentum
[Done] 5-day Reversal
[Done] 20-day Volatility
[Done] Unified Factor API
[Done] Timing Semantics
[Done] Symbol Isolation
[Done] Chronological Calculation
[Done] Index Alignment
[Done] Warm-up Handling
[Done] Window Validation
[Done] Correctness Tests
[Done] Production Sanity Check
[Done] Extreme Value Inspection
```

当前 Factor Engine 保持：

```text
Simple
Correct
Testable
Explainable
```

没有引入不必要的：

```text
Factor Factory
Factor Registry
Base Factor Class
Complex Framework Abstraction
```

避免将 research-oriented quant project 过度工程化。

---

## 16. Next — Day 3 Factor Research

下一阶段开始研究：

```text
Factor(t)
    ↓
Cross-sectional Rank
    ↓
Forward Return
    ↓
Spearman IC
    ↓
ICIR
    ↓
Quantile Return
    ↓
Factor Correlation
```

Day 2 回答的问题是：

> **How do we calculate factors correctly?**

Day 3 将开始回答：

> **Do these factors contain useful information about future returns?**