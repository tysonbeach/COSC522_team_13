**Calibration of the tuned XGBoost**, full population, FARS 2020, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0002 (different platform or library build; see refit_check).

**Holdout:** 14,172 occupants, observed fatal share 0.413; no-skill Brier 0.2424.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1547 | 0.1529 | 0.4697 | 0.0054 | 0.001 | 1.006 | 0.413 | 0.8498 | 0.8084 | 0.7670 |
| sigmoid | 0.1546 | 0.1529 | 0.4698 | 0.0059 | 0.022 | 1.023 | 0.411 | 0.8498 | 0.8084 | 0.7657 |
| isotonic | 0.1547 | 0.1531 | 0.4710 | 0.0086 | 0.017 | 1.012 | 0.411 | 0.8496 | 0.8042 | 0.7668 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
