# Binary Classification & Performance Metrics Explorer

[![Binary Classification & Performance Metrics Explorer screenshot](../screenshots/03_binary_classification_explorer.png)](https://sgvallve.github.io/ChemML-EduTools/animations/03_binary_classification_explorer.html)

**[Launch interactive application](https://sgvallve.github.io/ChemML-EduTools/animations/03_binary_classification_explorer.html)** · [Source code](https://github.com/sgvallve/ChemML-EduTools/blob/main/animations/03_binary_classification_explorer.html) · [Back to main README](https://github.com/sgvallve/ChemML-EduTools/blob/main/README.md)

An interactive application designed to help users understand how binary classification models are evaluated.

Simulated compounds are represented visually according to their assigned actual activity and predicted classification, allowing users to explore the relationship between the confusion matrix and different classification performance metrics.

## Main features

- Visual representation of experimentally active and inactive compounds.
- Identification of true positives (TP), true negatives (TN), false positives (FP), and false negatives (FN).
- Dynamic confusion matrix.
- Interactive calculation and visual interpretation of accuracy, precision, recall (sensitivity), and specificity.
- Nine predefined classifier scenarios, including balanced and imbalanced datasets.
- Custom classifier with user-defined TP, TN, FP, and FN values (up to 40 compounds in total).
- Interactive highlighting of the regions involved in each metric.
- Contextual help and scenario-specific educational explanations.

## Classifier scenarios

The application includes nine predefined, simulated classifier scenarios and a custom classifier. Each predefined scenario contains 40 compounds. Balanced datasets contain 20 active and 20 inactive compounds, whereas imbalanced datasets contain 4 active and 36 inactive compounds.

| Classifier scenario | Dataset | Educational purpose |
|---|---|---|
| Perfect classifier | Balanced | All predictions are correct; all four metrics reach 100%. |
| Good classifier | Balanced | Most predictions are correct. |
| Bad classifier | Balanced | Many active and inactive compounds are misclassified. |
| High-recall classifier | Balanced | Identifies most active compounds but also selects many inactive compounds. |
| High-precision classifier | Balanced | Most predicted actives are truly active, but many actual actives are missed. |
| Random classifier (idealized) | Balanced | Illustrates chance-level performance, with all four metrics equal to 50%. Actual random outcomes may vary. |
| Good classifier — imbalanced | Imbalanced | Demonstrates how high accuracy can coexist with low precision. |
| Always inactive — imbalanced | Imbalanced | Achieves 90% accuracy without identifying any active compounds; precision is undefined. |
| Always active — imbalanced | Imbalanced | Achieves 100% recall, but 0% specificity and only 10% precision. |
| Custom classifier | User-defined | Allows users to specify TP, TN, FP and FN counts for a total of 1–40 compounds and explore their effects on the metrics. |

The high-recall and high-precision scenarios both achieve 67.5% accuracy, illustrating how classifiers with identical accuracy can have very different predictive characteristics.

All scenarios use simulated classification outcomes designed for educational purposes. They do not represent actual experimental bioactivity data or predictions obtained by training machine learning models. The confusion matrix and performance metrics are calculated directly from the predefined or user-defined counts in the browser.

## Learning objectives

- Understand the relationship between experimental and predicted classifications.
- Understand how classification performance metrics are calculated.
- Explore the differences between high-precision and high-recall classifiers.
- Understand the impact of class imbalance on classification performance.
- Recognize why high accuracy does not necessarily indicate a good predictive model.
