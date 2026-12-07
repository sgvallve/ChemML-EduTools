# Chemical Dataset Preparation & Curation Explorer

[![Chemical Dataset Preparation & Curation Explorer screenshot](../screenshots/01_chemical_dataset_preparation_explorer.png)](https://sgvallve.github.io/ChemML-EduTools/animations/01_chemical_dataset_preparation_explorer.html)

**[Launch interactive application](https://sgvallve.github.io/ChemML-EduTools/animations/01_chemical_dataset_preparation_explorer.html)** · [Source code](https://github.com/sgvallve/ChemML-EduTools/blob/main/animations/01_chemical_dataset_preparation_explorer.html) · [Back to main README](https://github.com/sgvallve/ChemML-EduTools/blob/main/README.md)

An interactive application designed to illustrate how raw chemical and bioactivity data can be collected, curated, and prepared for machine learning in drug discovery.

The application follows a simulated virtual screening campaign aimed at discovering new inhibitors of the SARS-CoV-2 main protease (Mpro). It presents a 13-stage workflow, combining illustrative Python code in a notebook-style panel with visual previews of the results and contextual educational explanations.

## Main features

- Interactive navigation and animated progression through 13 stages, organized into four phases: data collection, data curation, feature generation and quality control, and machine learning preparation.
- Collection of bioactivity data from public databases and scientific literature, harmonization of IC50 units, and introduction to pIC50.
- Molecular structure standardization, duplicate identification using canonical SMILES or InChIKeys, aggregation of comparable activity measurements, and assignment of activity labels.
- Illustration of decoy selection as an optional strategy for expanding the negative class.
- Introduction to molecular descriptors, fingerprints, and combined molecular representations, with an example based on RDKit descriptors.
- Visual exploration of outliers, missing values, constant and low-variance features, and correlations between descriptors.
- Preparation of a curated dataset, separation of molecular features and activity labels, and introduction to data splitting, imputation, and feature scaling.
- Dynamic dataset counters, simulated DataFrame previews, and before-and-after scaling examples.
- Detailed educational explanations and Learn more sections with Python methods and links to relevant databases, software, and documentation.

## Learning objectives

- Understand the main steps involved in preparing chemical datasets for machine learning.
- Recognize the importance of data provenance, consistent bioactivity measurements, molecular standardization, and duplicate handling.
- Distinguish experimentally confirmed inactive compounds from decoys and understand the potential biases introduced by decoy selection.
- Understand the differences between molecular descriptors and fingerprints.
- Recognize common data quality problems and explore appropriate strategies for handling outliers, missing values, and uninformative or redundant features.
- Distinguish molecular input features from target variables and recognize potential sources of data leakage.
- Understand why imputation and scaling parameters should be estimated from training data and consistently applied to validation and test data.

The dataset and results are simulated for educational purposes. Python code is illustrative; the application does not execute Python, query bioactivity databases, or calculate molecular descriptors or decoys using external software.
