**Calibration of the tuned XGBoost**, restricted population, FARS 2022, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0004 (different platform or library build; see refit_check).

**Holdout:** 11,299 occupants, observed fatal share 0.312; no-skill Brier 0.2147.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1394 | 0.1384 | 0.4215 | 0.0107 | 0.019 | 1.033 | 0.312 | 0.8603 | 0.7331 | 0.7515 |
| sigmoid | 0.1394 | 0.1384 | 0.4214 | 0.0115 | 0.004 | 1.013 | 0.312 | 0.8603 | 0.7331 | 0.7522 |
| isotonic | 0.1395 | 0.1385 | 0.4212 | 0.0087 | 0.001 | 1.006 | 0.312 | 0.8603 | 0.7285 | 0.7541 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
