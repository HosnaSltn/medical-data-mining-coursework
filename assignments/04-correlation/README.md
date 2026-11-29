# Assignment 04 · Correlation and normality

Start with paired observations and define the eligible subgroup. For two quantitative variables, use a scatterplot to inspect form and outliers. Pearson measures linear association. Spearman measures monotonic association using ranks. Kendall's tau is another rank measure, based on concordant and discordant pairs.

The original workflow used **Data → Select Cases** to define the subgroup, **Analyze → Descriptive Statistics → Explore** to review distributions, and **Analyze → Correlate → Bivariate** with **Spearman** for the association. Review graphical diagnostics with any normality test. A small p-value provides evidence against the test's null and gives no measure of association by itself.

### Worked example with invented values

For six hypothetical paired observations, let `x = [1, 2, 3, 4, 5, 6]` and `y = [10, 30, 20, 40, 60, 50]`. With no ties, the sum of squared rank differences is 4. Spearman's ρ is `1 − 6 × 4 / (6 × 35) ≈ 0.886`. This is a positive monotonic association in the example. Association alone cannot establish causality.

[Redacted Persian submission](submission-fa.pdf)
