# Heart Disease Classification

Predicting whether a patient has heart disease from 13 clinical measurements (UCI Heart Disease data), comparing several classifiers under the same preprocessing.

*UCLA course projects.*

## Results

| Model | Test accuracy |
|---|---|
| KNN, raw features | 0.66 |
| KNN, scaled + one-hot encoded | 0.75 |
| Logistic regression (L2) | 0.82 |
| Logistic regression (L1) | 0.83 |
| SVM, linear kernel | 0.84 |
| **Best model from 3-fold CV: linear SVM (C=0.1)** | **0.81** (CV accuracy 0.86) |
| Decision tree (default) | 0.71 |
| MLP (50, 50) | 0.82 |

- **Scaling** improved KNN by about 10 points, because KNN relies on distances between features.
- **Simple models won:** linear models (logistic regression and linear SVM) beat KNN and the decision tree, and matched the MLP on this small dataset (303 patients).
- **PCA** to 10 components helped the decision tree (0.71 → 0.78) but hurt the MLP (0.82 → 0.78).

## Notebooks

| Notebook | Contents |
|---|---|
| [`01_classifier_comparison.ipynb`](01_classifier_comparison.ipynb) | EDA, KNN (raw vs. preprocessed, tuning k), logistic regression (L1/L2, regularization strength), SVM (linear vs. RBF), and model selection with GridSearchCV |
| [`02_trees_mlp_pca_kmeans.ipynb`](02_trees_mlp_pca_kmeans.ipynb) | Decision tree (visualization, feature importance, tuning), MLP, speed comparison, PCA, and k-means with the elbow method |

## Run it

Download `heartdisease.csv` ([UCI](https://archive.ics.uci.edu/dataset/45/heart+disease)) into `datasets/`, then:

```bash
pip install -r requirements.txt
jupyter notebook
```

Python · pandas · scikit-learn · matplotlib
