# Explainable-ML-for-PCOS-Prediction
An Explainable Machine Learning Framework for Reliable PCOS Prediction, including research paper, source code, dataset, model results, and SHAP-based explainability.
# Explainable ML for PCOS Prediction

## Project Overview

This project presents an **Explainable Machine Learning Framework for Reliable PCOS Prediction**. It aims to support PCOS prediction using machine learning techniques while improving model reliability and interpretability.

The project combines predictive modeling with explainable AI techniques to make model decisions easier to understand.

## Research Objectives

- Develop a machine learning framework for PCOS prediction.
- Build a reliable and leakage-aware evaluation pipeline.
- Prioritize clinical recall during model evaluation.
- Apply SHAP for model explainability.
- Evaluate model performance using multiple evaluation metrics.

## Dataset

The project uses the PCOS dataset provided in `PCOS_data.xlsx`.

**Target Variable:** `PCOS (Y/N)`

## Methodology

The project follows these main steps:

1. Data loading and preprocessing.
2. Data cleaning and feature preparation.
3. Patient-wise data splitting.
4. Handling class imbalance using SMOTE on training data.
5. Training machine learning models.
6. Combining models using a Soft Voting approach.
7. Evaluating model performance.
8. Explaining model predictions using SHAP.

## Model Used

**Soft Voting Ensemble**

- Extra Trees Classifier
- XGBoost Classifier

## Model Performance

The following results were obtained on the test set using a classification threshold of 0.65:

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 93.90% |
| Precision | 88.89% |
| Recall | 84.21% |
| F1-Score | 86.49% |
| ROC-AUC | 96.57% |
| Brier Score | 0.0575 |

## Explainability

SHAP (SHapley Additive exPlanations) is used to understand feature contributions and explain the model's predictions.

## Repository Contents

| File | Description |
|---|---|
| `PCOS (Research Paper).docx` | Research paper |
| `PCOS_Research_Code_.ipynb` | Machine learning implementation |
| `PCOS_data.xlsx` | Dataset |
| `README.md` | Project documentation |

## How to Run

1. Open the Jupyter Notebook or Google Colab.
2. Upload `PCOS_Research_Code_.ipynb`.
3. Provide the dataset file `PCOS_data.xlsx` in the notebook environment.
4. Run the notebook cells in order.

## Tools and Technologies

- Python
- Machine Learning
- XGBoost
- Extra Trees
- SMOTE
- SHAP
- Jupyter Notebook / Google Colab

## Disclaimer

This project is an academic research project. Its predictions are not a substitute for professional medical diagnosis.


