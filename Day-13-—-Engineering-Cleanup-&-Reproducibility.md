# Day 13 — Engineering Cleanup & Reproducibility

## 1. 目标

前 12 天已经完成了 AlphaForge 的主要 Quant workflow：

```text
Market Data
→ Factor
→ Research
→ Portfolio
→ Execution
→ PnL
→ Analytics
```

以及进一步的：

```text
Data Quality
Research Robustness
Out-of-Sample Evaluation
Cost Sensitivity
Factor Combination
```

Day 13 不再增加新的 Quant 功能，而是对现有项目进行一次 targeted engineering cleanup。

核心目标：

```text
clean APIs
+ centralize frozen configuration
+ reduce meaningful duplication
+ improve runner readability
+ strengthen reproducibility
+ preserve Quant correctness
```

原则仍然是：

```text
Correctness > Return
simple correct Python
targeted cleanup > large refactor
```

本次没有新增 factor、strategy、optimizer、execution model 或其他研究功能。

---

## 2. 为什么 Quant 项目需要 Engineering Cleanup？

研究型代码很容易随着实验不断增加而逐渐出现：

```text
runner A → 自己加载数据
runner B → 自己计算 factors
runner C → 自己硬编码 baseline 参数
runner D → 自己配置 cost
...
```

单独看每个脚本可能都能运行，但长期会产生几个风险：

1. 同一个 baseline assumption 被复制到不同位置；
2. 不同实验可能无意中使用不同参数；
3. research result 很难准确复现；
4. public API 与 implementation helper 边界逐渐混乱；
5. 一次代码修改可能悄悄改变历史实验结果。

对于 Quant Research，更重要的问题不是：

> 代码能不能跑？

而是：

> 某一个研究结果到底是由什么数据、什么配置、什么代码和什么 timing semantics 产生的？

因此 Day 13 的核心主题实际上是：

> **Reproducibility。**

---

## 3. Reproducibility

一个 Quant experiment 可以抽象成：

```text
Result
=
f(
    Data,
    Code,
    Configuration
)
```

因此类似：

```text
Sharpe = 0.5635
```

本身并不是完整的实验描述。

它实际上隐含了：

```text
Data
CSI300 universe
2021–2025
hfq adjusted OHLCV

Factor
momentum_20d

Portfolio
weekly rebalance
Q5
long only
equal weight

Execution
next global trading-date close

Cost
5 bps transaction cost
5 bps slippage

Analytics
252 trading days/year

Result
Sharpe = 0.5635
```

如果其中某一项发生变化：

```text
universe
adjustment
factor window
rebalance schedule
execution delay
transaction cost
missing-data handling
```

最终结果都可能发生明显变化。

因此 AlphaForge 将 canonical baseline assumptions 集中在：

```text
configs/baseline.toml
```

并通过一条 canonical pipeline：

```bash
uv run python scripts/run_pipeline.py
```

稳定复现 baseline results。

---

## 4. Frozen Baseline

Day 13 进一步明确：

```text
Frozen Baseline
        ≠
Experimental Research
```

当前 canonical baseline 保持：

```text
Factor:
momentum_20d

Portfolio:
weekly rebalance
Q5
long only
equal weight

Execution:
decision(t)
→ next global trading-date close execution

Transaction cost:
5 bps

Slippage:
5 bps

Annualization:
252 periods/year
```

Day 9–12 的：

```text
factor decay
multi-horizon research
OOS evaluation
cost sensitivity
factor combination
```

都属于 experimental / descriptive research。

这些实验可以读取 baseline assumptions，但不会反过来修改：

```text
configs/baseline.toml
```

例如 Day 12 的：

```text
combined_rank
combined_zscore
```

虽然表现出不同的 risk / return profile，但仍然只是 experimental strategies。

Canonical baseline 继续使用：

```text
momentum_20d
```

这样可以避免根据已经看到的研究结果不断修改 baseline，降低：

```text
data snooping
research degrees of freedom
overfitting
```

风险。

---

## 5. Config Cleanup

当前 baseline config：

```toml
[data]
processed_path = "data/processed/ohlcv_hfq.parquet"

[factors]
momentum_window = 20
reversal_window = 5
volatility_window = 20

[research]
forward_horizon = 1
n_quantiles = 5
factors = ["momentum_20d", "reversal_5d", "volatility_20d"]

[portfolio]
factor = "momentum_20d"
n_quantiles = 5

[backtest]
transaction_cost_bps = 5.0
slippage_bps = 5.0

[analytics]
periods_per_year = 252

[output]
directory = "outputs/baseline"
```

Day 13 的核心调整是：

> 所有 baseline stage runners 统一读取 canonical config，而不是各自复制 baseline assumptions。

例如 OOS runner 现在直接读取：

```python
research_config["forward_horizon"]
research_config["n_quantiles"]
research_config["factors"]
```

因此：

```text
baseline research definition
        =
OOS research definition
```

避免同一个概念在多个 runner 中出现不同 hard-coded values。

---

## 6. Baseline Config vs Experiment Configuration

并不是所有数字都应该放进：

```text
baseline.toml
```

需要区分两种 configuration。

### 6.1 Baseline Assumption

例如：

```text
momentum window = 20
forward horizon = 1
n_quantiles = 5
transaction cost = 5 bps
slippage = 5 bps
```

这些定义 canonical strategy / research workflow。

适合进入：

```text
baseline.toml
```

### 6.2 Experiment Scenario

例如：

```text
cost scenarios:
0 / 5 / 10 / 20 / 30 / 50 bps

robustness horizons:
1 / 2 / 5 / 10

factor decay lags:
0 / 1 / 2 / 3 / 4 / 5 / 10
```

这些是某个 experiment 自己要比较的 scenario。

它们不属于 baseline definition。

因此没有为了消灭所有 literal values 而强行加入：

```text
baseline.toml
```

这避免了把一个简单 config 逐渐发展成复杂的 experiment framework。

---

## 7. API Cleanup

Day 13 review 重点检查：

```text
public API
vs
internal implementation
```

AlphaForge 的核心 API 仍然保持简单。

Factor：

```python
momentum(...)
reversal(...)
volatility(...)
```

Research：

```python
compute_forward_return(...)
compute_daily_ic(...)
summarize_ic(...)
```

Portfolio：

```python
build_long_only_top_quantile_portfolio(...)
```

Backtest：

```python
run_backtest(...)
```

Analytics：

```python
summarize_performance(...)
```

这些函数定义清晰的 module contract。

---

## 8. API Surface

API surface 可以理解为：

```text
caller
   ↓
public API
----------------
implementation
```

例如调用 backtest：

```python
positions, daily = run_backtest(
    market_data,
    portfolio,
    transaction_cost_bps=5.0,
    slippage_bps=5.0,
)
```

调用者只需要理解：

```text
Input
market data
target portfolio
cost assumptions

Output
position panel
daily backtest summary
```

而不需要知道内部具体如何实现：

```text
past-only close marking
weight drift
execution event
cash leg
turnover
cost accounting
```

这使不同层职责保持清晰：

```text
Portfolio Layer
→ desired target allocation

Backtest Layer
→ actual execution / position / PnL
```

---

## 9. Removing Irrelevant Public API

项目初始 scaffold 中仍然存在 Day 0 的：

```text
hello
```

placeholder package / CLI API。

它与 AlphaForge Quant workflow 无关。

Day 13 将其从 public API 和 CLI 中移除。

这属于一个简单但重要的 cleanup：

> Public API 应该表达项目真正提供的能力，而不是保留无关 scaffold。

---

## 10. Reducing Meaningful Duplication

多个 research / backtest runner 都需要：

```text
market data
→ momentum
→ reversal
→ volatility
```

之前这些代码存在重复。

Day 13 提取：

```python
compute_baseline_factors(...)
```

其 contract：

```text
Input:
market data
factor config

Output:
market data + three configured baseline factors
```

实现保持非常简单：

```python
result = market_data.copy()

result["momentum_20d"] = ...
result["reversal_5d"] = ...
result["volatility_20d"] = ...
```

该 helper 的目的只是消除稳定、明确的 duplication。

没有进一步创建：

```text
FactorEngine
FactorRegistry
ExperimentManager
StrategyFactory
PipelineContext
```

等不必要 abstraction。

---

## 11. 为什么不追求极致 DRY？

工程中常见原则：

```text
DRY
=
Don't Repeat Yourself
```

但 Quant Research 中，duplication 并不是唯一需要考虑的问题。

如果为了 DRY 把所有 research workflows 都包装到一个高度通用的 framework 中，反而可能隐藏重要的 Quant semantics。

一个典型例子是 OOS。

OOS factor research：

```text
period-local research labels
```

而 OOS strategy evaluation：

```text
continuous trading state
```

这两者的时间边界语义不同。

因此 Day 10 runner 仍然显式保持：

```text
compute factors
→ period-local factor research

compute portfolio
→ continuous backtest
→ period analytics
```

而不是为了减少几行代码直接复用整个：

```python
run_pipeline(...)
```

这体现了一个重要工程原则：

> **Readability and semantic clarity can be more important than eliminating every duplicated line.**

---

## 12. Runner Cleanup

Runner 的职责统一保持：

```text
load
→ compute
→ summarize
→ save
```

例如：

```text
Loading config...
Loading market data...
Computing baseline factors...
Running research...
Running backtest...
Saving outputs...
```

library code：

```text
src/alphaforge/
```

主要负责：

```text
computation
```

runner：

```text
scripts/
```

负责：

```text
orchestration
progress output
artifact saving
```

没有引入复杂 logging framework。

AlphaForge 当前不需要：

```text
distributed tracing
structured logging
ELK
log rotation
observability platform
```

轻量 progress logging 已经足够支撑 research workflow。

---

## 13. Stable Artifacts

Canonical baseline pipeline 会稳定写入：

```text
outputs/baseline/
├── factor_research.csv
├── daily_backtest.parquet
└── performance.json
```

实验 runner 则使用独立固定文件名，例如：

```text
oos_factor_research.csv
oos_performance.csv
cost_sensitivity.csv
turnover_summary.csv
factor_combination_research.csv
factor_combination_strategy.csv
```

这样能够保证：

```text
same experiment
→ same artifact path
```

而不是每次运行生成随机或时间戳目录。

这使研究结果更容易：

```text
compare
inspect
version
reproduce
```

---

## 14. Tests Cleanup

Day 13 没有为了提高 test count 大量增加 edge-case tests。

测试继续优先保护：

```text
Quant correctness invariants
```

而不是低价值 API corner cases。

---

## 15. 什么是 Invariant？

Invariant 是：

> 只要系统正确，无论具体输入数据如何，都应该持续成立的性质。

例如 Factor：

```text
factor(t)
只能使用 <= t 的历史信息
```

Portfolio：

```text
active weights >= 0

active weights sum to 1
```

Backtest：

```text
decision(t)
→ cannot receive return before execution(t+1)
```

Cost：

```text
higher cost
→ same trading path
→ lower net performance
```

OOS：

```text
analytics boundary
不能 reset trading state
```

这些测试比：

```text
empty DataFrame 是否抛异常
奇怪 dtype 是否支持
None 是否被拒绝
```

对 AlphaForge 更重要。

---

## 16. Day 13 新增测试

本次新增 / 加强 pipeline tests，主要覆盖以下内容。

### Frozen Config

确认 canonical baseline config 没有意外变化：

```text
20d momentum
5d reversal
20d volatility
1-step forward return
5 quantiles
momentum portfolio
5 + 5 bps friction
252 annualization
```

### Baseline Factor Helper

验证：

```python
compute_baseline_factors(...)
```

具有明确 copy semantics：

```text
input market data
不会被原地修改
```

### End-to-End Pipeline

tiny deterministic dataset 继续覆盖：

```text
data
→ factors
→ research
→ portfolio
→ backtest
→ analytics
```

并检查：

```text
valid factor research outputs
valid correlation
non-empty portfolio
non-empty positions
finite net return
finite NAV
positive NAV
execution exists
performance keys exist
```

### Stable Output Contract

验证 canonical pipeline：

```text
factor_research.csv
daily_backtest.parquet
performance.json
```

使用稳定文件名，并可以再次写入同一 output directory。

---

## 17. OOS Config Consistency Fix

Engineering audit 发现：

> Day 10 OOS research 的 horizon 之前没有读取 baseline config。

现在 OOS runner 使用：

```python
horizon=research_config["forward_horizon"]
```

并同时读取：

```python
research_config["factors"]
research_config["n_quantiles"]
```

因此 OOS evaluation 与 canonical research definition 保持一致。

当前：

```text
forward_horizon = 1
```

没有发生变化。

因此该调整属于 configuration consistency cleanup，而不是 Quant semantics 修改。

---

## 18. Semantic Freeze

Day 13 明确没有修改以下内容。

### Data

```text
hfq adjusted OHLC
unbalanced observed panel
no synthetic OHLCV rows
```

### Factor

```text
momentum
reversal
volatility
factor windows
factor timing
```

### Research

```text
forward return
cross-sectional rank
Spearman IC
ICIR
quantile assignment
Q5-Q1 definition
factor decay
OOS boundaries
```

### Portfolio

```text
momentum baseline
weekly rebalance
Q5
long only
equal weight
NaN exclusion
tie semantics
```

### Backtest

```text
decision(t)
→ next global trading-date close execution
```

以及：

```text
weight drift
past-only marking
turnover
transaction cost
slippage
net return
NAV
PnL
```

### Analytics

```text
annualized return
sample volatility
Sharpe
max drawdown
turnover
```

因此：

```text
No Quant semantics changed.
```

---

## 19. Production Validation

本地运行：

```bash
uv run pytest tests/test_pipeline.py
```

结果：

```text
3 passed
```

完整测试：

```bash
uv run pytest
```

结果：

```text
198 passed
2 expected ConstantInputWarning
```

warnings 来自 constant input 下 Spearman correlation 未定义，属于已有预期行为。

---

## 20. Canonical Pipeline Regression

重新运行：

```bash
uv run python scripts/run_pipeline.py
```

生产数据：

```text
Rows:        352,215
Symbols:     300
Date range:  2021-01-04 to 2025-12-31
```

Factor Research：

| Factor | IC Days | Mean IC | ICIR | Q5-Q1 |
|---|---:|---:|---:|---:|
| `momentum_20d` | 1,191 | -0.01432920 | -0.06249886 | 0.00029679 |
| `reversal_5d` | 1,206 | 0.02155429 | 0.10352345 | -0.00020740 |
| `volatility_20d` | 1,191 | -0.03175493 | -0.12444022 | 0.00080208 |

Portfolio：

```text
Decision count: 256
```

Backtest：

```text
Execution count:    255
Total turnover:     93.62184616
Ending NAV:         1.67713085
Cumulative return:  67.71308486%
```

Analytics：

```text
Annualized return:      11.35049130%
Annualized volatility:  24.30165667%
Sharpe ratio:            0.56351490
Max drawdown:          -35.63637308%
Annualized turnover:    19.46592841
```

这些结果与 cleanup 前的 frozen baseline 完全一致。

因此可以确认：

```text
Engineering cleanup
→ no baseline result drift
```

---

## 21. 为什么没有继续重构？

Day 13 特别避免：

```text
simple project
→ enterprise architecture
```

没有加入：

```text
AbstractFactor
BaseResearchRunner
ExperimentManager
ConfigRegistry
StrategyFactory
ResultRepository
```

原因是 AlphaForge 当前的目标不是构建大型 Quant 平台，而是展示：

```text
Quant correctness
research workflow
backtesting
engineering judgment
performance optimization
```

一个好的 engineering decision 不一定是：

> 增加更多 abstraction。

有时更合理的是：

> 保持简单代码，只消除真正影响 correctness、readability 和 reproducibility 的 duplication。

---

## 22. 面试中的 Engineering Story

如果面试官问：

> How did you make your research pipeline reproducible?

可以回答：

```text
I keep the canonical strategy assumptions in a frozen TOML config.

All baseline runners consume the same configuration instead of
hard-coding factor windows, research horizons, portfolio parameters,
transaction costs and output locations independently.

I also extracted the repeated baseline factor computation into a
small shared helper while deliberately avoiding a generic research
framework, because different experiments can have important timing
semantics.

For example, OOS factor labels are period-local, while the trading
state remains continuous across evaluation boundaries.

The canonical pipeline writes deterministic artifacts to stable paths,
and the regression suite protects timing, portfolio, execution,
cost and PnL invariants.

After the cleanup, all 198 tests passed and the production baseline
results were unchanged.
```

---

## 23. Day 13 最终结果

Day 13 完成后，AlphaForge 从：

```text
working research code
```

进一步变成：

```text
reproducible research project
```

本次核心成果：

```text
1. Removed irrelevant scaffold API
2. Centralized frozen baseline assumptions
3. Unified runner configuration
4. Extracted one small shared baseline factor helper
5. Improved lightweight runner logging
6. Strengthened stable artifact / pipeline tests
7. Preserved all Quant semantics
8. Verified 198 tests
9. Verified no production baseline drift
```

最终：

```text
Data
+ Frozen Config
+ Deterministic Code
        ↓
Canonical Pipeline
        ↓
Stable Research Artifacts
        ↓
Reproducible Results
```

---

## 24. Next

Day 14：

```text
Resume Ready
```

重点将从继续开发代码转向：

```text
README
Architecture
Results
Limitations
Project positioning
Resume bullets
Interview story
```

目标：

> 将一个正确、可运行、可复现的 Quant project 转换成可以直接用于 GitHub、简历和 Quant Developer 面试 deep dive 的项目。