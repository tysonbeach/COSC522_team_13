**Calibration of the tuned XGBoost**, full population, FARS 2016, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0004 (different platform or library build; see refit_check).

**Holdout:** 14,497 occupants, observed fatal share 0.402; no-skill Brier 0.2404.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1002 | 0.0997 | 0.3114 | 0.0070 | -0.028 | 1.058 | 0.406 | 0.9362 | 0.9149 | 0.8523 |
| sigmoid | 0.1003 | 0.0997 | 0.3110 | 0.0055 | -0.031 | 1.022 | 0.406 | 0.9362 | 0.9149 | 0.8522 |
| isotonic | 0.1003 | 0.1000 | 0.3116 | 0.0092 | -0.033 | 1.016 | 0.406 | 0.9361 | 0.9123 | 0.8526 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
