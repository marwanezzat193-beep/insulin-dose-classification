# Insulin Dose Classification

Classifies the recorded bolus dose logged with carbohydrates as Low, Medium or High,
for participants the model did not see during training.

## Data
AZT1D (279,550 rows, 23 people, one reading every 5 minutes).
The dataset is not stored in this repository. Study: https://arxiv.org/abs/2506.14789

## How to run
1. Put `AZT1D.zip` next to `Project.ipynb` (or `AZT1D.csv` inside a `data` folder).
2. `pip install pandas numpy matplotlib scikit-learn joblib notebook`
3. Run all cells in order. Plots, scores and the model are saved in `results/`.

## Method
- 8 features; class limits are the training-set tertiles.
- Split by participant: 15 train, 4 validation, 4 test.
- 12 models tuned with GridSearchCV and GroupKFold, compared by validation Macro F1.

## Results (Logistic Regression)
| Set | Accuracy | Precision | Recall | Macro F1 | ROC-AUC |
|---|---|---|---|---|---|
| Validation | 0.877 | 0.806 | 0.832 | 0.814 | 0.960 |
| Test | 0.761 | 0.770 | 0.726 | 0.717 | 0.912 |

The classes are statistical. This project must not be used to decide treatment.
 Team project by 7 members.
