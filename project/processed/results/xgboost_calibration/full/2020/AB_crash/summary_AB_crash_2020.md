**Calibration of the tuned XGBoost**, full population, FARS 2020, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.1, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0006 (different platform or library build; see refit_check).

**Holdout:** 14,172 occupants, observed fatal share 0.413; no-skill Brier 0.2424.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1159 | 0.1134 | 0.3480 | 0.0095 | 0.031 | 0.970 | 0.408 | 0.9184 | 0.8992 | 0.8250 |
| sigmoid | 0.1158 | 0.1133 | 0.3480 | 0.0082 | 0.052 | 1.028 | 0.408 | 0.9184 | 0.8992 | 0.8249 |
| isotonic | 0.1157 | 0.1135 | 0.3483 | 0.0076 | 0.047 | 1.018 | 0.408 | 0.9184 | 0.8965 | 0.8228 |

**Method chosen by the CV rule (training data only):** sigmoid. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
