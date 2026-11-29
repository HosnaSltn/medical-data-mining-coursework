# Assignment 08 · Prevalence and false discovery rate

False discovery rate is the probability that the underlying outcome is negative given a positive test. For sensitivity `Se`, specificity `Sp`, and prevalence `p`:

```text
PPV = Se × p / (Se × p + (1 − Sp) × (1 − p))
FDR = 1 − PPV
```

| Prevalence used for the exercise | Sensitivity | Specificity | FDR |
| --- | ---: | ---: | ---: |
| 10% hypothetical scenario | 80% | 95% | 36.00% |
| 0.1% published aggregate for the studied subgroup | 80% | 95% | 98.42% |

The second row uses the rounded prevalence reported for overweight and obese schoolchildren screened in the Isfahan study. The calculation assumes the same operating characteristics under both prevalence scenarios. The published value applies to the study subgroup. [Moadab et al., 2010](https://pubmed.ncbi.nlm.nih.gov/19765232/)

[Reviewed Persian submission](submission-fa.pdf)
