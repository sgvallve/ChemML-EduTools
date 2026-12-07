# Cross-Validation & Model Generalization Explorer

[![Cross-Validation & Model Generalization Explorer screenshot](../screenshots/02_cross_validation_explorer.png)](https://sgvallve.github.io/ChemML-EduTools/animations/02_cross_validation_explorer.html)

**[Launch interactive application](https://sgvallve.github.io/ChemML-EduTools/animations/02_cross_validation_explorer.html)** · [Source code](https://github.com/sgvallve/ChemML-EduTools/blob/main/animations/02_cross_validation_explorer.html) · [Back to main README](https://github.com/sgvallve/ChemML-EduTools/blob/main/README.md)

An interactive application designed to illustrate how cross-validation is used to evaluate predictive models and how different data splitting strategies affect the estimation of model performance and generalization.

The application uses a dataset of 100 compounds and simulated prediction outcomes to demonstrate the training and validation process across folds. It also compares splitting strategies using the same compounds within each pair of scenarios.

## Main features

- Interactive visualization of k-fold cross-validation with k = 2, 3, 4, 5, 10, or 100 (leave-one-out cross-validation).
- Animated, step-by-step visualization of training and validation folds.
- Selection of performance metrics: accuracy, precision, recall (sensitivity), specificity, and F1-score (accuracy only in leave-one-out mode).
- Fold-specific confusion matrix counts and performance scores.
- Progressive calculation of the mean and standard deviation of the selected metric across folds.
- Comparison of random and scaffold-based splitting for datasets containing chemical series.
- Comparison of random and stratified splitting for imbalanced datasets.
- Contextual help and scenario-specific educational explanations, including the combination of scaffold grouping and class stratification.

## Exploration modes and scenarios

The application offers two exploration modes:

- **Explore K-fold Cross-Validation:** explore a simulated development set of 100 compounds with k = 2, 3, 4, 5, 10 or 100 (leave-one-out). Follow each training and validation iteration and examine the individual scores, mean and standard deviation.
- **Explore Cross-Validation Strategies:** compare four predefined scenarios using 5-fold cross-validation (80 training and 20 validation compounds per iteration).

| Scenario | Dataset and fold composition | Educational purpose |
|---|---|---|
| Chemical series — random split | 10 scaffolds, 10 compounds per scaffold; each validation fold contains two compounds from each scaffold. | Illustrates how close analogues in training and validation sets may lead to optimistic estimates of performance. |
| Chemical series — scaffold split | Same 100 compounds; each validation fold holds out two complete scaffolds. | Illustrates evaluation of generalization to unfamiliar chemical series. |
| Imbalanced classes — random split | 10 active and 90 inactive compounds; validation folds contain 0, 1, 2, 2 and 5 active compounds, respectively. | Demonstrates uneven class representation and potentially undefined metrics when a fold contains no active compounds. |
| Imbalanced classes — stratified split | Same 100 compounds; each validation fold contains 2 active and 18 inactive compounds. | Demonstrates how stratification preserves class proportions across folds. |

All scenarios use simulated compounds and classification outcomes for educational purposes. No machine learning model is actually trained, and no experimental bioactivity data are used. The confusion matrices, performance metrics, means and standard deviations are calculated locally in the browser from the simulated outcomes. Differences between paired scenarios illustrate possible effects of splitting strategies, not universal performance differences.

The contextual help also introduces stratified group cross-validation (StratifiedGroupKFold), which aims to preserve class proportions while keeping chemical groups together. It is discussed conceptually rather than offered as a separate interactive scenario.

## Learning objectives

- Understand how k-fold and leave-one-out cross-validation work.
- Distinguish between training, validation, and independent test sets.
- Understand how fold-specific performance scores are summarized using the mean and standard deviation.
- Recognize how structural similarity between training and validation compounds can lead to overly optimistic performance estimates.
- Understand how scaffold-based splitting can assess generalization to unfamiliar chemical series.
- Explore the role of stratification in preserving class proportions across folds.
- Recognize that the choice of splitting strategy and evaluation metric should reflect the intended application of the predictive model.

Performance scores are simulated for educational purposes and do not represent results from actual model training. Differences between scenarios illustrate possible outcomes rather than universal effects of a splitting strategy.
