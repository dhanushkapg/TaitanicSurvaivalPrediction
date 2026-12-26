# Titanic-Style Survival Prediction

A practice script that predicts survival from passenger class, sex, age and fare, using Gaussian Naive Bayes tuned with grid search and 10-fold cross-validation.

`MOCK_DATA.csv` holds 1,000 rows of made-up data, not the real Titanic passenger list, so the predictions mean nothing historically. The aim was to practise the workflow.

## Running it

Run `data6.py` in Google Colab and upload the CSV when asked. Two things to fix first:

- The script reads `MOCK_DATA (2).csv`, so change that to `MOCK_DATA.csv`.
- The manual prediction step calls `model`, which is commented out. Use `nbModel_grid` instead.
