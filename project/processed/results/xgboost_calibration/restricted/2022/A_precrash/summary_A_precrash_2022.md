**Calibration of the tuned XGBoost**, restricted population, FARS 2022, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 200, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0005 (different platform or library build; see refit_check).

**Holdout:** 11,299 occupants, observed fatal share 0.312; no-skill Brier 0.2147.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1633 | 0.1625 | 0.4932 | 0.0102 | 0.014 | 1.062 | 0.316 | 0.7977 | 0.6459 | 0.6940 |
| sigmoid | 0.1633 | 0.1625 | 0.4929 | 0.0074 | -0.008 | 1.011 | 0.315 | 0.7977 | 0.6459 | 0.6960 |
| isotonic | 0.1633 | 0.1627 | 0.4936 | 0.0088 | -0.015 | 1.001 | 0.315 | 0.7978 | 0.6383 | 0.7006 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
