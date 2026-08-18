
# Day 9 — Research Robustness

## 1. Overview

Day 9 的目标是检查 baseline factors 的 **Research Robustness（研究稳健性）**。

Day 3 已经回答：

> Factor 在 1-step forward return 上的 IC 是多少？

Day 9 进一步回答：

- Factor 在不同 forward horizons 上是否稳定？
- Signal 的 predictive power 会随着时间如何 decay？
- Full-sample IC 是否只由少数年份驱动？
- 不同 robustness metrics 是否给出一致的研究结论？

本阶段只做 **descriptive robustness analysis**。

不根据结果：

- 选择 best horizon
- 修改 factor window
- 修改 factor direction
- 调整 portfolio rebalance frequency
- 对 baseline 做 parameter tuning

核心分析：

```text
Factor(t)
    │
    ├── Multi-Horizon Research
    │      ├── t → t+1
    │      ├── t → t+2
    │      ├── t → t+5
    │      └── t → t+10
    │
    ├── Factor Decay
    │      ├── t → t+1
    │      ├── t+1 → t+2
    │      ├── t+2 → t+3
    │      └── ...
    │
    └── Yearly IC Stability
           ├── 2021
           ├── 2022
           ├── 2023
           ├── 2024
           └── 2025
```

---

## 2. Multi-Horizon Forward Return

### 2.1 Definition

对于 formation date `t`，`h`-step forward return 定义为：

```text
forward_return(t, h) = P(t+h) / P(t) - 1
```

例如：

```text
h = 1  → return(t → t+1)
h = 2  → return(t → t+2)
h = 5  → return(t → t+5)
h = 10 → return(t → t+10)
```

然后在每个 formation date 做 cross-sectional Spearman IC：

```text
IC(t, h)
= SpearmanCorr(
    Factor(t),
    ForwardReturn(t, h)
)
```

Day 9 使用：

```text
horizons = [1, 2, 5, 10]
```

### 2.2 Available-Observation Semantics

AlphaForge Data Layer 使用 **unbalanced observed panel**。

因此：

```text
t + h
```

表示：

> per-symbol future available-observation offset

而不是：

> strict exchange-calendar trading-session offset

例如：

```text
Monday     observed
Tuesday    missing
Wednesday  observed
```

对于该 symbol：

```text
Monday 的 horizon = 1
```

对应 Wednesday 的 next available observation。

Day 9 延续 Day 3 的 research timing contract，不修改该语义。

---

## 3. Factor Decay

Multi-horizon analysis 和 factor decay 回答的是两个不同的问题。

### 3.1 Multi-Horizon

Multi-horizon 使用累计 forward return：

```text
P(t+h) / P(t) - 1
```

例如：

```text
factor(t)
    ↓
return(t → t+5)
```

回答：

> 当前 signal 与未来不同 holding horizon 的 cumulative return 有什么关系？

### 3.2 Decay Return

Factor decay 固定 formation-date factor：

```text
factor(t)
```

然后把未来 one-step return interval 向后移动。

定义：

```text
decay_return(t, lag=k)
= P(t+k+1) / P(t+k) - 1
```

对应：

```text
lag = 0:
factor(t) → return(t → t+1)

lag = 1:
factor(t) → return(t+1 → t+2)

lag = 2:
factor(t) → return(t+2 → t+3)
```

然后计算：

```text
decay_IC(t, k)
= SpearmanCorr(
    Factor(t),
    DecayReturn(t, k)
)
```

Day 9 使用：

```text
lags = [0, 1, 2, 3, 4, 5, 10]
```

### 3.3 Key Correctness Invariant

必须满足：

```text
decay lag = 0
==
forward horizon = 1
```

即：

```text
P(t+1) / P(t) - 1
```

实现中 `lag=0` 直接复用现有 1-step forward-return implementation，并由 deterministic test 验证。

同时 decay 必须始终使用 formation-date：

```text
factor(t)
```

不能错误使用：

```text
factor(t+k)
```

否则会改变研究问题并造成 timing / alignment bug。

---

## 4. Multi-Horizon Results

### 4.1 Momentum 20d

| Horizon | Valid IC Days | Mean IC | ICIR | Q5-Q1 Mean |
|---:|---:|---:|---:|---:|
| 1 | 1191 | -0.01432920 | -0.06249886 | 0.00029679 |
| 2 | 1190 | -0.01452612 | -0.06604244 | 0.00042596 |
| 5 | 1187 | -0.01542102 | -0.07283305 | 0.00062804 |
| 10 | 1182 | -0.01857031 | -0.08948986 | 0.00029403 |

Interpretation：

- 所有 horizons 上 Mean IC 都为负。
- Predictive relationship 较弱。
- 随 horizon 增长，negative IC 略有增强。
- 整体仍属于 weak / noisy signal。
- 没有稳定 positive momentum alpha 的证据。

---

### 4.2 Reversal 5d

| Horizon | Valid IC Days | Mean IC | ICIR | Q5-Q1 Mean |
|---:|---:|---:|---:|---:|
| 1 | 1206 | 0.02155429 | 0.10352345 | -0.00020740 |
| 2 | 1205 | 0.01439332 | 0.07362202 | -0.00009052 |
| 5 | 1202 | 0.00727173 | 0.03823394 | -0.00012586 |
| 10 | 1197 | 0.00622264 | 0.03266437 | -0.00082532 |

Mean IC：

```text
H=1     0.02155
H=2     0.01439
H=5     0.00727
H=10    0.00622
```

Interpretation：

> `reversal_5d` 的 predictive relationship 主要集中在较短 horizon，并随着 horizon 增长明显减弱。

这是典型的 short-lived signal pattern。

---

### 4.3 Volatility 20d

| Horizon | Valid IC Days | Mean IC | ICIR | Q5-Q1 Mean |
|---:|---:|---:|---:|---:|
| 1 | 1191 | -0.03175493 | -0.12444022 | 0.00080208 |
| 2 | 1190 | -0.03397301 | -0.13464029 | 0.00145014 |
| 5 | 1187 | -0.02778272 | -0.11091756 | 0.00339800 |
| 10 | 1182 | -0.02593504 | -0.10355749 | 0.00629665 |

Interpretation：

- 所有 horizons 上 Mean IC 都为负。
- Negative rank relationship 在 `h=1` 到 `h=10` 之间没有快速消失。
- 相比 Reversal，Volatility 的 predictive relationship 更 persistent。

---

## 5. Factor Decay Results

### 5.1 Momentum 20d

| Lag | Mean IC | ICIR |
|---:|---:|---:|
| 0 | -0.01432920 | -0.06249886 |
| 1 | -0.01033565 | -0.04422814 |
| 2 | -0.00923649 | -0.03990490 |
| 3 | -0.00853519 | -0.03727920 |
| 4 | -0.00825883 | -0.03622123 |
| 5 | -0.00481054 | -0.02124146 |
| 10 | -0.00833558 | -0.03798001 |

整体表现：

```text
weak negative
→ some attenuation
→ non-monotonic noise
```

存在一定衰减，但不是 clean monotonic decay。

---

### 5.2 Reversal 5d

| Lag | Mean IC | ICIR |
|---:|---:|---:|
| 0 | 0.02155429 | 0.10352345 |
| 1 | 0.01204611 | 0.05813245 |
| 2 | 0.00760575 | 0.03777330 |
| 3 | 0.00553533 | 0.02753039 |
| 4 | 0.00172225 | 0.00858515 |
| 5 | 0.00188520 | 0.00939292 |
| 10 | 0.00423668 | 0.02203830 |

这是三个 factors 中最明显的 decay：

```text
lag 0     0.0216
  ↓
lag 1     0.0120
  ↓
lag 2     0.0076
  ↓
lag 3     0.0055
  ↓
lag 4     0.0017
```

Interpretation：

> `reversal_5d` 的 predictive information 主要集中在 signal formation 后最早几个 observations。

到 lag 4–5 时，IC 已接近 0。

---

### 5.3 Volatility 20d

| Lag | Mean IC | ICIR |
|---:|---:|---:|
| 0 | -0.03175493 | -0.12444022 |
| 1 | -0.03279714 | -0.12809147 |
| 2 | -0.03210162 | -0.12541150 |
| 3 | -0.03127993 | -0.12213694 |
| 4 | -0.03027386 | -0.11806418 |
| 5 | -0.02987910 | -0.11647371 |
| 10 | -0.02947452 | -0.11583474 |

Decay curve：

```text
lag 0     -0.0318
lag 1     -0.0328
lag 2     -0.0321
lag 3     -0.0313
lag 5     -0.0299
lag 10    -0.0295
```

Interpretation：

> High-volatility stocks 与较低 future return rank 的关系在至少未来 10 个 available observations 内保持相对 persistent。

Factor decay analysis 并不预设 signal 一定快速 decay。

它测量的是 **predictive persistence**。

---

## 6. Yearly IC Stability

### 6.1 Momentum 20d

| Year | Mean IC | ICIR |
|---:|---:|---:|
| 2021 | -0.01056921 | -0.04917796 |
| 2022 | -0.01258497 | -0.05026259 |
| 2023 | -0.01782710 | -0.08405958 |
| 2024 | -0.00296899 | -0.01183594 |
| 2025 | -0.02740053 | -0.12763778 |

五年 Mean IC 全部为负。

Interpretation：

> Sign relatively stable，但 magnitude 较弱且存在明显年度波动。

---

### 6.2 Reversal 5d

| Year | Mean IC | ICIR |
|---:|---:|---:|
| 2021 | 0.03010830 | 0.16648390 |
| 2022 | 0.02465863 | 0.11416065 |
| 2023 | 0.00322757 | 0.01729672 |
| 2024 | 0.00455955 | 0.01841465 |
| 2025 | 0.04535878 | 0.22531863 |

五年 Mean IC 全部为正，但 magnitude 明显变化：

```text
2021–2022    relatively strong
2023–2024    close to zero
2025         stronger again
```

因此：

> Direction stable, magnitude unstable.

---

### 6.3 Volatility 20d

| Year | Mean IC | ICIR |
|---:|---:|---:|
| 2021 | -0.01156337 | -0.05017047 |
| 2022 | -0.03014409 | -0.14071275 |
| 2023 | -0.04889107 | -0.22027272 |
| 2024 | -0.05024698 | -0.17026172 |
| 2025 | -0.01634385 | -0.05475518 |

五年 Mean IC 全部为负，但 magnitude 明显 time-varying。

整体来看，三个 baseline factors 都表现出：

```text
sign stability > magnitude stability
```

这说明单独报告 full-sample Mean IC 不足以描述 factor behavior。

---

## 7. IC vs Q5-Q1

Day 9 中存在一个重要现象：

```text
Momentum:
Mean IC < 0
Q5-Q1 > 0

Reversal:
Mean IC > 0
Q5-Q1 < 0

Volatility:
Mean IC < 0
Q5-Q1 > 0
```

这并不构成数学矛盾。

### 7.1 Spearman IC

Spearman IC 衡量：

> 整个 cross-section 中 factor rank 与 future-return rank 的 monotonic relationship。

```text
IC
= Corr(
    Rank(Factor),
    Rank(Return)
)
```

它主要关注 ranking，而不是 raw return magnitude。

### 7.2 Q5-Q1

Q5-Q1 定义：

```text
Q5-Q1
= Mean(Return of Q5)
- Mean(Return of Q1)
```

只比较 highest-factor bucket 和 lowest-factor bucket 的 raw arithmetic mean return。

因此：

```text
IC
→ 整个 cross-section 的 rank relationship

Q5-Q1
→ 两个 extreme buckets 的 raw mean return spread
```

当 quantile profile non-monotonic，或者 raw arithmetic mean 受到 tail observations 影响时，两者可以出现不同 sign。

因此不存在下面这个强制关系：

```text
sign(IC) == sign(Q5-Q1)
```

---

## 8. Quantile Return Profiles

### Momentum 20d

```text
Q1 = 0.00057108
Q2 = 0.00039494
Q3 = 0.00036988
Q4 = 0.00076541
Q5 = 0.00086787
```

Profile 并不 monotonic。

虽然：

```text
Q5 > Q1
```

但整个 Q1 → Q5 ranking 并不存在稳定递增关系。

### Reversal 5d

```text
Q1 = 0.00079411
Q2 = 0.00049486
Q3 = 0.00055488
Q4 = 0.00051615
Q5 = 0.00058671
```

同样明显 non-monotonic。

### Volatility 20d

```text
Q1 = 0.00043811
Q2 = 0.00023851
Q3 = 0.00034920
Q4 = 0.00069692
Q5 = 0.00124019
```

Raw mean return profile 同样不能被简单解释为稳定 monotonic relationship。

因此当前 baseline results 不构成稳定 alpha evidence。

---

## 9. Quantile Summary Semantic Fix

Day 9 targeted review 发现一个 research-summary semantics issue。

原实现计算：

```text
mean(daily Q5 - daily Q1)
```

即只使用 Q1 / Q5 同时存在的 paired daily observations。

项目 contract 要求：

```text
mean(Q5 return) - mean(Q1 return)
```

因此当前 exact definition 为：

```text
top_minus_bottom
= q5_mean - q1_mean
```

在完整 paired observations 下：

```text
mean(X - Y)
==
mean(X) - mean(Y)
```

但存在 missing observations 时，两者可能不同。

当前 production dataset 中，修复前后最终 Q5-Q1 数值恰好一致。

该修改不影响：

```text
Factor definitions
IC / ICIR
Quantile assignment
Portfolio Q5 selection
Backtest
Turnover
Transaction cost
Slippage
PnL
Analytics
```

只修正 Research layer 的 summary statistic exact semantics。

---

## 10. Overlapping Forward Returns

对于：

```text
horizon = 5
```

相邻 formation dates 的 forward returns：

```text
t     → t+5
t+1   → t+6
```

包含大量相同 return periods。

因此 longer-horizon forward returns 存在：

> overlapping observations

例如：

```text
valid IC days = 1187
```

并不代表存在：

```text
1187 fully independent statistical observations
```

Daily IC series 可能存在 serial dependence。

Day 9 不引入：

- Newey-West / HAC
- bootstrap
- p-value inference
- statistical significance optimization

因此 ICIR 在这里用于：

> descriptive robustness comparison

而不是严格的 significance test。

---

## 11. Why We Do Not Tune the Baseline

Day 9 的结果不能直接用于：

```text
选择历史最优 horizon
修改 factor window
修改 factor direction
选择最优 decay lag
调整 rebalance frequency
```

否则很容易产生：

```text
data snooping
parameter tuning
overfitting
```

正确 research workflow：

```text
Baseline Definition
        ↓
Factor Research
        ↓
Robustness Analysis
        ↓
Out-of-Sample Evaluation
```

AlphaForge 继续坚持：

```text
Correctness > Return
```

不因为某个 historical result 更漂亮而修改 baseline definitions。

---

## 12. APIs

Day 9 新增主要 APIs：

### `compute_decay_return(...)`

计算：

```text
P(t+k+1) / P(t+k) - 1
```

并保持结果对齐到 formation row `t`。

### `compute_factor_decay_ic(...)`

固定使用：

```text
factor(t)
```

计算不同 lag 下的 daily cross-sectional Spearman IC。

### `summarize_yearly_ic(...)`

按 formation-date calendar year 汇总：

```text
valid_ic_days
mean_ic
ICIR
```

### `run_research_robustness(...)`

统一执行：

```text
Multi-Horizon Research
+ Factor Decay
+ Yearly IC Stability
```

---

## 13. Outputs

运行：

```bash
uv run python scripts/run_research_robustness.py
```

生成：

```text
outputs/baseline/research_horizons.csv
outputs/baseline/factor_decay.csv
outputs/baseline/yearly_ic_stability.csv
```

---

## 14. Validation

Targeted tests：

```bash
uv run pytest tests/test_quantiles.py tests/test_research_robustness.py
```

Result：

```text
33 passed
```

完整 test suite：

```bash
uv run pytest
```

Result：

```text
176 passed
```

现有两个 `ConstantInputWarning` 来自 constant factor / return 下 Spearman correlation undefined 的 deterministic tests，不属于 correctness failure。

---

## 15. Key Takeaways

### Reversal

```text
short-lived
fast decay
```

`reversal_5d` 的 predictive IC 主要集中在 formation 后最早几个 observations。

### Volatility

```text
persistent negative rank association
slow / little decay
```

Negative rank relationship 在至少未来 10 个 available observations 内保持稳定。

### Momentum

```text
weak
negative
noisy
```

存在一定 attenuation，但没有 clean monotonic decay。

### Time Stability

三个 baseline factors 在 2021–2025 内：

```text
IC sign relatively stable
magnitude clearly time-varying
```

说明 full-sample Mean IC 不能单独代表 factor robustness。

---

## 16. Interview Summary

> I extended the baseline factor research from a single one-step forward return to multi-horizon and factor-decay analysis. Multi-horizon research measures how the formation-date factor relates to cumulative returns over different future holding horizons, while decay analysis keeps the original factor fixed and moves the future one-period return interval further away from the signal date. I also evaluated yearly IC stability instead of relying only on a full-sample aggregate. The results showed fast decay for short-term reversal, persistent negative rank association for volatility, and weak noisy behavior for momentum. I deliberately avoided selecting the historically best horizon because this stage was intended as robustness analysis rather than parameter tuning.

---

## 17. Status

```text
Day 9 — Research Robustness: DONE
```

Next:

```text
Day 10 — Out-of-Sample

Time-based train / validation / test split
→ evaluate factor robustness out of sample
→ understand and control overfitting / data snooping
```

