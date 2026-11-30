**Calibration of the tuned XGBoost**, restricted population, FARS 2018, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 200, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0012 (different platform or library build; see refit_check).

**Holdout:** 10,152 occupants, observed fatal share 0.311; no-skill Brier 0.2144.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1643 | 0.1620 | 0.4914 | 0.0107 | 0.025 | 1.076 | 0.315 | 0.7986 | 0.6471 | 0.6958 |
| sigmoid | 0.1643 | 0.1619 | 0.4910 | 0.0068 | 0.005 | 1.027 | 0.313 | 0.7986 | 0.6471 | 0.6978 |
| isotonic | 0.1644 | 0.1622 | 0.4916 | 0.0101 | -0.001 | 1.015 | 0.313 | 0.7982 | 0.6412 | 0.6980 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
