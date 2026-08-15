# Day 1 — Market Data Layer

## Goal

Day 1 的目标是搭建 AlphaForge 的市场数据基础设施，完成：

```text
Market Data Source
→ Source Adapter
→ Canonical OHLCV
→ Validation
→ Frozen Universe
→ Bulk Download
→ Parquet
→ MarketDataLoader
```

核心原则：

> **先定义数据语义，再写 Factor。**

Quant 中数据本身就是计算逻辑的一部分。价格复权、缺失 observation、股票池定义、时间语义等问题如果处理错误，后续 Factor 和 Backtest 即使代码能运行，结果也可能是错误的。

---

## 1. Canonical OHLCV Contract

AlphaForge 内部统一使用 long-format OHLCV：

```text
date | symbol | open | high | low | close | volume
```

Canonical symbol：

```text
000001.SZ
600000.SH
430047.BJ
```

数据类型：

```text
date      datetime64[ns]
symbol    pandas string
open      float64
high      float64
low       float64
close     float64
volume    float64
```

核心 invariants：

* `(date, symbol)` 必须唯一
* 按 `date, symbol` 稳定排序
* OHLC 必须为正且 finite
* `low <= open <= high`
* `low <= close <= high`
* `volume >= 0`
* 已存在的 observation 不允许缺失字段
* normalization 不创建新的 market observation
* normalization 不 forward-fill missing data

这里的 `(date, symbol)` 可以理解为数据集的 **composite key**。

---

## 2. Long Format and Panel Data

Market data 使用 long format：

```text
2024-01-02 | 000001.SZ | ...
2024-01-02 | 000002.SZ | ...
2024-01-03 | 000001.SZ | ...
2024-01-03 | 000002.SZ | ...
```

它同时包含：

* 时间维度：`date`
* 资产维度：`symbol`

因此属于典型的 **panel data**。

沿 symbol 的时间方向看：

```text
000001.SZ
    ↓
Jan 02
Jan 03
Jan 04
...
```

这是 time series。

固定某一天横向看：

```text
Jan 31

Stock A
Stock B
Stock C
...
```

这是 cross-section。

Cross-sectional factor strategy 的基本计算模式就是：

```text
历史时间序列
→ 对每只股票计算 Factor
→ 同一天横向比较 Factor
→ Rank
→ Portfolio
```

---

## 3. External Schema vs Internal Contract

AlphaForge 不让 downstream code 直接依赖第三方数据接口。

设计：

```text
External Data Source
        ↓
Source Adapter
        ↓
AlphaForge Canonical Schema
        ↓
Factor / Research / Backtest
```

因此：

```text
External schema ≠ Internal contract
```

即使未来从 AkShare/Sina 换到 Tushare，Factor Engine 和 Backtest 都不应该发生变化。

---

## 4. Data Source

最初使用 AkShare 的东财历史行情接口，但真实 smoke test 中发现上游接口稳定性存在问题，因此切换到：

```python
ak.stock_zh_a_daily(...)
```

即 AkShare 封装的 Sina A 股日线接口。

这次切换只修改 Source Adapter，没有改变：

* canonical schema
* validation
* MarketDataLoader
* downstream interface

这验证了 Source Adapter abstraction 的价值。

---

## 5. Price Adjustment

AlphaForge MVP 固定使用：

```text
hfq — 后复权
```

也就是说：

```text
canonical OHLC = hfq adjusted prices
```

不允许调用者动态选择 `qfq/hfq`，避免同一个 dataset 出现不同价格语义。

后复权价格主要用于研究连续收益序列，因此可能出现看起来很大的绝对价格，例如：

```text
000001.SZ close ≈ 1166
```

这不代表当时真实交易价格为 1166 元。

它是 **research-adjusted price**。

对于：

```text
return
momentum
volatility
```

这类主要依赖相对价格变化的计算，后复权价格适合研究使用。

---

## 6. Volume Semantics

Sina 日线接口返回的 `volume` 已经是：

```text
shares
```

因此 canonical：

```text
volume = shares
```

不再进行之前东财接口中的：

```text
手 × 100 → 股
```

转换。

这也体现了 Source Adapter 的职责：

> Source-specific unit conversion 必须留在 adapter 内，不能泄漏到 downstream。

---

## 7. Missing Observation

一个重要设计是：

```text
存在一行
→ OHLCV 必须完整

不存在一行
→ 保持不存在
```

例如股票停牌：

```text
Monday      close = 10
Tuesday     no observation
Wednesday   close = 11
```

不会自动变成：

```text
Monday      10
Tuesday     10   ← artificial forward fill
Wednesday   11
```

因为：

> Missingness itself may contain information.

因此 AlphaForge Data Layer 不会自动：

```python
fillna()
ffill()
```

来制造不存在的交易数据。

---

## 8. Trading Calendar

日频 market data 中：

```text
2024-01-05 Friday
2024-01-08 Monday
```

虽然自然时间相隔三天，但只相隔一个 trading observation。

因此以后：

```python
shift(1)
```

通常表示：

```text
previous trading observation
```

而不是：

```text
previous calendar day
```

同样：

```text
20-day Momentum
```

中的 20 day 指的是约 20 个 trading observations，而不是 20 个自然日。

---

## 9. Frozen CSI 300 Universe

Week 1 使用当前 CSI 300 成分股生成一次性 snapshot：

```text
CSI300 Source
→ snapshot once
→ CSV
→ downstream always reads CSV
```

生成：

```text
configs/universe/csi300_2026-08-14.csv
```

其中 `2026-08-14` 是数据源提供的有效 snapshot date。

脚本实际运行于 2026-08-15，但当天为非交易日，因此没有强行把文件命名为运行日期。

Snapshot 包含：

```text
snapshot_date
symbol
name
```

并要求生成 CSI300 snapshot 时恰好：

```text
300 unique symbols
```

但通用 universe loader 并不假设所有 universe 都必须有 300 只股票。

---

## 10. Static Universe Limitation

当前使用的是：

```text
2026 CSI300 members
→ 回看 2021–2025
```

而不是：

```text
2021 → 2021 当时的 CSI300
2022 → 2022 当时的 CSI300
...
```

因此存在：

```text
survivorship bias
membership bias
```

例如一家公司可能因为后来表现优秀才进入 CSI300，而我们使用当前成员回测过去时，相当于提前知道它未来会进入指数。

生产级研究系统应使用：

> **Point-in-Time Universe**

即在时间 `t` 只能使用当时已经知道的指数成分信息。

Week 1 为控制 scope，暂时明确接受这一 limitation。

---

## 11. Sequential Bulk Download

批量下载流程：

```text
Frozen Universe
→ Symbol A
→ sleep
→ Symbol B
→ sleep
→ Symbol C
→ ...
```

设计：

* sequential request
* no concurrency
* 默认请求间隔：`2.0s`
* delay 可配置
* 单只股票失败时明确记录
* 不 silent ignore
* 任意 symbol 失败时不生成正式 canonical dataset
* 不做复杂 retry framework

原因是 Sina 接口存在频率/IP 限制风险。

对于一次性下载约 300 只股票的数据：

> 稳定性比下载速度更重要。

---

## 12. Parquet Persistence

正式 market data 保存为：

```text
data/processed/ohlcv_hfq.parquet
```

使用单个 consolidated Parquet，而没有设计复杂 partition。

数据规模：

```text
300 stocks
× ~5 years
× daily frequency
```

只有几十万行，对 pandas / Parquet 来说很小。

写入流程：

```text
DataFrame
→ normalize
→ validate
→ to_parquet
→ read_parquet
→ validate again
→ exact round-trip comparison
```

保证 persistence 没有破坏 canonical schema。

---

## 13. MarketDataLoader

Factor Engine 不直接：

```python
pd.read_parquet(...)
```

而统一通过：

```python
loader = MarketDataLoader(path)

frame = loader.load(
    start_date=None,
    end_date=None,
    symbols=None,
)
```

Loader 只负责：

```text
Parquet
→ read
→ filter
→ validate
→ canonical DataFrame
```

不负责：

* Factor
* Return
* Pivot
* Fill missing data
* Portfolio
* Backtest

日期 filter：

```text
start_date / end_date inclusive
```

Symbol filter：

* 必须使用 canonical format
* 不允许 duplicate request
* Dataset 根本不存在的合法 symbol → error
* Symbol 存在，但指定日期内没有 observation → canonical empty DataFrame

这个区别很重要：

```text
symbol 不属于 dataset
≠
symbol 在当前 date range 没有 observation
```

---

## 14. Canonical Symbol Contract

Canonical symbol validation 被提取为 source-independent contract。

结构：

```text
                   Canonical Symbol Contract
                     ↑                 ↑
                     │                 │
AkShare Adapter ─────┘                 └──── MarketDataLoader
                     ↑
                  Universe
```

因此：

> Source adapters depend on the internal contract; the internal contract does not depend on source adapters.

AkShare adapter 只负责真正 source-specific 的：

```text
000001.SZ
→ sz000001
```

等转换。

---

## 15. Real Dataset

最终正式下载：

```text
Universe:
300 CSI300 symbols

Period:
2021-01-01 → 2025-12-31

Actual trading dates:
2021-01-04 → 2025-12-31
```

结果：

```text
requested = 300
succeeded = 300
failures  = 0

rows = 352,215
symbols = 300
trading days = 1,212
```

Correctness checks：

```text
duplicate (date, symbol) = 0
raw OHLCV NaN = 0
```

---

## 16. Balanced vs Unbalanced Panel

5-stock smoke dataset：

```text
5 stocks
× 22 trading days
= 110 rows
```

每只股票都有 22 条 observation，是一个 balanced panel。

正式 dataset：

```text
observations per symbol

mean      1174
median    1212
max       1212
min         21
```

每天股票 observation 数：

```text
mean    290.6
min     269
max     300
```

因此正式数据是：

> **Unbalanced Panel**

原因可能包括：

* IPO 时间不同
* 历史 availability 不同
* suspension
* 当前 CSI300 成员过去尚未上市
* static-universe selection

注意：

```python
df.isna().sum() == 0
```

不代表没有 missing observations。

它只表示：

> 已存在的 rows 内没有 NaN。

Missing observation 在 long-format dataset 中表现为：

```text
整个 (date, symbol) row 不存在
```

而不是某个已有 row 中出现 NaN。

---

## 17. Long Format → Cross-Sectional Matrix

Storage 使用 long format：

```text
date | symbol | close
```

研究时可以临时 pivot：

```python
close = df.pivot(
    index="date",
    columns="symbol",
    values="close",
)
```

得到：

```text
                Stock A   Stock B   Stock C
2024-01-02         ...       ...       ...
2024-01-03         ...       ...       ...
```

沿 column 方向：

```text
time-series calculation
```

例如 return / momentum。

沿 row 方向：

```text
cross-sectional calculation
```

例如 factor ranking。

这就是 AlphaForge 后续 Factor Research 的核心数据结构。

---

## 18. Raw Missing vs Derived NaN

Raw OHLCV：

```text
NaN
→ 通常代表数据质量问题
```

但 Derived Data 不同。

例如：

```python
return(t) = close(t) / close(t-1) - 1
```

第一天必然没有前一天：

```text
return = NaN
```

20-day Momentum：

```text
前 20 个 observations
→ insufficient history
→ NaN
```

这种 NaN 是数学定义产生的正常结果。

因此：

```text
Raw market-data NaN
≠
Derived factor NaN
```

---

## 19. Tests

Day 1 最终：

```text
71 tests passed
```

覆盖：

* canonical schema
* symbol contract
* OHLC invariants
* duplicate key rejection
* missing-data semantics
* AkShare/Sina adapter
* source column projection
* hfq enforcement
* frozen universe
* universe parsing
* sequential bulk download
* request pacing
* partial failure behavior
* Parquet round-trip
* MarketDataLoader
* inclusive filtering
* missing observation preservation

---

## 20. Day 1 Final Architecture

```text
CSI300 Source
      ↓
Frozen Universe Snapshot
      ↓
Canonical Symbol Contract
      ↓
AkShare / Sina Adapter
      ↓
Canonical OHLCV Schema
      ↓
Normalization + Validation
      ↓
Sequential Bulk Acquisition
      ↓
Canonical Parquet
      ↓
MarketDataLoader
      ↓
Factor Engine
```

---

## Day 1 Takeaways

核心知识点：

1. Quant 中必须先定义数据语义，再定义 Factor。
2. `(date, symbol)` 是 market-data panel 的核心 composite key。
3. Long format 适合 storage，matrix format 适合部分数值研究。
4. Cross-sectional research 同时包含 time-series 与 cross-sectional 两个计算方向。
5. Missing observation 不能随意 forward-fill。
6. Trading day 与 calendar day 不同。
7. Adjusted research price 与历史真实成交价格不同。
8. Static universe 会产生 survivorship / membership bias。
9. Source-specific schema 应被 adapter 隔离。
10. Internal canonical contract 不应依赖 external source。
11. Parquet 非常适合中小规模 analytics workload。
12. Raw-data missing 与 derived-factor NaN 的含义完全不同。

---

# Day 1 Status

**DONE**

```text
Data Layer ✅
```

Next:

```text
Day 2 — Factor Engine

20-day Momentum
5-day Reversal
20-day Volatility
```

下一阶段重点：

> **沿每只股票的时间轴计算 Factor，并严格定义 Factor(t) 可以使用哪些信息。**
