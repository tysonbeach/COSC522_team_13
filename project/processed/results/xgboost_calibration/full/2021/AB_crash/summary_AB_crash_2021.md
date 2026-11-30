**Calibration of the tuned XGBoost**, full population, FARS 2021, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.1, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0002 (different platform or library build; see refit_check).

**Holdout:** 16,149 occupants, observed fatal share 0.406; no-skill Brier 0.2411.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1143 | 0.1136 | 0.3478 | 0.0073 | -0.015 | 0.983 | 0.406 | 0.9172 | 0.8963 | 0.8247 |
| sigmoid | 0.1142 | 0.1135 | 0.3479 | 0.0058 | -0.000 | 1.034 | 0.407 | 0.9172 | 0.8963 | 0.8246 |
| isotonic | 0.1142 | 0.1135 | 0.3475 | 0.0070 | -0.005 | 1.028 | 0.407 | 0.9172 | 0.8939 | 0.8239 |

**Method chosen by the CV rule (training data only):** sigmoid. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
