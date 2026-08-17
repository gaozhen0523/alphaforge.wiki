
# Day 6 — Analytics & Performance Metrics

## 1. Goal

Day 6 在已经完成的 Backtest 基础上，实现策略表现评估：

```text
Daily Return / NAV / Turnover
        ↓
Performance Analytics
        ↓
Annualized Return
Annualized Volatility
Sharpe Ratio
Max Drawdown
Turnover
```

这一层回答的核心问题是：

> 一个 factor 转换成真实 portfolio，并经过 execution、transaction cost 和 slippage 后，最终获得了怎样的收益、风险和交易强度？

Day 6 不修改 Day 5 已确认的：

- execution timing
- weight drift
- transaction cost
- slippage
- turnover
- return / NAV accounting

---

# 2. Analytics APIs

核心实现位于：

```text
src/alphaforge/analytics/
    metrics.py
    __init__.py
```

主要 API：

```python
annualized_return(...)
annualized_volatility(...)
sharpe_ratio(...)
max_drawdown(...)
summarize_performance(...)
```

Production runner：

```bash
uv run python scripts/run_analytics.py
```

---

# 3. Annualized Return

## 3.1 Definition

Annualized return 使用 compounded growth，也就是 CAGR。

如果一共有 `N` 个 daily return periods，annualization factor 为 `A = 252`：

```math
R_{\text{ann}}
=
\left(
\prod_{t=1}^{N}(1+r_t)
\right)^{A/N}
-1
```

等价地，如果：

```math
NAV_T
=
\prod_{t=1}^{N}(1+r_t)
```

那么：

```math
R_{\text{ann}}
=
NAV_T^{A/N}-1
```

实现：

```python
ending_nav = (1.0 + daily_return).prod()

annualized_return = (
    ending_nav ** (annualization_factor / len(daily_return))
    - 1.0
)
```

默认：

```text
annualization_factor = 252
```

---

## 3.2 Why not `mean(return) * 252`?

Arithmetic average return：

```math
252 \times E[r_t]
```

描述的是 annualized arithmetic mean。

CAGR 描述的则是：

> portfolio wealth 实际以多快的复利速度增长。

两者不是同一个概念。

例如：

```text
Day 1: +50%
Day 2: -50%
```

Arithmetic mean：

```math
\frac{50\%+(-50\%)}{2}=0
```

但实际 NAV：

```math
1.0\times1.5\times0.5=0.75
```

实际累计亏损：

```math
-25\%
```

因此长期 portfolio performance 更适合使用 compounded annualized return。

---

# 4. Annualized Volatility

Daily return volatility 使用 sample standard deviation：

```math
\sigma_d
=
Std(r_t)
```

项目采用：

```python
daily_return.std(ddof=1)
```

annualized volatility：

```math
\sigma_{\text{ann}}
=
\sigma_d\sqrt{252}
```

实现：

```python
daily_return.std(ddof=1) * np.sqrt(252)
```

---

## 4.1 Why multiply by `sqrt(252)`?

如果 daily returns 近似 independent：

```math
Var(r_1+\cdots+r_N)
=
N Var(r)
```

因此：

```math
Std(r_1+\cdots+r_N)
=
\sqrt{N}Std(r)
```

所以：

```text
Return       → roughly scales with N
Volatility   → scales with sqrt(N)
```

这也是 daily volatility annualization 使用 `sqrt(252)` 的原因。

---

# 5. Sharpe Ratio

## 5.1 Definition

经典 Sharpe Ratio：

```math
Sharpe
=
\frac{E[R-R_f]}{\sigma(R)}
```

Week 1 baseline 假设：

```text
risk-free rate = 0
```

因此使用 daily returns：

```math
Sharpe
=
\frac{E[r_t]}{Std(r_t)}
\sqrt{252}
```

实现：

```python
daily_volatility = daily_return.std(ddof=1)

sharpe = (
    daily_return.mean()
    / daily_volatility
    * np.sqrt(252)
)
```

如果：

```text
daily volatility = 0
```

则：

```text
Sharpe = NaN
```

---

## 5.2 Sharpe vs CAGR

一个容易混淆的重要区别：

```text
Sharpe numerator
    = arithmetic mean return

Annualized Return
    = geometric compounded return / CAGR
```

因此通常：

```text
Sharpe
≠
CAGR / Annualized Volatility
```

本项目 production result：

```text
Annualized Return      = 11.35%
Annualized Volatility  = 24.30%
Sharpe Ratio           = 0.56
```

直接计算：

```math
\frac{11.35\%}{24.30\%}
\approx
0.47
```

并不会得到 `0.56`。

这是因为 CAGR 和 arithmetic expected return 是不同的 return measure。

---

# 6. Max Drawdown

Volatility 衡量 return 的波动程度。

Max Drawdown 衡量：

> portfolio 从历史 peak 到后续 trough 最严重的一次亏损。

首先定义 running peak：

```math
Peak_t
=
\max_{s\leq t}NAV_s
```

然后定义 drawdown：

```math
DD_t
=
\frac{NAV_t}{Peak_t}-1
```

最终：

```math
MDD
=
\min_t DD_t
```

项目 convention：

```text
Max Drawdown <= 0
```

---

## Example

NAV：

```text
1.0
1.2   ← peak
0.9   ← trough
1.1
```

则：

```math
MDD
=
\frac{0.9}{1.2}-1
=
-0.25
```

因此：

```text
Max Drawdown = -25%
```

---

# 7. Why Starting NAV Matters

Backtest daily summary 每行代表一个 completed return period，并隐含：

```text
starting NAV = 1.0
```

因此计算 drawdown 时显式把初始 NAV 放入 NAV path：

```python
nav_path = pd.concat(
    [
        pd.Series([1.0]),
        nav,
    ],
    ignore_index=True,
)
```

这样如果策略第一天就亏损：

```text
1.0 → 0.9
```

仍然可以正确得到：

```text
drawdown = -10%
```

不会因为第一条 recorded NAV 被错误当成 historical peak 而漏掉初始亏损。

---

# 8. Volatility vs Drawdown

二者衡量不同类型的风险。

## Volatility

关注：

> 每个 period 的 return 有多不稳定？

例如：

```text
+2%
-2%
+2%
-2%
```

可能具有较高 volatility。

---

## Drawdown

关注：

> 从 historical peak 开始，portfolio 最严重跌了多少？

例如连续很多天：

```text
-0.3%
-0.3%
-0.3%
...
```

单日 volatility 可能并不高，但长期累计 drawdown 可能非常严重。

因此：

```text
Volatility
    = distribution / local fluctuation

Drawdown
    = path-dependent portfolio loss
```

Max Drawdown 是典型的 path-dependent metric。

即使两组 return：

- mean 相同
- standard deviation 相同
- Sharpe 相同

只要 return 顺序不同，Max Drawdown 就可能完全不同。

---

# 9. Turnover Analytics

Day 6 不重新定义 turnover。

直接复用 Day 5 daily summary：

```text
turnover
```

统计：

```text
total_turnover
average_daily_turnover
annualized_turnover
```

其中：

```math
AnnualizedTurnover
=
252\times AverageDailyTurnover
```

实现：

```python
average_daily_turnover = turnover.mean()

annualized_turnover = (
    average_daily_turnover
    * annualization_factor
)
```

---

# 10. Turnover Interpretation

Production result：

```text
Total turnover:          93.62184616
Average daily turnover:   0.07724575
Annualized turnover:     19.46592841
```

`19.47` 并不是：

```text
一年交易 19 次
```

而是：

> 每年累计 portfolio turnover 大约相当于 portfolio capital 的 19.47 倍。

Baseline 为 weekly rebalance。

共：

```text
255 executions
```

粗略计算 average turnover per execution：

```math
\frac{93.62}{255}
\approx
0.367
```

因此一次 weekly rebalance 平均约有：

```text
36.7% portfolio turnover
```

---

# 11. Turnover vs Gross Traded Weight

Day 5 定义：

```math
GrossTradedWeight_t
=
\sum_i|\Delta w_i|
```

而 portfolio turnover 使用 half-L1 convention：

```math
Turnover_t
=
\frac{1}{2}
\left(
\sum_i|\Delta w_i|
+
|\Delta w_{cash}|
\right)
```

Production：

```text
Gross traded weight total = 186.24369232
Total turnover             = 93.62184616
```

二者接近 2 倍关系。

需要注意：

> Transaction cost / slippage 使用的是 gross stock traded weight，而不是 turnover。

因此不能直接使用：

```text
annualized turnover × cost bps
```

计算实际 transaction cost。

---

# 12. Performance Summary

`summarize_performance(...)` 直接消费 Day 5 backtest daily summary：

```python
summarize_performance(daily_summary)
```

返回：

```text
annualized_return
annualized_volatility
sharpe_ratio
max_drawdown
total_turnover
average_daily_turnover
annualized_turnover
ending_nav
cumulative_return
```

IC / ICIR 不在这里重新计算。

它们仍属于：

```text
Research Layer
```

后续 End-to-End pipeline 再统一展示。

---

# 13. Production Results

Data period：

```text
2021-01-04 ~ 2025-12-31
```

Baseline：

```text
Factor:       momentum_20d
Portfolio:    Long-only Q5
Weighting:    Equal weight
Rebalance:    Weekly
Execution:    Next global trading-date close
Transaction:  5 bps
Slippage:     5 bps
```

最终结果：

| Metric | Result |
|---|---:|
| Annualized Return | 11.3505% |
| Annualized Volatility | 24.3017% |
| Sharpe Ratio | 0.5635 |
| Max Drawdown | -35.6364% |
| Total Turnover | 93.6218 |
| Average Daily Turnover | 0.07725 |
| Annualized Turnover | 19.4659 |
| Ending NAV | 1.67713 |
| Cumulative Return | 67.7131% |

---

# 14. Gross vs Net Performance

Day 5 production result：

```text
Gross cumulative return: 102.06%
Net cumulative return:    67.71%
```

说明 transaction cost 和 slippage 对策略具有明显影响。

完整链路：

```text
Factor
    ↓
Signal
    ↓
Target Portfolio
    ↓
Weight Drift
    ↓
Execution
    ↓
Turnover
    ↓
Transaction Cost / Slippage
    ↓
Gross Return
    ↓
Net Return
    ↓
NAV
    ↓
Sharpe / Drawdown / CAGR
```

这也是从 factor research 转换到真实 strategy backtest 时非常重要的一层：

> Predictive signal does not automatically translate into strong net portfolio performance.

---

# 15. IC / ICIR vs Sharpe

Factor Research 和 Portfolio Analytics 衡量的是不同对象。

## IC

每天计算 cross-sectional correlation：

```math
IC_t
=
Corr(
Factor_{i,t},
FutureReturn_{i,t}
)
```

回答：

> Factor 是否能够预测股票之间未来收益的相对排序？

---

## ICIR

```math
ICIR
=
\frac{Mean(IC_t)}
{Std(IC_t)}
```

回答：

> Factor predictive power 是否稳定？

---

## Sharpe

```math
Sharpe
=
\frac{Mean(r_t)}
{Std(r_t)}
\sqrt{252}
```

回答：

> 最终 portfolio 每承担一单位 return volatility 获得多少 return？

所以：

```text
IC / ICIR
    → Factor Research

CAGR / Volatility / Sharpe / MDD
    → Portfolio Performance
```

高 IC 不保证高 Sharpe。

中间还会受到：

- portfolio construction
- rebalance frequency
- turnover
- transaction cost
- slippage
- position sizing
- factor correlation

等因素影响。

---

# 16. Baseline Interpretation

当前 baseline：

```text
Annualized Return:      11.35%
Annualized Volatility:  24.30%
Sharpe Ratio:            0.56
Max Drawdown:          -35.64%
Annualized Turnover:    19.47x
```

不能仅因为：

```text
Ending NAV = 1.677
```

就认为 momentum factor 已经构成稳定 alpha。

Day 3 research 中：

```text
Momentum Mean IC ≈ -0.0143
```

factor predictive power 较弱且 noisy。

与此同时：

- Sharpe 只有约 `0.56`
- Max Drawdown 约 `-35.6%`
- Weekly rebalance 产生较高 turnover
- Cost 明显侵蚀 gross performance

因此更合理的结论是：

> The simple weekly long-only momentum baseline produced positive historical PnL over this sample, but factor-level predictive evidence remains weak and noisy. High turnover materially reduces gross performance, while the strategy also experiences meaningful volatility and drawdown. The result should therefore be treated as a baseline backtest rather than evidence of robust alpha.

这符合 AlphaForge 的核心原则：

```text
Correctness > Return
```

不因为当前 PnL 为正就修改 factor definition 或进行 parameter tuning。

---

# 17. Tests

新增：

```text
tests/test_analytics.py
```

共 5 个高价值 correctness tests。

## CAGR

验证 compounded annualized growth：

```text
returns = [+10%, +10%]
```

对应：

```math
(1.1)(1.1)-1=21\%
```

---

## Volatility / Sharpe

验证：

```text
sample standard deviation
ddof = 1
sqrt(252) annualization
```

---

## Max Drawdown

使用：

```text
NAV = [1.0, 1.2, 0.9, 1.1]
```

验证：

```math
MDD=-25\%
```

---

## Flat Portfolio

验证：

```text
Annualized Return = 0
Volatility        = 0
Max Drawdown      = 0
Sharpe            = NaN
```

---

## Backtest Integration

直接将 Day 5 `daily_summary` 输入：

```python
summarize_performance(daily_summary)
```

验证：

- ending NAV alignment
- cumulative return
- turnover aggregation
- volatility non-negative
- drawdown non-positive

---

# 18. Verification

Analytics tests：

```bash
uv run pytest tests/test_analytics.py
```

Result：

```text
5 passed
```

Backtest + Analytics：

```bash
uv run pytest tests/test_backtest.py tests/test_analytics.py
```

Result：

```text
12 passed
```

Production：

```bash
uv run python scripts/run_analytics.py
```

成功输出完整 performance summary。

---

# 19. Day 6 Takeaways

Day 6 最重要的 Quant concepts：

```text
CAGR
    = compounded wealth growth

Volatility
    = return dispersion

Sharpe
    = arithmetic return / volatility

Max Drawdown
    = worst historical peak-to-trough loss

Turnover
    = trading intensity
```

同时需要明确：

```text
Factor quality
    ↓
Portfolio construction
    ↓
Execution
    ↓
Turnover / Cost
    ↓
Net Return
    ↓
Risk-adjusted Performance
```

因此：

```text
IC ≠ Return ≠ Sharpe
```

一个 factor 即使存在一定 predictive power，也必须经过完整 portfolio 和 execution pipeline 后才能评价真实投资价值。

---

# 20. Week 1 Progress

```text
Day 1 — Data            ✅
Day 2 — Factors         ✅
Day 3 — Research        ✅
Day 4 — Portfolio       ✅
Day 5 — Backtest        ✅
Day 6 — Analytics       ✅
Day 7 — End-to-End      ⏳
```

Next：

> 将独立的 Data → Factor → Research → Portfolio → Backtest → Analytics 模块整合为一条 config-driven End-to-End baseline pipeline。

