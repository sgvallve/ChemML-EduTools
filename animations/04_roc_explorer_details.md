# ROC Curve & Classifier Performance Explorer

[![ROC Curve & Classifier Performance Explorer screenshot](../screenshots/04_roc_explorer.png)](https://sgvallve.github.io/ChemML-EduTools/animations/04_roc_explorer.html)

**[Launch interactive application](https://sgvallve.github.io/ChemML-EduTools/animations/04_roc_explorer.html)** · [Source code](https://github.com/sgvallve/ChemML-EduTools/blob/main/animations/04_roc_explorer.html) · [Back to main README](https://github.com/sgvallve/ChemML-EduTools/blob/main/README.md)

An interactive application designed to illustrate how decision thresholds affect binary classification performance and how Receiver Operating Characteristic (ROC) curves are constructed and interpreted.

The application uses a simulated ranked dataset of compounds with assigned activity labels and prediction scores to demonstrate the relationship between decision thresholds, classification outcomes, and ROC curves.

## Main features

- Five predefined classifier scenarios with different predictive performances.
- Interactive adjustment of the decision threshold.
- Dynamic confusion matrix and classification performance metrics.
- Step-by-step construction of the ROC curve.
- Visualization and interpretation of the Area Under the ROC Curve (ROC-AUC).
- Calculation and interpretation of the enrichment factor at 20% (EF20%).
- Identification of optimal decision thresholds using three different criteria:
  - Youden's J statistic
  - Maximum accuracy
  - Maximum F1-score
- Contextual help explaining the main concepts and calculations.

## Classifier scenarios

The application includes five predefined, simulated classifier scenarios. Each contains 20 compounds: 8 assigned as active and 12 as inactive. The same set of prediction scores is used in all scenarios, but the positions of active and inactive compounds in the ranked list differ, illustrating different levels of discriminative performance.

| Classifier scenario | ROC-AUC | Educational purpose |
|---|---:|---|
| Perfect classifier | 1.0000 | All active compounds are ranked above all inactive compounds. |
| Excellent classifier | 0.9896 | Almost perfect discrimination, with only one active–inactive pair incorrectly ordered. |
| Good classifier | 0.8229 | Active compounds tend to receive higher scores, but some inactive compounds are ranked above active compounds. |
| Random classifier | 0.5000 | Illustrates chance-level discrimination; an actual random ranking may yield a different AUC. |
| Worse than random | 0.2083 | Inactive compounds tend to receive higher scores than active compounds, illustrating a ranking below the random baseline. |

The ROC-AUC values refer to the full ranked list. Changing the decision threshold changes the confusion matrix and threshold-dependent metrics, but not ROC-AUC or the enrichment factor at 20% (EF20%). Comparing scenarios helps illustrate how ranking quality influences ROC curves and early enrichment.

All scenarios are simulated examples designed for educational purposes. The activity labels and prediction scores are predefined and do not represent actual experimental bioactivity data or predictions obtained by training machine learning models. The ROC curve, ROC-AUC, confusion matrix, enrichment factor, and other performance metrics are calculated directly from these simulated data in the browser.

## Learning objectives

- Understand how decision thresholds affect classification outcomes.
- Understand the relationship between sensitivity and specificity.
- Learn how ROC curves are constructed.
- Interpret ROC-AUC values.
- Compare classifiers with different predictive performances.
- Understand how different optimization criteria can lead to different optimal decision thresholds.

## Acknowledgments

The ROC Curve & Classifier Performance Explorer was inspired by the [AI4Chemical Sciences Bootcamp ROC-AUC interactive figure](https://julschleinitz.github.io/ai4chemistry-bootcamp/lectures/roc-auc.html).
