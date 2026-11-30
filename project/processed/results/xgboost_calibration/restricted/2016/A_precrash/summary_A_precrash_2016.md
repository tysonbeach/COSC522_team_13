**Calibration of the tuned XGBoost**, restricted population, FARS 2016, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 200, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0023 (different platform or library build; see refit_check).

**Holdout:** 10,522 occupants, observed fatal share 0.314; no-skill Brier 0.2153.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1638 | 0.1629 | 0.4935 | 0.0166 | 0.078 | 1.077 | 0.309 | 0.8005 | 0.6397 | 0.6876 |
| sigmoid | 0.1638 | 0.1628 | 0.4930 | 0.0133 | 0.046 | 1.012 | 0.308 | 0.8005 | 0.6397 | 0.6894 |
| isotonic | 0.1640 | 0.1629 | 0.4947 | 0.0106 | 0.031 | 0.989 | 0.308 | 0.8001 | 0.6334 | 0.6904 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
