# Assignment 06 · Odds ratios in a 2 × 2 table

The assignment evaluates an association between two nominal variables in a cross-sectional exercise. In SPSS, **Analyze → Descriptive Statistics → Crosstabs** places the group variable in rows and the outcome in columns. Fix the reference group and outcome coding before interpreting the direction of the odds ratio.

| Synthetic group | Outcome present | Outcome absent |
| --- | ---: | ---: |
| Group A | 18 | 22 |
| Group B | 11 | 29 |

The odds ratio for A versus B is `(18 × 29) / (22 × 11) ≈ 2.16`. The standard error of its log is `sqrt(1/18 + 1/22 + 1/11 + 1/29)`. Exponentiating the endpoints of `log(OR) ± 1.96 × SE` gives an approximate 95% interval of `[0.85, 5.48]`. The interval contains 1, so this example does not establish an association at the 5% level.

[Redacted Persian submission](submission-fa.pdf)
