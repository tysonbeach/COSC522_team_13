**Calibration of the tuned XGBoost**, restricted population, FARS 2017, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 3, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0004 (different platform or library build; see refit_check).

**Holdout:** 10,627 occupants, observed fatal share 0.311; no-skill Brier 0.2143.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1648 | 0.1655 | 0.4989 | 0.0201 | 0.062 | 1.062 | 0.308 | 0.7906 | 0.6336 | 0.6751 |
| sigmoid | 0.1649 | 0.1656 | 0.4987 | 0.0197 | 0.034 | 1.004 | 0.306 | 0.7906 | 0.6336 | 0.6768 |
| isotonic | 0.1649 | 0.1654 | 0.4978 | 0.0133 | 0.029 | 0.994 | 0.306 | 0.7906 | 0.6264 | 0.6813 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
