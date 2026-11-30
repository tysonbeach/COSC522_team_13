**Calibration of the tuned XGBoost**, restricted population, FARS 2017, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0023 (different platform or library build; see refit_check).

**Holdout:** 10,627 occupants, observed fatal share 0.311; no-skill Brier 0.2143.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1398 | 0.1419 | 0.4307 | 0.0175 | 0.023 | 1.025 | 0.310 | 0.8521 | 0.7254 | 0.7370 |
| sigmoid | 0.1399 | 0.1419 | 0.4307 | 0.0184 | 0.002 | 0.991 | 0.310 | 0.8521 | 0.7254 | 0.7379 |
| isotonic | 0.1399 | 0.1417 | 0.4305 | 0.0124 | -0.004 | 0.980 | 0.310 | 0.8518 | 0.7193 | 0.7307 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
