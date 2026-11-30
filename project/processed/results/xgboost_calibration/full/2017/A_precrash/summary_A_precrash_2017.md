**Calibration of the tuned XGBoost**, full population, FARS 2017, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0001 (different platform or library build; see refit_check).

**Holdout:** 14,582 occupants, observed fatal share 0.398; no-skill Brier 0.2396.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1545 | 0.1536 | 0.4702 | 0.0115 | -0.003 | 1.009 | 0.399 | 0.8461 | 0.7950 | 0.7592 |
| sigmoid | 0.1545 | 0.1536 | 0.4703 | 0.0121 | 0.024 | 1.021 | 0.395 | 0.8461 | 0.7950 | 0.7591 |
| isotonic | 0.1546 | 0.1535 | 0.4698 | 0.0072 | 0.024 | 1.018 | 0.395 | 0.8459 | 0.7923 | 0.7595 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
