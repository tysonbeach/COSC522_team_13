**Calibration of the tuned XGBoost**, restricted population, FARS 2020, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0006 (different platform or library build; see refit_check).

**Holdout:** 10,242 occupants, observed fatal share 0.315; no-skill Brier 0.2157.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1431 | 0.1418 | 0.4297 | 0.0098 | 0.001 | 1.029 | 0.316 | 0.8541 | 0.7249 | 0.7429 |
| sigmoid | 0.1431 | 0.1419 | 0.4297 | 0.0105 | -0.013 | 1.003 | 0.317 | 0.8541 | 0.7249 | 0.7428 |
| isotonic | 0.1432 | 0.1419 | 0.4306 | 0.0080 | -0.019 | 0.988 | 0.317 | 0.8539 | 0.7186 | 0.7418 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
