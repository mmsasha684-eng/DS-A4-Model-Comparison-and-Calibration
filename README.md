# DS-A4: Model Comparison and Calibration Lab

## Project Overview

This project compares three machine learning models
for predicting student academic failure.

## Dataset

- Student Performance Dataset
- 395 observations
- Binary classification
- Target: Final grade below 10

## Models

- Logistic Regression (Baseline)
- Random Forest
- Gradient Boosting

## Evaluation Methods

- Identical cross-validation folds
- ROC-AUC and Average Precision
- Brier Score and calibration analysis
- Bootstrap confidence intervals
- Paired model comparison
- Subgroup error analysis
- Cost-based threshold selection
- Sensitivity analysis

## Main Results

Logistic Regression achieved the highest ROC-AUC
(0.6839) and Average Precision (0.5244).

Random Forest achieved the lowest Brier Score
(0.2039).

The selected Logistic Regression threshold was
0.43 under an assumed intervention capacity of 30%
and a false-negative to false-positive cost ratio
of 5:1.

## Repository Contents

- DS_A4_Model_Comparison_and_Calibration.ipynb
- DS_A4_Report.pdf
- DS_A4_Results.zip
- README.md

## Reproducibility

1. Download the notebook and results archive.
2. Extract the results archive.
3. Obtain the original student-mat.csv dataset.
4. Open the notebook in Google Colab.
5. Upload the dataset.
6. Check the recorded environment and dependencies.
7. Select Runtime > Run all.

Random seed: 42.

## Limitations

The dataset is relatively small. Intervention costs
and capacity are hypothetical. Threshold selection
requires independent validation before deployment.

## AI Assistance

ChatGPT was used for coding assistance,
methodological guidance, and report organization.
Further details are documented in the notebook.
## Dataset Source and Reference

Cortez, P. (2008). Student Performance [Dataset].
UCI Machine Learning Repository.

DOI: https://doi.org/10.24432/C5TG7T

Dataset file: student-mat.csv
License: Creative Commons Attribution 4.0 (CC BY 4.0).
