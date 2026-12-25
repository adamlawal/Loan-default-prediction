# Loan default prediction

Predicts whether a borrower will default, using a credit risk dataset of borrower and loan details.

`Modelling.ipynb` removes duplicates, fills missing values with medians, scales and encodes the features, then compares two models on 6,484 held-out loans:

| Model | Accuracy | Precision (default) | Recall (default) | F1 (default) |
| --- | --- | --- | --- | --- |
| Logistic regression | 0.87 | 0.77 | 0.57 | 0.66 |
| Random forest | 0.93 | 0.97 | 0.72 | 0.83 |

The random forest is stronger, but it still misses 28% of defaults.

## Run it

```sh
pip install jupyter pandas numpy matplotlib scikit-learn
jupyter notebook Modelling.ipynb
```
