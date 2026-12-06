# ChemML-EduTools-Interactive

### Educational Infographics and Interactive Learning Tools for Cheminformatics and Machine Learning

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

## Overview

ChemML-EduTools-Interactive is a collection of educational infographics and interactive web applications introducing machine learning (ML) in computer-aided drug design, with an emphasis on bioactivity prediction and virtual screening.

The material was originally designed for undergraduate students in the early years of Bachelor's degrees in Biochemistry and Molecular Biology or Biotechnology. It may also be useful to students in other disciplines, educators, and anyone interested in learning the fundamentals of ML in drug discovery.

The collection combines concise visual explanations with interactive examples, numerical calculations and contextual guidance. Its educational content, structure and scientific focus were designed and directed by Santi Garcia-Vallve, with assistance from ChatGPT (GPT-6.2) in developing the materials and applications.

## Available Materials

### Infographics (15)

The infographics provide visual summaries for lectures, independent study and revision. Click a thumbnail to open the full-resolution PNG image.

| No. | Infographic | Main concepts | Preview |
|---|---|---|---|
| 01 | **Machine Learning in Drug Discovery** | How ML learns relationships between molecular structure and biological activity to prioritize compounds. | <a href="infographics/01_ml_in_drug_discovery.png"><img src="infographics/01_ml_in_drug_discovery.png" width="240" alt="Machine Learning in Drug Discovery"></a> |
| 02 | **Chemical Dataset Preparation & Curation** | From raw bioactivity records to a curated dataset ready for ML. | <a href="infographics/02_chemical_dataset_preparation.png"><img src="infographics/02_chemical_dataset_preparation.png" width="240" alt="Chemical Dataset Preparation & Curation"></a> |
| 03 | **Machine Learning Workflow: Training and Testing** | Training, cross-validation, model optimization and independent testing. | <a href="infographics/03_ml_workflow_training_testing.png"><img src="infographics/03_ml_workflow_training_testing.png" width="240" alt="Machine Learning Workflow: Training and Testing"></a> |
| 04 | **Cross-Validation: Estimating and Improving Model Performance** | How k-fold cross-validation estimates predictive performance. | <a href="infographics/04_crossvalidation.png"><img src="infographics/04_crossvalidation.png" width="240" alt="Cross-Validation: Estimating and Improving Model Performance"></a> |
| 05 | **Data Splitting Strategies in Cheminformatics** | Random, stratified, scaffold, cluster-based and temporal splits. | <a href="infographics/05_data_splitting_strategies.png"><img src="infographics/05_data_splitting_strategies.png" width="240" alt="Data Splitting Strategies in Cheminformatics"></a> |
| 06 | **Machine Learning Algorithms** | Supervised, unsupervised, semi-supervised and reinforcement learning. | <a href="infographics/06_machine_learning_algorithms.png"><img src="infographics/06_machine_learning_algorithms.png" width="240" alt="Machine Learning Algorithms"></a> |
| 07 | **Overview of Main Machine Learning Methods in Cheminformatics** | Comparison of common predictive, generative and ensemble methods. | <a href="infographics/07_overview_machine_learning_methods.png"><img src="infographics/07_overview_machine_learning_methods.png" width="240" alt="Overview of Main Machine Learning Methods in Cheminformatics"></a> |
| 07a | **The Perceptron: The Simplest Artificial Neuron** | Perceptron architecture, learning rule, logical functions (AND, OR, XOR), decision boundaries and linear separability. | <a href="infographics/07a_perceptron.png"><img src="infographics/07a_perceptron.png" width="240" alt="The Perceptron: The Simplest Artificial Neuron"></a> |
| 08 | **Model Validation: Metrics for Classification and Regression** | Confusion matrices, ROC-AUC, R² and RMSE. | <a href="infographics/08_model_validation_metrics.png"><img src="infographics/08_model_validation_metrics.png" width="240" alt="Model Validation: Metrics for Classification and Regression"></a> |
| 09 | **Performance Metrics for Binary Classification** | Visual interpretation of accuracy, precision, recall and specificity. | <a href="infographics/09_binary_classification_metrics.png"><img src="infographics/09_binary_classification_metrics.png" width="240" alt="Performance Metrics for Binary Classification"></a> |
| 10 | **Why Accuracy Can Be Misleading with Imbalanced Datasets** | An example showing why high accuracy can conceal failure to identify active compounds. | <a href="infographics/10_accuracy_imbalanced_datasets.png"><img src="infographics/10_accuracy_imbalanced_datasets.png" width="240" alt="Why Accuracy Can Be Misleading with Imbalanced Datasets"></a> |
| 11 | **ROC Curve Example: From a Ranked List to the ROC Curve** | Construction of a ROC curve from ranked compounds, with AUC and enrichment factor. | <a href="infographics/11_roc_curve_example.png"><img src="infographics/11_roc_curve_example.png" width="240" alt="ROC Curve Example: From a Ranked List to the ROC Curve"></a> |
| 12 | **Limitations of Machine Learning Models** | Data quality, dataset bias, molecular representation, generalization and interpretability. | <a href="infographics/12_machine_learning_limitations.png"><img src="infographics/12_machine_learning_limitations.png" width="240" alt="Limitations of Machine Learning Models"></a> |
| 13 | **Underfitting, Overfitting and Model Generalization** | Model complexity, training and validation errors, and strategies to improve generalization. | <a href="infographics/13_underfitting_overfitting_generalization.png"><img src="infographics/13_underfitting_overfitting_generalization.png" width="240" alt="Underfitting, Overfitting and Model Generalization"></a> |
| 14 | **Correlation Does Not Imply Causation** | Why predictive associations do not necessarily establish molecular mechanisms. | <a href="infographics/14_correlation_does_not_imply_causation.png"><img src="infographics/14_correlation_does_not_imply_causation.png" width="240" alt="Correlation Does Not Imply Causation"></a> |

### Interactive applications (4)

Explore the concepts through standalone HTML applications. Click a preview or the launch link to open an application in your browser.

| No. | Interactive application | Main concepts | Preview | Access |
|---|---|---|---|---|
| 01 | **Chemical Dataset Preparation & Curation Explorer** | Bioactivity collection, curation, molecular features and preprocessing. | <a href="https://sgvallve.github.io/ChemML-EduTools-Interactive/animations/01_chemical_dataset_preparation_explorer.html"><img src="screenshots/01_chemical_dataset_preparation_explorer.png" width="240" alt="Chemical Dataset Preparation & Curation Explorer screenshot"></a> | [Launch](https://sgvallve.github.io/ChemML-EduTools-Interactive/animations/01_chemical_dataset_preparation_explorer.html) · [HTML](animations/01_chemical_dataset_preparation_explorer.html) |
| 02 | **Cross-Validation & Model Generalization Explorer** | Cross-validation, scaffold splitting, stratification and generalization. | <a href="https://sgvallve.github.io/ChemML-EduTools-Interactive/animations/02_cross_validation_explorer.html"><img src="screenshots/02_cross_validation_explorer.png" width="240" alt="Cross-Validation & Model Generalization Explorer screenshot"></a> | [Launch](https://sgvallve.github.io/ChemML-EduTools-Interactive/animations/02_cross_validation_explorer.html) · [HTML](animations/02_cross_validation_explorer.html) |
| 03 | **Binary Classification & Performance Metrics Explorer** | Confusion matrix, accuracy, precision, recall, specificity and class imbalance. | <a href="https://sgvallve.github.io/ChemML-EduTools-Interactive/animations/03_binary_classification_explorer.html"><img src="screenshots/03_binary_classification_explorer.png" width="240" alt="Binary Classification & Performance Metrics Explorer screenshot"></a> | [Launch](https://sgvallve.github.io/ChemML-EduTools-Interactive/animations/03_binary_classification_explorer.html) · [HTML](animations/03_binary_classification_explorer.html) |
| 04 | **ROC Curve & Classifier Performance Explorer** | Decision thresholds, ROC-AUC and threshold optimization. | <a href="https://sgvallve.github.io/ChemML-EduTools-Interactive/animations/04_roc_explorer.html"><img src="screenshots/04_roc_explorer.png" width="240" alt="ROC Curve & Classifier Performance Explorer screenshot"></a> | [Launch](https://sgvallve.github.io/ChemML-EduTools-Interactive/animations/04_roc_explorer.html) · [HTML](animations/04_roc_explorer.html) |

## Interactive Application Details

### 1. Chemical Dataset Preparation & Curation Explorer

An interactive application designed to illustrate how raw chemical and bioactivity data can be collected, curated, and prepared for machine learning in drug discovery.

The application follows a simulated virtual screening campaign aimed at discovering new inhibitors of the SARS-CoV-2 main protease (Mpro). It presents a 13-stage workflow, combining illustrative Python code in a notebook-style panel with visual previews of the results and contextual educational explanations.

#### Main features

- Interactive navigation and animated progression through 13 stages, organized into four phases: data collection, data curation, feature generation and quality control, and machine learning preparation.
- Collection of bioactivity data from public databases and scientific literature, harmonization of IC50 units, and introduction to pIC50.
- Molecular structure standardization, duplicate identification using canonical SMILES or InChIKeys, aggregation of comparable activity measurements, and assignment of activity labels.
- Illustration of decoy selection as an optional strategy for expanding the negative class.
- Introduction to molecular descriptors, fingerprints, and combined molecular representations, with an example based on RDKit descriptors.
- Visual exploration of outliers, missing values, constant and low-variance features, and correlations between descriptors.
- Preparation of a curated dataset, separation of molecular features and activity labels, and introduction to data splitting, imputation, and feature scaling.
- Dynamic dataset counters, simulated DataFrame previews, and before-and-after scaling examples.
- Detailed educational explanations and Learn more sections with Python methods and links to relevant databases, software, and documentation.

#### Learning objectives

- Understand the main steps involved in preparing chemical datasets for machine learning.
- Recognize the importance of data provenance, consistent bioactivity measurements, molecular standardization, and duplicate handling.
- Distinguish experimentally confirmed inactive compounds from decoys and understand the potential biases introduced by decoy selection.
- Understand the differences between molecular descriptors and fingerprints.
- Recognize common data quality problems and explore appropriate strategies for handling outliers, missing values, and uninformative or redundant features.
- Distinguish molecular input features from target variables and recognize potential sources of data leakage.
- Understand why imputation and scaling parameters should be estimated from training data and consistently applied to validation and test data.

The dataset and results are simulated for educational purposes. Python code is illustrative; the application does not execute Python, query bioactivity databases, or calculate molecular descriptors or decoys using external software.

### 2. Cross-Validation & Model Generalization Explorer

An interactive application designed to illustrate how cross-validation is used to evaluate predictive models and how different data splitting strategies affect the estimation of model performance and generalization.

The application uses a dataset of 100 compounds and simulated prediction outcomes to demonstrate the training and validation process across folds. It also compares splitting strategies using the same compounds within each pair of scenarios.

#### Main features

- Interactive visualization of k-fold cross-validation with k = 2, 3, 4, 5, 10, or 100 (leave-one-out cross-validation).
- Animated, step-by-step visualization of training and validation folds.
- Selection of performance metrics: accuracy, precision, recall (sensitivity), specificity, and F1-score (accuracy only in leave-one-out mode).
- Fold-specific confusion matrix counts and performance scores.
- Progressive calculation of the mean and standard deviation of the selected metric across folds.
- Comparison of random and scaffold-based splitting for datasets containing chemical series.
- Comparison of random and stratified splitting for imbalanced datasets.
- Contextual help and scenario-specific educational explanations, including the combination of scaffold grouping and class stratification.

#### Learning objectives

- Understand how k-fold and leave-one-out cross-validation work.
- Distinguish between training, validation, and independent test sets.
- Understand how fold-specific performance scores are summarized using the mean and standard deviation.
- Recognize how structural similarity between training and validation compounds can lead to overly optimistic performance estimates.
- Understand how scaffold-based splitting can assess generalization to unfamiliar chemical series.
- Explore the role of stratification in preserving class proportions across folds.
- Recognize that the choice of splitting strategy and evaluation metric should reflect the intended application of the predictive model.

Performance scores are simulated for educational purposes and do not represent results from actual model training. Differences between scenarios illustrate possible outcomes rather than universal effects of a splitting strategy.

### 3. Binary Classification & Performance Metrics Explorer

An interactive application designed to help users understand how binary classification models are evaluated.

Compounds are represented visually according to their experimental activity and predicted classification, allowing users to explore the relationship between the confusion matrix and different classification performance metrics.

#### Main features

- Visual representation of experimentally active and inactive compounds.
- Identification of true positives (TP), true negatives (TN), false positives (FP), and false negatives (FN).
- Dynamic confusion matrix.
- Interactive calculation and visual interpretation of accuracy, precision, recall (sensitivity), and specificity.
- Nine predefined classifier scenarios, including balanced and imbalanced datasets.
- Custom classifier with user-defined TP, TN, FP, and FN values (up to 40 compounds in total).
- Interactive highlighting of the regions involved in each metric.
- Contextual help and scenario-specific educational explanations.

#### Learning objectives

- Understand the relationship between experimental and predicted classifications.
- Understand how classification performance metrics are calculated.
- Explore the differences between high-precision and high-recall classifiers.
- Understand the impact of class imbalance on classification performance.
- Recognize why high accuracy does not necessarily indicate a good predictive model.

### 4. ROC Curve & Classifier Performance Explorer

An interactive application designed to illustrate how decision thresholds affect binary classification performance and how Receiver Operating Characteristic (ROC) curves are constructed and interpreted.

The application uses a ranked dataset of compounds with known experimental activity and predicted scores to demonstrate the relationship between decision thresholds, classification outcomes, and ROC curves.

#### Main features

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

#### Learning objectives

- Understand how decision thresholds affect classification outcomes.
- Understand the relationship between sensitivity and specificity.
- Learn how ROC curves are constructed.
- Interpret ROC-AUC values.
- Compare classifiers with different predictive performances.
- Understand how different optimization criteria can lead to different optimal decision thresholds.

## How to Use

Infographics are available as PNG files in the `infographics/` directory and can be viewed or reused in teaching materials under the license below.

The interactive applications are available through GitHub Pages or as standalone HTML files in the `animations/` directory. Download an HTML file and open it in a modern web browser. No installation, programming knowledge, or additional dependencies are required. All calculations run locally in the browser, without server-side processing.

## Educational Approach and Adaptation

The materials are designed to promote visual understanding, active learning, experimentation and critical interpretation of model predictions. The infographics and applications share a consistent visual style and complementary educational objectives.

The applications use HTML, CSS and JavaScript with readable, structured source code intended to facilitate adaptation. Educational text can be edited without changing the underlying functionality, provided that the computational logic and required interface identifiers are preserved.

The collection may be progressively expanded with additional educational materials on cheminformatics, machine learning and computer-aided drug design.

## Author

**Santi Garcia-Vallve**  
Department of Biochemistry and Biotechnology  
Universitat Rovira i Virgili (URV)  
Tarragona, Spain

The educational content and scientific direction are the work of Santi Garcia-Vallve. ChatGPT (GPT-6.2) assisted in drafting, visual design and implementation.

## Acknowledgments

The ROC Curve & Classifier Performance Explorer was inspired by the [AI4Chemical Sciences Bootcamp ROC-AUC interactive figure](https://julschleinitz.github.io/ai4chemistry-bootcamp/lectures/roc-auc.html).

## License

Copyright © 2026 Santi Garcia-Vallve.

Except where otherwise noted, the original infographics, interactive applications and accompanying materials in this repository are licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/).

You may share and adapt the licensed materials for non-commercial purposes, provided that you give appropriate credit, provide a link to the license, indicate whether changes were made, and distribute adaptations under the same license (or a compatible license permitted by its terms).

Commercial use is not permitted under this license. Separate permission from the relevant rights holder is required for commercial use not otherwise permitted by law.

Third-party materials remain subject to their respective licenses.

See the [full license text](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.en) for the applicable terms.
