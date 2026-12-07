# Cross-Validation & Model Generalization Explorer

[![Cross-Validation & Model Generalization Explorer screenshot](../screenshots/02_cross_validation_explorer.png)](https://sgvallve.github.io/ChemML-EduTools-Interactive/animations/02_cross_validation_explorer.html)

**[Launch interactive application](https://sgvallve.github.io/ChemML-EduTools-Interactive/animations/02_cross_validation_explorer.html)** · [HTML source](02_cross_validation_explorer.html) · [Back to main README](../README.md)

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

## Learning objectives

- Understand how k-fold and leave-one-out cross-validation work.
- Distinguish between training, validation, and independent test sets.
- Understand how fold-specific performance scores are summarized using the mean and standard deviation.
- Recognize how structural similarity between training and validation compounds can lead to overly optimistic performance estimates.
- Understand how scaffold-based splitting can assess generalization to unfamiliar chemical series.
- Explore the role of stratification in preserving class proportions across folds.
- Recognize that the choice of splitting strategy and evaluation metric should reflect the intended application of the predictive model.

Performance scores are simulated for educational purposes and do not represent results from actual model training. Differences between scenarios illustrate possible outcomes rather than universal effects of a splitting strategy.
