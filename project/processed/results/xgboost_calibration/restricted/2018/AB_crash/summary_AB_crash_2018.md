**Calibration of the tuned XGBoost**, restricted population, FARS 2018, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0022 (different platform or library build; see refit_check).

**Holdout:** 10,152 occupants, observed fatal share 0.311; no-skill Brier 0.2144.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1389 | 0.1355 | 0.4155 | 0.0095 | 0.006 | 1.065 | 0.314 | 0.8652 | 0.7437 | 0.7598 |
| sigmoid | 0.1389 | 0.1355 | 0.4152 | 0.0077 | -0.008 | 1.037 | 0.315 | 0.8652 | 0.7437 | 0.7601 |
| isotonic | 0.1391 | 0.1358 | 0.4160 | 0.0069 | -0.015 | 1.026 | 0.315 | 0.8649 | 0.7381 | 0.7621 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
