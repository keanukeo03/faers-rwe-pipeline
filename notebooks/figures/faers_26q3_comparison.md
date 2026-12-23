## FAERS 26Q3 MLflow Comparison

| run_name         | model_family        | add_missing_ind | roc_auc | pr_auc | brier_score |
| ---------------- | ------------------- | --------------- | ------- | ------ | ----------- |
| xgboost_d4_ind_1 | xgboost             | True            | 0.7736  | 0.5558 | 0.1562      |
| logreg_l2_ind_1  | logistic_regression | True            | 0.7593  | 0.5281 | 0.1606      |
| logreg_l2_ind_0  | logistic_regression | False           | 0.7545  | 0.5225 | 0.1617      |
