# Final exam · Worked methods

This walkthrough follows all ten questions. Questions that used course patient data have been reconstructed with symbolic or synthetic examples. [Redacted Persian submission](submission-fa.pdf)

## Q1. Compute the false discovery rate

In the hypothetical question, sensitivity is 0.80, specificity is 0.95, and prevalence is 0.10. The true-positive proportion is `0.80 × 0.10 = 0.08` and the false-positive proportion is `0.05 × 0.90 = 0.045`. Thus `PPV = 0.08 / (0.08 + 0.045) = 0.64` and `FDR = 1 − PPV = 0.36`.

## Q2. Flag outliers and inspect skewness

Find the quartiles of the third variable, then compute `IQR = Q3 − Q1`. Flag values outside `[Q1 − 1.5 × IQR, Q3 + 1.5 × IQR]`. The notebook applies the original median-of-halves convention and also computes Pearson's second skewness coefficient, `3 × (mean − median) / sample SD`. Judge the flags alongside distribution shape and a review of how the observations were generated or collected. [Q2 notebook](outlier-q2.ipynb)

## Q3. Measure association in an eligible subgroup

Define subgroup eligibility first. In SPSS the submission used **Data → Select Cases**, then **Analyze → Descriptive Statistics → Explore** and **Analyze → Correlate → Bivariate**. Inspect the paired scatterplot and distributions, then choose a rank-based measure for a monotonic association when that is the question of interest.

For an invented subset, take paired `x` values `[1, 2, 3, 4, 5, 6]` and `y` values `[65, 55, 60, 45, 50, 40]`. Their squared rank differences sum to 66, so Spearman's ρ is `1 − 6 × 66 / (6 × 35) ≈ −0.886`. The sign describes the direction and the magnitude describes rank association. A separate significance assessment addresses sampling variability.

## Q4. Compare odds and outcome proportions

| Synthetic exposure | Outcome present | Outcome absent |
| --- | ---: | ---: |
| Exposed | 33 | 27 |
| Unexposed | 19 | 41 |

The odds ratio is `(33 × 41) / (27 × 19) ≈ 2.64`. The approximate 95% interval is `[1.25, 5.55]`, obtained from `exp(log(OR) ± 1.96 × sqrt(1/33 + 1/27 + 1/19 + 1/41))`. The ratio of outcome proportions is `(33/60) / (19/60) ≈ 1.74`. In a cross-sectional analysis this second quantity is a prevalence ratio. A prospective risk ratio requires follow-up and a defined time horizon.

## Q5. Standardise variables and compare conditioning

Add an intercept column to the design. Compute the condition number of the raw design, standardise each predictor by subtracting its mean and dividing by its sample standard deviation, and recompute with the intercept included. Inspect the correlation matrix alongside the condition numbers. A large change after standardisation can indicate that differing scales contributed to poor conditioning. Pairwise correlations can miss dependencies involving several columns. [Q5 notebook](scaling-q5.ipynb)

## Q6. Specify and interpret binary logistic regression

The submission used **Analyze → Regression → Binary Logistic** in SPSS, declared categorical predictors explicitly, and requested predicted probabilities, odds-ratio confidence intervals, and the Hosmer–Lemeshow statistic. Choose reference categories and outcome coding up front. The intercept models baseline log-odds when predictors are zero or in their reference categories. Its p-value alone is insufficient grounds for removing it.

In an illustrative model, let `logit(p) = −1 + log(2) × exposure + 0.1 × score`. Holding `score` fixed, changing `exposure` from 0 to 1 doubles the fitted odds. At `score = 0`, the fitted probabilities for the two groups are approximately 0.269 and 0.424. Exponentiate a coefficient and its confidence bounds to express them on the odds-ratio scale.

## Q7. Evaluate the 0.50 threshold

Classify scores at or above 0.50 as positive. Count true positives (TP), true negatives (TN), false positives (FP), and false negatives (FN) by fold. Pool the five synthetic fold confusion matrices to calculate the metrics below. [Q7 notebook](threshold-q7.ipynb)

| Threshold | TP | TN | FP | FN | Sensitivity | Specificity | PPV | NPV | Accuracy |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.50 | 65 | 83 | 18 | 14 | 82.3% | 82.2% | 78.3% | 85.6% | 82.2% |
| 0.30 | 77 | 50 | 51 | 2 | 97.5% | 49.5% | 60.2% | 96.2% | 70.6% |

Sensitivity is `TP/(TP+FN)`, specificity is `TN/(TN+FP)`, PPV is `TP/(TP+FP)`, NPV is `TN/(TN+FN)`, and accuracy is `(TP+TN)/N`.

## Q8. Compare the cost of two thresholds

Recompute predictions at 0.30. In this synthetic example, reducing the threshold catches 12 additional positives and adds 33 false positives. At the exam's illustrative costs, `4 × FN + FP`, the 0.50 threshold costs `4 × 14 + 18 = 74` and the 0.30 threshold costs `4 × 2 + 51 = 59`. These figures demonstrate the trade-off under one cost assumption. PPV changes with population prevalence even if sensitivity and specificity stay fixed. [Q8 notebook](threshold-q8.ipynb)

## Q9. Prevent leakage with nested cross-validation

Fitting a scaler before splitting lets training use information from held-out features. Selecting features before splitting can also leak held-out outcomes. Place every fitted preprocessing step and the estimator in a single pipeline.

Within each outer training split, tune hyperparameters using only inner folds. Refit the selected pipeline on the full outer training split and evaluate once on that outer test split. Aggregate outer-fold scores to estimate the performance of the tuning procedure. Leakage can make discrimination estimates overly optimistic.

## Q10. Distinguish calibration from discrimination

AUROC measures ranking. Calibration assesses whether predicted probabilities agree with observed frequencies. A calibration intercept near 0 and slope near 1 are desirable under the usual logistic recalibration definition. Use a reliability plot as well when comparing models with similar discrimination.

For example, squaring all probabilities between 0 and 1 preserves the ranking and therefore preserves AUROC. It lowers each probability in the open interval and changes calibration. A fit measure such as McFadden's pseudo-R² answers a separate question about improvement in log-likelihood over the intercept-only model.

## Synthetic inputs

- [Outlier and scaling CSV](synthetic-outlier-data.csv) contains generated variable values with planted extremes.
- [Cross-validation CSV](synthetic-cv-predictions.csv) contains generated scores, labels, and five fold numbers. It serves as an input for confusion-matrix calculations.
