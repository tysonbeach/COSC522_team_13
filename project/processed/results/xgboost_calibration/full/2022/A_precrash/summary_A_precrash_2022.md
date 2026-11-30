**Calibration of the tuned XGBoost**, full population, FARS 2022, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0007 (different platform or library build; see refit_check).

**Holdout:** 15,933 occupants, observed fatal share 0.399; no-skill Brier 0.2398.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1499 | 0.1490 | 0.4597 | 0.0057 | -0.030 | 0.996 | 0.403 | 0.8544 | 0.8063 | 0.7713 |
| sigmoid | 0.1499 | 0.1490 | 0.4596 | 0.0050 | -0.010 | 1.000 | 0.400 | 0.8544 | 0.8063 | 0.7707 |
| isotonic | 0.1499 | 0.1491 | 0.4604 | 0.0086 | -0.013 | 0.990 | 0.400 | 0.8543 | 0.8024 | 0.7704 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
