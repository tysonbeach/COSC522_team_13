**Calibration of the tuned XGBoost**, restricted population, FARS 2023, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 200, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0005 (different platform or library build; see refit_check).

**Holdout:** 10,915 occupants, observed fatal share 0.312; no-skill Brier 0.2147.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1649 | 0.1661 | 0.5004 | 0.0128 | 0.012 | 1.031 | 0.314 | 0.7902 | 0.6283 | 0.6801 |
| sigmoid | 0.1650 | 0.1662 | 0.5003 | 0.0144 | -0.008 | 0.983 | 0.312 | 0.7902 | 0.6283 | 0.6814 |
| isotonic | 0.1650 | 0.1663 | 0.5004 | 0.0081 | -0.015 | 0.970 | 0.312 | 0.7899 | 0.6214 | 0.6801 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
