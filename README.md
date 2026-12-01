# SME Loan Default Prediction — Capital Youth Expo 2026 AI Challenge

Team **Artificial Minds** · Applied AI/ML Challenge (Competition 06)

Binary classification of working-capital loan default for 8,000 SME applications
(FinVantage fintech scenario). Metric: Macro F1.

## Results
| Model | Accuracy | Macro F1 |
|---|---|---|
| Logistic Regression | 0.87 | 0.70 |
| Decision Tree | 0.84 | 0.68 |
| SVM (RBF) | 0.87 | 0.67 |
| Gradient Boosting | 0.89 | 0.76 |
| LightGBM | 0.89 | 0.77 |
| **XGBoost (final)** | **0.89** | **0.77** |

Scores are on a 20% hold-out split (random_state=42).

## Approach
- Median imputation, one-hot and ordinal encoding, standard scaling
- Six models compared; XGBoost chosen as final and refit on all training data
- See the technical report for details, limitations and next steps

## Files
- `solution.ipynb` – full pipeline from raw data to predictions
- `submission.csv` – predictions for the 2,000 test applicants
- `Technical_Report.docx` – methodology and results
- `problem_statement.pdf` – official brief
- `train - train.csv` – training data
- `test - test.csv` – testing data

## Run it
1. Get `train - train.csv` and `test - test.csv`.
2. `pip install pandas numpy scikit-learn xgboost lightgbm seaborn matplotlib`
3. Run `solution.ipynb` top to bottom.

## AI tool disclosure
ChatGPT and Claude (web interfaces) were used for coding help and report
formatting. No LLM APIs were used.

## Team
Muhammad Zayaam Imran