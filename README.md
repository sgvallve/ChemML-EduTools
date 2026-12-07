# ChemML-EduTools

### Educational Infographics and Interactive Learning Tools for Cheminformatics and Machine Learning

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

## Overview

ChemML-EduTools is a collection of educational infographics and interactive web applications introducing machine learning (ML) in computer-aided drug design, with an emphasis on bioactivity prediction and virtual screening.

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
| 07a | **The Perceptron** | Basic structure of an artificial neuron, including inputs, weights, bias, weighted sum and activation function. | <a href="infographics/07a_perceptron.png"><img src="infographics/07a_perceptron.png" width="240" alt="The Perceptron"></a> |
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
| 01 | **Chemical Dataset Preparation & Curation Explorer** | Bioactivity collection, curation, molecular features and preprocessing. | <a href="https://sgvallve.github.io/ChemML-EduTools/animations/01_chemical_dataset_preparation_explorer.html"><img src="screenshots/01_chemical_dataset_preparation_explorer.png" width="240" alt="Chemical Dataset Preparation & Curation Explorer screenshot"></a> | [Launch](https://sgvallve.github.io/ChemML-EduTools/animations/01_chemical_dataset_preparation_explorer.html) · [Source code](https://github.com/sgvallve/ChemML-EduTools/blob/main/animations/01_chemical_dataset_preparation_explorer.html) · [Details](https://github.com/sgvallve/ChemML-EduTools/blob/main/animations/01_chemical_dataset_preparation_explorer_details.md) |
| 02 | **Cross-Validation & Model Generalization Explorer** | Cross-validation, scaffold splitting, stratification and generalization. | <a href="https://sgvallve.github.io/ChemML-EduTools/animations/02_cross_validation_explorer.html"><img src="screenshots/02_cross_validation_explorer.png" width="240" alt="Cross-Validation & Model Generalization Explorer screenshot"></a> | [Launch](https://sgvallve.github.io/ChemML-EduTools/animations/02_cross_validation_explorer.html) · [Source code](https://github.com/sgvallve/ChemML-EduTools/blob/main/animations/02_cross_validation_explorer.html) · [Details](https://github.com/sgvallve/ChemML-EduTools/blob/main/animations/02_cross_validation_explorer_details.md) |
| 03 | **Binary Classification & Performance Metrics Explorer** | Confusion matrix, accuracy, precision, recall, specificity and class imbalance. | <a href="https://sgvallve.github.io/ChemML-EduTools/animations/03_binary_classification_explorer.html"><img src="screenshots/03_binary_classification_explorer.png" width="240" alt="Binary Classification & Performance Metrics Explorer screenshot"></a> | [Launch](https://sgvallve.github.io/ChemML-EduTools/animations/03_binary_classification_explorer.html) · [Source code](https://github.com/sgvallve/ChemML-EduTools/blob/main/animations/03_binary_classification_explorer.html) · [Details](https://github.com/sgvallve/ChemML-EduTools/blob/main/animations/03_binary_classification_explorer_details.md) |
| 04 | **ROC Curve & Classifier Performance Explorer** | Decision thresholds, ROC-AUC and threshold optimization. | <a href="https://sgvallve.github.io/ChemML-EduTools/animations/04_roc_explorer.html"><img src="screenshots/04_roc_explorer.png" width="240" alt="ROC Curve & Classifier Performance Explorer screenshot"></a> | [Launch](https://sgvallve.github.io/ChemML-EduTools/animations/04_roc_explorer.html) · [Source code](https://github.com/sgvallve/ChemML-EduTools/blob/main/animations/04_roc_explorer.html) · [Details](https://github.com/sgvallve/ChemML-EduTools/blob/main/animations/04_roc_explorer_details.md) |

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
