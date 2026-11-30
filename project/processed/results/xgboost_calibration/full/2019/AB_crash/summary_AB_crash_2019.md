**Calibration of the tuned XGBoost**, full population, FARS 2019, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0002 (different platform or library build; see refit_check).

**Holdout:** 14,049 occupants, observed fatal share 0.394; no-skill Brier 0.2388.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1137 | 0.1143 | 0.3497 | 0.0120 | 0.006 | 1.058 | 0.396 | 0.9152 | 0.8892 | 0.8183 |
| sigmoid | 0.1138 | 0.1144 | 0.3494 | 0.0108 | -0.006 | 1.010 | 0.395 | 0.9152 | 0.8892 | 0.8187 |
| isotonic | 0.1138 | 0.1143 | 0.3485 | 0.0058 | -0.006 | 1.005 | 0.395 | 0.9150 | 0.8861 | 0.8205 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
