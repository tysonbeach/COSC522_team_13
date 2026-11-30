**Calibration of the tuned XGBoost**, full population, FARS 2019, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0003 (different platform or library build; see refit_check).

**Holdout:** 14,049 occupants, observed fatal share 0.394; no-skill Brier 0.2388.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1537 | 0.1526 | 0.4678 | 0.0126 | -0.021 | 1.006 | 0.398 | 0.8477 | 0.7934 | 0.7611 |
| sigmoid | 0.1537 | 0.1526 | 0.4678 | 0.0121 | 0.010 | 1.025 | 0.394 | 0.8477 | 0.7934 | 0.7612 |
| isotonic | 0.1538 | 0.1528 | 0.4680 | 0.0117 | 0.008 | 1.018 | 0.394 | 0.8474 | 0.7896 | 0.7616 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
