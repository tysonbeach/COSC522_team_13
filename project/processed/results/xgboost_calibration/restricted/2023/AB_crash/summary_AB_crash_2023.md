**Calibration of the tuned XGBoost**, restricted population, FARS 2023, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0019 (different platform or library build; see refit_check).

**Holdout:** 10,915 occupants, observed fatal share 0.312; no-skill Brier 0.2147.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1399 | 0.1406 | 0.4272 | 0.0092 | 0.006 | 1.030 | 0.313 | 0.8551 | 0.7297 | 0.7476 |
| sigmoid | 0.1400 | 0.1407 | 0.4271 | 0.0101 | -0.016 | 0.993 | 0.314 | 0.8551 | 0.7297 | 0.7477 |
| isotonic | 0.1400 | 0.1405 | 0.4265 | 0.0058 | -0.019 | 0.986 | 0.314 | 0.8551 | 0.7234 | 0.7495 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
