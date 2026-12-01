# Customer Behavior – Statistical Analysis Report

**Data:** 5,000 customers, 7 columns, no duplicate IDs. Missing values: Gender 97, Region 175, PurchaseAmount 150, ProductCategory 526, Churn 265, CampaignGroup 185. Each test uses all rows that have the variables involved (pairwise deletion); nothing was imputed. Significance level α = 0.05.

**Data-quality flag:** 102 customers have PurchaseAmount = exactly 0 (looks like a floor/clipping at zero, or non-purchasers). They are kept in all main results; sensitivity checks without them are noted.

| # | Question | Answer |
|---|---|---|
| 1 | Mean / median / mode | Mean **1,003.95**, median **998.08**, mode **0** (artifact of the 102 zeros). Without zeros: mean 1,025.52, median 1,009.58, most common 50-wide bin 800–850. |
| 2 | Outliers | IQR fences [-306.5, 2,307.2] → **15 high outliers** (2,316 – 2,689), 0 low. Only 9 points have \|z\| > 3. Mild; ~0.3% of rows. |
| 3 | Skewness / kurtosis | Skew **0.106** (≈ symmetric), excess kurtosis **-0.262** (slightly flatter than normal). Excluding zeros: skew 0.20, kurtosis -0.26. |
| 4 | Gender difference | Male 1,019.18 vs Female 987.87. Welch t = 2.23, **p = 0.025**; Mann-Whitney p = 0.023. Statistically significant but tiny (Cohen's d = 0.065, ≈ 31 units, ~3%). |
| 5 | Category vs churn | Churn rate: Electronics 40.8%, Fashion 42.0%, Grocery 41.4%. χ² = 0.40, df = 2, **p = 0.82**, Cramér's V = 0.01. **No relationship.** |
| 6 | Spend by region | Means: North 1,013, East 1,010, South 998, West 995. ANOVA F = 0.39, **p = 0.76**; Kruskal-Wallis p = 0.84; Levene p = 0.17. **No significant difference.** |
| 7 | Campaign A vs B | A 1,011.95 (n=2,350) vs B 994.34 (n=2,318). Difference 17.6, 95% CI [-10.2, 45.4]. Welch **p = 0.21**; Mann-Whitney p = 0.15. A is higher numerically, but **not significantly**, so neither campaign can be declared better. |
| 8 | Normal? | **Approximately, but not strictly.** Shapiro, D'Agostino and Anderson-Darling reject normality (p < 0.001; expected with n ≈ 4,850, where tiny deviations become significant). Skew/kurtosis are small and the Q-Q plot is close to the line, so the distribution is bell-shaped but slightly flat with a spike at 0. Rejection persists after removing zeros, so it isn't only the zeros. |
| 9 | Central Limit Theorem | Resampling 5,000 times: sample-mean SD = 213.7 (n=5), 88.1 (n=30), 48.0 (n=100), matching σ/√n (215.6, 88.0, 48.2). Sampling distribution of the mean is normal even at small n, so t-tests, ANOVA and CIs on means are valid despite the Q8 result. Larger samples shrink uncertainty by √n. |
| 10 | 95% CI for mean | **(990.38, 1,017.52)**, SE = 6.92. Bootstrap CI (990.39, 1,017.81) agrees. Excluding zeros: (1,012.3, 1,038.7). |

## Churn drivers (the project goal)
Overall churn is ~41%. None of the available variables significantly predicts it:

- Gender p = 0.30, Region p = 0.25, CampaignGroup p = 0.32, ProductCategory p = 0.82
- PurchaseAmount: churned 1,003 vs retained 1,000, p = 0.84
- Logistic regression on all predictors: no coefficient significant (all p > 0.08)

## Insights and recommendations
1. Customers look statistically homogeneous: segmenting by gender, region, category or campaign explains almost nothing about spend or churn. The only significant effect (gender spend) is too small to act on.
2. Campaign A vs B is inconclusive. To detect a ~17-unit lift (d ≈ 0.04) you would need roughly 10,000 customers per group; consider a larger or longer test.
3. Churn needs other data (tenure, purchase frequency, recency, support tickets, discounts) – these columns can't explain it.
4. Investigate the 102 zero-amount rows and the missing values (ProductCategory is 10.5% missing) before relying on the results for decisions.

## Files
- `customer_analysis.py` – reproducible Python script (pandas, scipy, statsmodels, seaborn)
- `analysis_output.txt` – full printed results
- `analysis_charts.png` – histogram, boxplot, Q-Q plot, region boxplot, churn by category, CLT demo
