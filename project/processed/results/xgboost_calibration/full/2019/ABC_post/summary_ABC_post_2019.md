**Calibration of the tuned XGBoost**, full population, FARS 2019, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0001 (different platform or library build; see refit_check).

**Holdout:** 14,049 occupants, observed fatal share 0.394; no-skill Brier 0.2388.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.0988 | 0.0991 | 0.3062 | 0.0129 | -0.030 | 1.051 | 0.398 | 0.9376 | 0.9136 | 0.8450 |
| sigmoid | 0.0989 | 0.0991 | 0.3059 | 0.0132 | -0.032 | 1.012 | 0.397 | 0.9376 | 0.9136 | 0.8451 |
| isotonic | 0.0989 | 0.0989 | 0.3044 | 0.0061 | -0.030 | 1.010 | 0.397 | 0.9375 | 0.9113 | 0.8452 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
