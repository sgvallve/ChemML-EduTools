# ChemML Interactive

### Interactive Learning Tools for Cheminformatics and Machine Learning

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

## Overview

ChemML Interactive is a collection of interactive educational web applications designed to facilitate the understanding of fundamental concepts in cheminformatics, machine learning, and computer-aided drug design.

The tools combine interactive visualizations, numerical examples, real-time calculations, and contextual explanations to encourage active learning and experimentation.

Each application is developed as a standalone HTML file using HTML, CSS, and JavaScript. No installation, external software, or server-side processing is required. All calculations are performed locally in the user's web browser.

The collection is intended for students, educators, and researchers interested in exploring computational methods and their applications in chemistry, biology, and drug discovery.

## Available Tools

| Interactive tool | Main concepts | Interactive application | Source code |
|---|---|---|---|
| Cross-Validation & Model Generalization Explorer | K-fold cross-validation, leave-one-out, performance metrics, scaffold splitting, stratification, and model generalization | [Launch application](https://sgvallve.github.io/ChemML-EduTools-Interactive/cross_validation_explorer.html) | [HTML file](cross_validation_explorer.html) |
| Binary Classification & Performance Metrics Explorer | Binary classification, confusion matrix, accuracy, precision, recall, specificity, and class imbalance | [Launch application](https://sgvallve.github.io/ChemML-EduTools-Interactive/binary_classification_explorer.html) | [HTML file](binary_classification_explorer.html) |
| ROC Curve & Classifier Performance Explorer | Decision thresholds, ROC curves, AUC, classifier performance, and optimal threshold selection | [Launch application](https://sgvallve.github.io/ChemML-EduTools-Interactive/roc_explorer.html) | [HTML file](roc_explorer.html) |

## 1. Cross-Validation & Model Generalization Explorer

An interactive application designed to illustrate how cross-validation is used to evaluate predictive models and how different data splitting strategies affect the estimation of model performance and generalization.

The application uses a dataset of 100 compounds and simulated prediction outcomes to demonstrate the training and validation process across folds. It also compares splitting strategies using the same compounds within each pair of scenarios.

### Main features

- Interactive visualization of k-fold cross-validation with k = 2, 3, 4, 5, 10, or 100 (leave-one-out cross-validation).
- Animated, step-by-step visualization of training and validation folds.
- Selection of performance metrics: accuracy, precision, recall (sensitivity), specificity, and F1-score (accuracy only in leave-one-out mode).
- Fold-specific confusion matrix counts and performance scores.
- Progressive calculation of the mean and standard deviation of the selected metric across folds.
- Comparison of random and scaffold-based splitting for datasets containing chemical series.
- Comparison of random and stratified splitting for imbalanced datasets.
- Contextual help and scenario-specific educational explanations, including the combination of scaffold grouping and class stratification.

### Learning objectives

- Understand how k-fold and leave-one-out cross-validation work.
- Distinguish between training, validation, and independent test sets.
- Understand how fold-specific performance scores are summarized using the mean and standard deviation.
- Recognize how structural similarity between training and validation compounds can lead to overly optimistic performance estimates.
- Understand how scaffold-based splitting can assess generalization to unfamiliar chemical series.
- Explore the role of stratification in preserving class proportions across folds.
- Recognize that the choice of splitting strategy and evaluation metric should reflect the intended application of the predictive model.

Performance scores are simulated for educational purposes and do not represent results from actual model training. Differences between scenarios illustrate possible outcomes rather than universal effects of a splitting strategy.

## 2. Binary Classification & Performance Metrics Explorer

An interactive application designed to help users understand how binary classification models are evaluated.

Compounds are represented visually according to their experimental activity and predicted classification, allowing users to explore the relationship between the confusion matrix and different classification performance metrics.

### Main features

- Visual representation of experimentally active and inactive compounds.
- Identification of true positives (TP), true negatives (TN), false positives (FP), and false negatives (FN).
- Dynamic confusion matrix.
- Interactive calculation and visual interpretation of accuracy, precision, recall (sensitivity), and specificity.
- Nine predefined classifier scenarios, including balanced and imbalanced datasets.
- Custom classifier with user-defined TP, TN, FP, and FN values (up to 40 compounds in total).
- Interactive highlighting of the regions involved in each metric.
- Contextual help and scenario-specific educational explanations.

### Learning objectives

- Understand the relationship between experimental and predicted classifications.
- Understand how classification performance metrics are calculated.
- Explore the differences between high-precision and high-recall classifiers.
- Understand the impact of class imbalance on classification performance.
- Recognize why high accuracy does not necessarily indicate a good predictive model.

## 3. ROC Curve & Classifier Performance Explorer

An interactive application designed to illustrate how decision thresholds affect binary classification performance and how Receiver Operating Characteristic (ROC) curves are constructed and interpreted.

The application uses a ranked dataset of compounds with known experimental activity and predicted scores to demonstrate the relationship between decision thresholds, classification outcomes, and ROC curves.

### Main features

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

### Learning objectives

- Understand how decision thresholds affect classification outcomes.
- Understand the relationship between sensitivity and specificity.
- Learn how ROC curves are constructed.
- Interpret ROC-AUC values.
- Compare classifiers with different predictive performances.
- Understand how different optimization criteria can lead to different optimal decision thresholds.

## How to Use

Each application is distributed as a standalone HTML file. Download the HTML file from the table above and open it in a modern web browser. Alternatively, the applications can be hosted on GitHub Pages for direct browser access.

No installation, programming knowledge, or additional dependencies are required.

## Educational Approach

The applications are designed to promote active learning through visual exploration, experimentation, and immediate feedback.

The collection follows a common design philosophy:

- Interactive and intuitive visualizations.
- Real-time calculations and feedback.
- Illustrative numerical examples.
- Contextual explanations of scientific and computational concepts.
- Consistent visual design across applications.
- Browser-based execution without server-side processing.

The collection will be progressively expanded with additional interactive tools covering topics in cheminformatics, machine learning, molecular modeling, and computer-aided drug design.

## Author

**Santi Garcia-Vallve**  
Department of Biochemistry and Biotechnology  
Universitat Rovira i Virgili (URV)  
Tarragona, Spain

The applications were designed for educational purposes and developed with the assistance of ChatGPT.

## Acknowledgments

The ROC Curve & Classifier Performance Explorer was inspired by the [AI4Chemical Sciences Bootcamp ROC-AUC interactive figure](https://julschleinitz.github.io/ai4chemistry-bootcamp/lectures/roc-auc.html).

## License

Copyright © 2026 Santi Garcia-Vallve.

Except where otherwise noted, the original materials and applications in this repository are licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/).

You may share and adapt the licensed materials for non-commercial purposes, provided that you give appropriate credit, provide a link to the license, indicate whether changes were made, and distribute adaptations under the same license (or a compatible license permitted by its terms).

Commercial use is not permitted under this license. Separate permission from the relevant rights holder is required for commercial use not otherwise permitted by law.

Third-party materials remain subject to their respective licenses.

See the [full license text](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.en) for the applicable terms.
