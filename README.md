# Blog Post 10 — Applied Machine Learning: Who Earns More Than $50K?

This repository contains the code, data, and results for Blog Post 10:
**"Who Earns More Than $50K? A Complete Machine-Learning Workflow on 1994 Census Data"**
(Computational Methods for Economists).

The post runs one complete prediction workflow on the UCI Adult census data:

1. **The question** — predict whether a person earns more than $50,000 a year, and ask how
   much a flexible model actually buys over a simple rule.
2. **The comparison** — a random forest and gradient boosting against a no-skill benchmark
   (majority class) and an interpretable logistic regression.
3. **The protocol** — a stratified 70/30 train/test split, hyperparameters tuned by five-fold
   cross-validation *inside the training data only*, and a single final evaluation on the
   held-out test set. The decision threshold is chosen from cross-validated predictions, not
   from the test data.
4. **The interpretation** — permutation importance, partial dependence plots and logistic odds
   ratios, used to explain what the winning model learned and why it was chosen.

## Repository structure

```
blog10-repo/
├── README.md                        # this file
├── code/
│   └── blog-10_analysis.R            # standalone analysis script (extracted from the .Rmd)
├── posts/
│   └── blog-10.Rmd                   # the blog post source (renders to HTML)
├── data/
│   └── adult.csv                    # analysis-ready snapshot of the UCI Adult data
└── results/
    ├── cv_results.csv               # Table 1: five-fold cross-validated results
    ├── test_metrics.csv             # Table 2: held-out test metrics
    ├── roc_curves.png               # Figure 1: ROC curves on the test set
    ├── calibration.png              # Figure 2: calibration by decile
    ├── importance.png               # Figure 3: permutation importance (forest vs boosting)
    ├── pdp.png                      # Figure 4: partial dependence for the top numeric predictors
    ├── threshold_explorer.html      # interactive Plotly figure: threshold trade-offs
    └── session_info.txt             # R session used for the run
```

## How to reproduce

Requirements: R (tested with 4.6.1) and the packages `dplyr`, `tidyr`, `ggplot2`,
`randomForest`, `gbm`, `plotly`, `htmlwidgets`, `knitr`, `rmarkdown`.

From the repository root, run:

```r
source("code/blog10_analysis.R")
```

This rebuilds every table and figure in `results/`. All random draws are fixed with
`set.seed()`, so the numbers are reproducible. The script reads `data/adult.csv`; if that
snapshot is missing, it downloads the original archive from UCI and rebuilds it.

To render the post itself:

```r
rmarkdown::render("posts/blog10.Rmd", output_format = "html_document")
```

Rendering takes roughly 15 minutes on a laptop, almost all of it in the five-fold
cross-validation. The two computational chunks are cached (`blog10_cache/`); delete that
folder to force a full recomputation.

Pandoc is needed to render the post and to write the interactive figure as a single
self-contained HTML file. RStudio ships Pandoc; when running from a plain terminal, set
`RSTUDIO_PANDOC` to the folder that contains `pandoc.exe` (for a standard RStudio install:
`C:/Program Files/RStudio/resources/app/bin/quarto/bin/tools`). If Pandoc cannot be found,
the script still runs and saves the widget together with a `threshold_explorer_files/`
library folder instead of embedding it.

## Data

Source: **Adult** dataset, UCI Machine Learning Repository,
<https://archive.ics.uci.edu/dataset/2/adult> (extracted from the 1994 US Census Bureau
database; donor Ronny Kohavi, cited in Kohavi 1996). Both released files (`adult.data` and
`adult.test`) are combined, giving 48,842 raw records.

Cleaning, all documented in the code:

- `fnlwgt` (the census sampling weight) is dropped: it describes the survey design rather
  than the person.
- `education` (text) is dropped because it duplicates `education_num`.
- Missing codes (`?`) are kept as an explicit `Unknown` level instead of deleted.
- Categorical levels with fewer than 100 records are merged into `Other` (this matters for
  `native_country`), so every level is estimable.
- Exact duplicate rows are removed.

The resulting analysis file has **42,468 rows**, of which **24.6%** are above $50,000, and
12 predictors: age, workclass, education-years, marital status, occupation, relationship,
race, sex, capital gains, capital losses, weekly hours, native country.

## Protocol notes

- Split: stratified 70/30 → 29,728 training and 12,740 test records.
- Tuning grid: random forest `mtry` ∈ {3, 6} with 300 trees; gradient boosting
  (shrinkage 0.05, bag fraction 0.5) over depth ∈ {2, 3} × trees ∈ {150, 300}.
- Measures: AUC and log-loss (threshold-free), Brier score, and accuracy / sensitivity /
  specificity at an F1-optimal threshold taken from the cross-validated predictions.
- Class imbalance is handled at the threshold, not by resampling, so the predicted
  probabilities stay calibrated.

## Key results

Cross-validation (Table 1) and the held-out test set (Table 2):

| Model | CV AUC | Test AUC | Test log-loss | Test accuracy |
|---|---|---|---|---|
| Majority-class benchmark | 0.500 | 0.500 | — | 0.754 |
| Logistic regression | 0.903 | 0.903 | 0.329 | 0.828 |
| Random forest (`mtry` = 3) | 0.909 | 0.909 | 0.339 | 0.850 |
| Gradient boosting (depth 3, 300 trees) | **0.918** | **0.920** | **0.298** | **0.853** |

- At the F1-optimal threshold (0.375), gradient boosting has precision 0.693 and specificity
  0.895, against 0.621 and 0.846 for logistic regression.
- Permutation importance puts capital gains, relationship, education-years, age and
  capital losses at the top for both tree models.
- Partial dependence shows a kink in capital gains (flat below roughly $4,000, steep above),
  a steady education gradient, and an age profile that peaks around 45–50.
- Chosen model: **gradient boosting** — best cross-validated and test AUC, lowest log-loss,
  and an advantage traceable to shapes a linear model cannot represent.

## Author

Yuchen Chen, Computational Methods for Economists, Fall 2026.
