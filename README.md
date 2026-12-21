# Diabetes Risk Prediction Using K-Nearest Neighbors (KNN)

#### Overview

This project uses machine learning to predict diabetes status based on demographic, lifestyle, and health-related characteristics from the 2015 Behavioral Risk Factor Surveillance System (BRFSS) dataset.

The objective is to develop and evaluate a K-Nearest Neighbors (KNN) classification model and investigate the effectiveness of predictive modelling in healthcare analytics.

#### Dataset

Source: CDC – BRFSS 2015

Type: Health-related survey data

Focus: Diabetes status, demographic characteristics, lifestyle factors, and health indicators.

Target variable: Diabetes status.

#### Technologies

-  R

- Jupyter Notebook (IRkernel)

- tidyverse

- tidymodels

- ggplot2

- kknn

- Git and GitHub

#### Project Structure

```text
diabetes-risk-prediction/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_initial_data_exploration.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_exploratory_data_analysis.ipynb
│   └── 04_model_development_evaluation.ipynb
│
├── reports/
│   ├── figures/
│   └── model_metrics/
│
├── .gitignore
└── README.md
```

#### Methodology

Data Exploration: Examine dataset structure, variables, and data quality.

Data Cleaning: Handle missing values, invalid observations, and duplicates.

Exploratory Data Analysis: Investigate distributions, patterns, and relationships.

Feature Engineering: Recode variables, select predictors, and prepare features.

Model Development: Train a KNN classifier and optimize the number of neighbours.

Model Evaluation: Assess performance using accuracy, precision, recall, specificity, F1-score, and ROC-AUC.

#### Results

Visualizations and model evaluation outputs are stored in the reports/ directory.

Final model performance and key findings will be added following model evaluation.

#### Limitations

BRFSS data relies on self-reported health information.

Class imbalance may affect diabetes classification performance.

Predictions are for research and educational purposes and are not clinical diagnoses.
