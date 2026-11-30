**Calibration of the tuned XGBoost**, full population, FARS 2023, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.1, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0007 (different platform or library build; see refit_check).

**Holdout:** 15,423 occupants, observed fatal share 0.400; no-skill Brier 0.2400.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1133 | 0.1121 | 0.3423 | 0.0145 | 0.034 | 1.002 | 0.397 | 0.9200 | 0.8952 | 0.8225 |
| sigmoid | 0.1132 | 0.1120 | 0.3426 | 0.0158 | 0.054 | 1.053 | 0.396 | 0.9200 | 0.8952 | 0.8227 |
| isotonic | 0.1132 | 0.1120 | 0.3425 | 0.0118 | 0.051 | 1.051 | 0.397 | 0.9198 | 0.8923 | 0.8225 |

**Method chosen by the CV rule (training data only):** sigmoid. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
