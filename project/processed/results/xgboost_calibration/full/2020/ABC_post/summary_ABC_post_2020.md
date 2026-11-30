**Calibration of the tuned XGBoost**, full population, FARS 2020, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0007 (different platform or library build; see refit_check).

**Holdout:** 14,172 occupants, observed fatal share 0.413; no-skill Brier 0.2424.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.0986 | 0.0973 | 0.3041 | 0.0099 | 0.048 | 1.037 | 0.409 | 0.9401 | 0.9224 | 0.8540 |
| sigmoid | 0.0987 | 0.0973 | 0.3040 | 0.0102 | 0.046 | 1.002 | 0.409 | 0.9401 | 0.9224 | 0.8540 |
| isotonic | 0.0987 | 0.0973 | 0.3037 | 0.0062 | 0.041 | 0.988 | 0.409 | 0.9400 | 0.9204 | 0.8529 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
