# Heart Disease Classification

A comparative study of binary-classification methods applied to the **heart-disease**
dataset — predicting the presence of heart disease from clinical measurements. The project
builds up several classifiers, compares them under consistent preprocessing, and selects a
final model with cross-validation.

## Methods

- **Data analysis** — target encoding, histograms, class-balance and correlation checks.
- **K-Nearest Neighbors** — on raw vs. preprocessed data, with tuning of `n_neighbors`.
- **Logistic Regression** — default model, regularization strength, and different penalties,
  compared against KNN.
- **Support Vector Machines** — linear vs. Gaussian (RBF) kernels, compared against logistic regression.
- **Model selection** — cross-validation to choose the best-performing model.

## Files

- `Project2.ipynb` — the main comparative-classification analysis (heart-disease dataset).
- `Project2-Example.ipynb` — a worked reference example of the same methods on the
  Wisconsin breast-cancer dataset.
- `helper.py` — plotting and confusion-matrix utilities.
- `datasets/` — folder for the datasets (not tracked; see below).

## Datasets

The datasets are **not included** in this repository. To run the notebooks, download them
and place them under `datasets/`:

- `datasets/heartdisease.csv` — [Heart Disease (UCI Machine Learning Repository)](https://archive.ics.uci.edu/dataset/45/heart+disease)
  ([Kaggle mirror](https://www.kaggle.com/datasets/redwankarimsony/heart-disease-data)).
- `datasets/breast_cancer_data.csv` — [Breast Cancer Wisconsin (Diagnostic) (Kaggle)](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data).

## Tech stack

Python · scikit-learn · pandas · NumPy · matplotlib

## Getting started

```bash
pip install -r requirements.txt
jupyter notebook Project2.ipynb
```
