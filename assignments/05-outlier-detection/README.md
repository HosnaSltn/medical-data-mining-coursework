# Assignment 05 · Outlier detection

The notebook flags extremes column by column and prints the rows identified by each rule. The [synthetic workbook](synthetic-outlier-detection.xlsx) contains three numeric variables with planted extremes.

| Rule | Threshold used in the submission |
| --- | --- |
| Three-sigma | Flag when `abs(x − mean) > 3 × sample standard deviation`. |
| Hampel | Flag when `abs(x − median) > 5 × 1.6 × median(abs(x − median))`. |
| Tukey | Flag below `Q1 − 1.5 × IQR` or above `Q3 + 1.5 × IQR`, where `IQR = Q3 − Q1`. |

The submission uses the medians of the values strictly below and above the overall median for the Tukey quartiles. Ties can change the result compared with a percentile implementation. The median and median absolute deviation reduce sensitivity to extremes. Inspect a flagged value and check its provenance before deciding how to handle it.

[Runnable notebook](outlier-detection.ipynb) · [Redacted Persian submission](submission-fa.pdf)
