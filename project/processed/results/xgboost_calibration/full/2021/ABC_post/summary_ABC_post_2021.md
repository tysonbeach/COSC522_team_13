**Calibration of the tuned XGBoost**, full population, FARS 2021, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0001 (different platform or library build; see refit_check).

**Holdout:** 16,149 occupants, observed fatal share 0.406; no-skill Brier 0.2411.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.0977 | 0.0968 | 0.3025 | 0.0072 | 0.011 | 1.050 | 0.406 | 0.9400 | 0.9214 | 0.8568 |
| sigmoid | 0.0978 | 0.0968 | 0.3023 | 0.0078 | 0.009 | 1.016 | 0.405 | 0.9400 | 0.9214 | 0.8570 |
| isotonic | 0.0977 | 0.0968 | 0.3019 | 0.0047 | 0.004 | 1.006 | 0.405 | 0.9400 | 0.9190 | 0.8569 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
