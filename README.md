# Heart Disease Prediction

Predict heart disease from patient data with a decision tree and a random forest. The random forest reaches 86.4% test accuracy and 81.5% mean 5-fold cross-validation accuracy.

<p align="center">
  <img src="images/feature-importance.png" alt="Top 10 feature importances of the random forest" width="600">
</p>
## Overview

The goal is to predict whether a patient has heart disease. The data is the UCI Heart Disease dataset with 920 patients and 16 columns, collected in Cleveland, Hungary, Switzerland and VA Long Beach. The target `num` (0 to 4) is converted to a binary label: 0 means no disease, 1 to 4 means disease (509 disease, 411 no disease). The project compares a single decision tree with a random forest, checks overfitting with different tree depths, and uses cross-validation.

## Results

Test set: 184 patients (20% stratified split, `random_state=42`).

| Model | Test accuracy | 5-fold CV accuracy (mean ± std) |
|---|---|---|
| Decision tree (no depth limit) | 0.761 | not measured |
| Decision tree (max depth 3) | 0.804 | 0.776 ± 0.015 |
| Random forest (200 trees) | 0.864 | 0.815 ± 0.029 |

Effect of tree depth on the decision tree:

| Max depth | Train accuracy | Test accuracy |
|---|---|---|
| 3 | 0.781 | 0.804 |
| 5 | 0.832 | 0.772 |
| 7 | 0.901 | 0.799 |
| 10 | 0.954 | 0.761 |
| None | 1.000 | 0.761 |

A deep tree fits the training data perfectly but does worse on the test set, which shows overfitting. A depth of 3 gives the best test accuracy for a single tree. The random forest is the strongest model. Cholesterol, age, maximum heart rate (`thalch`), ST depression (`oldpeak`) and asymptomatic chest pain are the most important features.

Limitation: 172 patients (from Switzerland and VA Long Beach) have a cholesterol value of 0, which means the value was not recorded. The models treat 0 as a real value, so part of the cholesterol importance comes from this data issue. The columns `ca`, `thal` and `slope` also have many missing values that are filled with the median or the most frequent value.

## Approach

- Drop the `id` and `dataset` columns and create a binary target from `num`.
- Fill missing numerical values with the median and missing categorical values with the most frequent value.
- One-hot encode categorical features with a scikit-learn `ColumnTransformer` inside a `Pipeline`.
- Train a decision tree, compare depths 3, 5, 7, 10 and no limit, and plot the depth 3 tree.
- Train a random forest with 200 trees and compare it with the depth 3 tree.
- Evaluate with accuracy, a classification report, a confusion matrix, feature importance and stratified 5-fold cross-validation.

<p align="center">
  <img src="images/decision-tree.png" alt="Decision tree with max depth 3" width="600">
</p>
## Project structure

```
.
├── data/
│   └── heart-disease-uci.csv
├── images/
│   ├── confusion-matrix.png
│   ├── decision-tree.png
│   └── feature-importance.png
├── notebooks/
│   └── heart-disease-prediction.ipynb
├── LICENSE
├── README.md
└── requirements.txt
```

## Run locally

```bash
git clone https://github.com/anuragduttaind/heart-disease.git
cd heart-disease
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/heart-disease-prediction.ipynb
```

## Tech stack

Python, pandas, NumPy, scikit-learn, Matplotlib, Jupyter
