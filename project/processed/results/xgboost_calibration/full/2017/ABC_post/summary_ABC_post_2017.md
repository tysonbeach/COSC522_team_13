**Calibration of the tuned XGBoost**, full population, FARS 2017, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.1, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0001 (different platform or library build; see refit_check).

**Holdout:** 14,582 occupants, observed fatal share 0.398; no-skill Brier 0.2396.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.0994 | 0.1005 | 0.3124 | 0.0135 | -0.022 | 0.937 | 0.398 | 0.9355 | 0.9127 | 0.8493 |
| sigmoid | 0.0993 | 0.1004 | 0.3119 | 0.0122 | 0.009 | 0.993 | 0.397 | 0.9355 | 0.9127 | 0.8489 |
| isotonic | 0.0992 | 0.1003 | 0.3118 | 0.0098 | 0.006 | 0.982 | 0.397 | 0.9354 | 0.9098 | 0.8508 |

**Method chosen by the CV rule (training data only):** isotonic. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
