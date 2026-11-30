**Calibration of the tuned XGBoost**, full population, FARS 2018, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0013 (different platform or library build; see refit_check).

**Holdout:** 14,077 occupants, observed fatal share 0.402; no-skill Brier 0.2404.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1544 | 0.1536 | 0.4711 | 0.0051 | 0.008 | 0.989 | 0.400 | 0.8472 | 0.7958 | 0.7620 |
| sigmoid | 0.1544 | 0.1536 | 0.4712 | 0.0079 | 0.038 | 1.014 | 0.397 | 0.8472 | 0.7958 | 0.7613 |
| isotonic | 0.1545 | 0.1538 | 0.4722 | 0.0067 | 0.034 | 1.004 | 0.397 | 0.8470 | 0.7914 | 0.7630 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
