# ROC Curve & Classifier Performance Explorer

[![ROC Curve & Classifier Performance Explorer screenshot](../screenshots/04_roc_explorer.png)](https://sgvallve.github.io/ChemML-EduTools-Interactive/animations/04_roc_explorer.html)

**[Launch interactive application](https://sgvallve.github.io/ChemML-EduTools-Interactive/animations/04_roc_explorer.html)** · [HTML source](04_roc_explorer.html) · [Back to main README](../README.md)

An interactive application designed to illustrate how decision thresholds affect binary classification performance and how Receiver Operating Characteristic (ROC) curves are constructed and interpreted.

The application uses a ranked dataset of compounds with known experimental activity and predicted scores to demonstrate the relationship between decision thresholds, classification outcomes, and ROC curves.

## Main features

- Five predefined classifier scenarios with different predictive performances.
- Interactive adjustment of the decision threshold.
- Dynamic confusion matrix and classification performance metrics.
- Step-by-step construction of the ROC curve.
- Visualization and interpretation of the Area Under the ROC Curve (ROC-AUC).
- Identification of optimal decision thresholds using three different criteria:
  - Youden's J statistic
  - Maximum accuracy
  - Maximum F1-score
- Contextual help explaining the main concepts and calculations.

## Learning objectives

- Understand how decision thresholds affect classification outcomes.
- Understand the relationship between sensitivity and specificity.
- Learn how ROC curves are constructed.
- Interpret ROC-AUC values.
- Compare classifiers with different predictive performances.
- Understand how different optimization criteria can lead to different optimal decision thresholds.
