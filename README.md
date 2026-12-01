# Statistics for Biomedical Sciences Using R

A textbook development project featuring R Markdown examples for teaching statistical concepts and their applications to biomedical research. The materials combine statistical methods, reproducible R code, visualizations, and interpretation using real-world and simulated biomedical data.

## Project Overview

The repository contains 25 chapters covering topics from introductory statistics to regression and survival analysis:

| Chapters | Topics |
| --- | --- |
| 01–08 | Introduction to R, descriptive statistics, probability distributions |
| 09–17 | Sampling distributions, confidence intervals, hypothesis testing, and chi-square tests |
| 18–20 | ANOVA, multiple comparisons, and nonparametric methods |
| 21–24 | Simple and multiple linear regression, variable selection, and logistic regression |
| 25 | Survival analysis |

## Featured Contribution: Survival Analysis (Chapter 25)

Chapter 25 presents worked examples of time-to-event analysis using clinical datasets and simulated studies, including:

- Survival time calculation, censoring indicators, and Kaplan–Meier estimation
- Cox proportional hazards regression and hazard ratio interpretation
- Proportional hazards diagnostics using Schoenfeld residuals
- Covariate-adjusted survival curves and stratified Cox models
- Cox models with time-varying coefficients for nonproportional hazards
- Time-dependent ROC analysis for predictive discrimination under censoring

## Tools and Data

- **Language and documentation:** R, R Markdown, and bookdown
- **Data manipulation and visualization:** dplyr, ggplot2, tibble, and lubridate
- **Statistical modeling:** survival, ggsurvfit, gtsummary, timeROC, and other R packages
- **Data:** NHANES, biomedical example datasets (including diabetes and lung cancer data), and simulated data

## Repository Structure

```text
Textbook-Project/
├── Chapters/    # Chapter-level R Markdown source files
└── README.md
```

## Getting Started

1. Clone or download this repository.
2. Open a chapter's `.Rmd` file in RStudio.
3. Install the R packages required by the selected chapter.
4. Run individual code chunks or knit the document where its dependencies and configuration are available.

For Chapter 25, the following packages are used:

```r
install.packages(c(
  "survival", "ggsurvfit", "gtsummary", "timeROC",
  "dplyr", "tibble", "lubridate"
))
```

## Project Status

These materials are textbook development source files for educational use. Some chapters may require additional packages or local configuration before rendering.
