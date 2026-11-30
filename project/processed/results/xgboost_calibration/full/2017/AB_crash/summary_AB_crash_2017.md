**Calibration of the tuned XGBoost**, full population, FARS 2017, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.1, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0004 (different platform or library build; see refit_check).

**Holdout:** 14,582 occupants, observed fatal share 0.398; no-skill Brier 0.2396.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1149 | 0.1145 | 0.3516 | 0.0101 | -0.001 | 0.968 | 0.397 | 0.9151 | 0.8909 | 0.8196 |
| sigmoid | 0.1148 | 0.1144 | 0.3515 | 0.0080 | 0.020 | 1.011 | 0.396 | 0.9151 | 0.8909 | 0.8186 |
| isotonic | 0.1148 | 0.1144 | 0.3509 | 0.0053 | 0.017 | 1.007 | 0.396 | 0.9152 | 0.8882 | 0.8190 |

**Method chosen by the CV rule (training data only):** sigmoid. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
