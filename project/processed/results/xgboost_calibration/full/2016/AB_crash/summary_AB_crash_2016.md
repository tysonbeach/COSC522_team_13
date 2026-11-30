**Calibration of the tuned XGBoost**, full population, FARS 2016, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0002 (different platform or library build; see refit_check).

**Holdout:** 14,497 occupants, observed fatal share 0.402; no-skill Brier 0.2404.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1149 | 0.1153 | 0.3546 | 0.0084 | -0.011 | 1.067 | 0.406 | 0.9144 | 0.8908 | 0.8202 |
| sigmoid | 0.1150 | 0.1153 | 0.3542 | 0.0084 | -0.027 | 1.013 | 0.406 | 0.9144 | 0.8908 | 0.8208 |
| isotonic | 0.1150 | 0.1154 | 0.3541 | 0.0090 | -0.027 | 1.008 | 0.405 | 0.9142 | 0.8874 | 0.8209 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
