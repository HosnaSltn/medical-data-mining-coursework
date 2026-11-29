![Medical Data Mining Coursework Portfolio](assets/coursework-banner.png)

# Medical Data Mining Coursework

Eight assignments and a ten-question final covering data preparation, statistical association, and evaluation of clinical prediction models. The portfolio pairs Persian submission excerpts with English notes and runnable Python notebooks.

## Selected results

| Feature scaling and conditioning | Classification thresholds |
| :---: | :---: |
| ![Screenshot showing the condition number falling after feature scaling in Assignment 3](assets/scaling-notebook-screenshot.png) | ![Synthetic comparison showing higher sensitivity and lower specificity at a threshold of 0.30](assets/threshold-comparison.png) |
| [Assignment 03 notebook](assignments/03-feature-scaling/scaling-condition-number.ipynb) | [Final exam threshold walkthrough](final-exam/#q7-evaluate-the-050-threshold) |

## Coursework index

| Assignment | Topic | Materials |
| :---: | --- | --- |
| 01 | Data mining and predictive analytics | [Notes](assignments/01-data-mining-and-prediction/) · [Persian PDF](assignments/01-data-mining-and-prediction/submission-fa.pdf) |
| 02 | Classification, estimation, and prognosis | [Notes](assignments/02-classification-and-prognosis/) · [Persian PDF](assignments/02-classification-and-prognosis/submission-fa.pdf) |
| 03 | Feature scaling and numerical stability | [Notes](assignments/03-feature-scaling/) · [Notebook](assignments/03-feature-scaling/scaling-condition-number.ipynb) · [Output PDF](assignments/03-feature-scaling/notebook-output-fa.pdf) · [Conclusions PDF](assignments/03-feature-scaling/conclusions-fa.pdf) |
| 04 | Correlation and normality | [Notes](assignments/04-correlation/) · [Persian PDF](assignments/04-correlation/submission-fa.pdf) |
| 05 | Three-sigma, Hampel, and Tukey outliers | [Notes](assignments/05-outlier-detection/) · [Notebook](assignments/05-outlier-detection/outlier-detection.ipynb) · [Persian PDF](assignments/05-outlier-detection/submission-fa.pdf) |
| 06 | Odds ratios and confidence intervals | [Notes](assignments/06-odds-ratio/) · [Persian PDF](assignments/06-odds-ratio/submission-fa.pdf) |
| 07 | Logistic regression pseudo-R² | [Notes](assignments/07-pseudo-r-squared/) · [Persian PDF](assignments/07-pseudo-r-squared/submission-fa.pdf) |
| 08 | Prevalence and false discovery rate | [Notes](assignments/08-prevalence-and-fdr/) · [Persian PDF](assignments/08-prevalence-and-fdr/submission-fa.pdf) |
| Final | Diagnostic metrics, outliers, association, logistic regression, thresholds, leakage, and calibration | [Ten-question walkthrough and notebooks](final-exam/) · [Persian PDF](final-exam/submission-fa.pdf) |

## Run the notebooks

Use Python 3.11 or later. From the repository root, install the dependencies and open JupyterLab.

```sh
python -m pip install -r requirements.txt
python -m jupyter lab
```

Open a notebook from its own folder in JupyterLab and choose **Run All Cells**. The relevant synthetic CSVs or Excel workbook are already beside each notebook. Assignment 03 generates its example directly in Python.

## Data provenance

The original submissions were reviewed for patient-level data, identifiers, and results derived from course patient records. The shared PDFs retain reviewed excerpts. The runnable materials use independently generated examples, and all notebook output cells were cleared. The [source-file inventory](MATERIALS.md) shows how each supplied file is represented.
