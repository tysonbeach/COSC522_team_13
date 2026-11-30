**Calibration of the tuned XGBoost**, full population, FARS 2016, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0004 (different platform or library build; see refit_check).

**Holdout:** 14,497 occupants, observed fatal share 0.402; no-skill Brier 0.2404.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1540 | 0.1542 | 0.4722 | 0.0106 | -0.041 | 0.990 | 0.408 | 0.8470 | 0.7919 | 0.7622 |
| sigmoid | 0.1540 | 0.1542 | 0.4721 | 0.0099 | -0.019 | 1.000 | 0.405 | 0.8470 | 0.7919 | 0.7619 |
| isotonic | 0.1540 | 0.1541 | 0.4717 | 0.0084 | -0.019 | 0.997 | 0.405 | 0.8470 | 0.7886 | 0.7610 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
