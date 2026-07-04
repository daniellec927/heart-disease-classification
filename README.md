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
- `datasets/` — `heartdisease.csv` (UCI) and `breast_cancer_data.csv` (Wisconsin).

## Tech stack

Python · scikit-learn · pandas · NumPy · matplotlib

## Getting started

```bash
pip install -r requirements.txt
jupyter notebook Project2.ipynb
```
