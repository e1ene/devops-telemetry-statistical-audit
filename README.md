# CI/CD & Engineering Telemetry Statistical Audit

An exploratory statistical analysis of 1,000 software build and repository telemetry records evaluating distribution shapes, tail-risk SLAs, and cross-metric dependencies.

## Key Findings

1. **Bimodal Build Durations ("Phantom Average" Trap):** `Build_Duration_seconds` has a global mean of `57.36s`, yet **0% of builds fall between `38.60s` and `66.68s`**. Builds separate into two distinct operational regimes: fast/incremental builds ($n = 504$, $\mu = 30.05\text{s}$) and slow/full builds ($n = 496$, $\mu = 85.11\text{s}$).
2. **Heavy Right-Skew in Bug Resolution & Repo Size:** `Bug_Fix_Time_hours` ($\text{skew} = 2.13$) has a median of `2.78 hrs` vs. a mean of `3.84 hrs`, with P95 latency reaching `11.22 hrs`. `Repository_Size_MB` ($\text{skew} = 4.03$) has a median of `53.47 MB` vs. a P99 of `328.24 MB`. SLA targets should rely on **medians and P90/P95 percentiles** rather than parametric averages.
3. **Cross-Metric Independence:** Spearman rank correlations across all 28 metric pairs fall within $|\rho| \le 0.08$. Repository size does not degrade build duration ($\rho = 0.01$), and higher test coverage (`40%–100%`) does not slow down daily commit velocity ($\rho = -0.02$).

## Tech Stack & Methodology
* **Python:** `pandas`, `numpy`, `scipy.stats`, `matplotlib`, `seaborn`
* **Statistical Methods:** Shapiro-Wilk normality testing, skewness/kurtosis diagnostics, IQR outlier detection, regime segmentation, and non-parametric Spearman rank correlation.
