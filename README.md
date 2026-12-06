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
| Chemical Dataset Preparation & Curation Explorer | Bioactivity data collection, molecular standardization, duplicate detection, activity labels, decoys, descriptors, fingerprints, quality control, and feature preprocessing | [Launch application](https://sgvallve.github.io/ChemML-EduTools-Interactive/animations/01_chemical_dataset_preparation_explorer.html) | [HTML file](animations/01_chemical_dataset_preparation_explorer.html) |
| Cross-Validation & Model Generalization Explorer | K-fold cross-validation, leave-one-out, performance metrics, scaffold splitting, stratification, and model generalization | [Launch application](https://sgvallve.github.io/ChemML-EduTools-Interactive/animations/02_cross_validation_explorer.html) | [HTML file](animations/02_cross_validation_explorer.html) |
| Binary Classification & Performance Metrics Explorer | Binary classification, confusion matrix, accuracy, precision, recall, specificity, and class imbalance | [Launch application](https://sgvallve.github.io/ChemML-EduTools-Interactive/animations/03_binary_classification_explorer.html) | [HTML file](animations/03_binary_classification_explorer.html) |
| ROC Curve & Classifier Performance Explorer | Decision thresholds, ROC curves, AUC, classifier performance, and optimal threshold selection | [Launch application](https://sgvallve.github.io/ChemML-EduTools-Interactive/animations/04_roc_explorer.html) | [HTML file](animations/04_roc_explorer.html) |

## 1. Chemical Dataset Preparation & Curation Explorer

An interactive application designed to illustrate how raw chemical and bioactivity data can be collected, curated, and prepared for machine learning in drug discovery.

The application follows a simulated virtual screening campaign aimed at discovering new inhibitors of the SARS-CoV-2 main protease (Mpro). It presents a 13-stage workflow, combining illustrative Python code in a notebook-style panel with visual previews of the results and contextual educational explanations.

### Main features

- Interactive navigation and animated progression through 13 stages, organized into four phases: data collection, data curation, feature generation and quality control, and machine learning preparation.
- Collection of bioactivity data from public databases and scientific literature, harmonization of IC50 units, and introduction to pIC50.
- Molecular structure standardization, duplicate identification using canonical SMILES or InChIKeys, aggregation of comparable activity measurements, and assignment of activity labels.
- Illustration of decoy selection as an optional strategy for expanding the negative class.
- Introduction to molecular descriptors, fingerprints, and combined molecular representations, with an example based on RDKit descriptors.
- Visual exploration of outliers, missing values, constant and low-variance features, and correlations between descriptors.
- Preparation of a curated dataset, separation of molecular features and activity labels, and introduction to data splitting, imputation, and feature scaling.
- Dynamic dataset counters, simulated DataFrame previews, and before-and-after scaling examples.
- Detailed educational explanations and Learn more sections with Python methods and links to relevant databases, software, and documentation.

### Learning objectives

- Understand the main steps involved in preparing chemical datasets for machine learning.
- Recognize the importance of data provenance, consistent bioactivity measurements, molecular standardization, and duplicate handling.
- Distinguish experimentally confirmed inactive compounds from decoys and understand the potential biases introduced by decoy selection.
- Understand the differences between molecular descriptors and fingerprints.
- Recognize common data quality problems and explore appropriate strategies for handling outliers, missing values, and uninformative or redundant features.
- Distinguish molecular input features from target variables and recognize potential sources of data leakage.
- Understand why imputation and scaling parameters should be estimated from training data and consistently applied to validation and test data.

The dataset and results are simulated for educational purposes. Python code is illustrative; the application does not execute Python, query bioactivity databases, or calculate molecular descriptors or decoys using external software.

## 2. Cross-Validation & Model Generalization Explorer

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

## 3. Binary Classification & Performance Metrics Explorer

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

## 4. ROC Curve & Classifier Performance Explorer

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

Each application is distributed as a standalone HTML file in the `animations/` directory. Download the HTML file from the table above and open it in a modern web browser. Alternatively, the applications can be hosted on GitHub Pages for direct browser access.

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
