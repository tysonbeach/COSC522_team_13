**Calibration of the tuned XGBoost**, restricted population, FARS 2021, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 200, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0020 (different platform or library build; see refit_check).

**Holdout:** 11,637 occupants, observed fatal share 0.313; no-skill Brier 0.2149.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1663 | 0.1637 | 0.4945 | 0.0163 | 0.026 | 1.091 | 0.318 | 0.7970 | 0.6385 | 0.6861 |
| sigmoid | 0.1663 | 0.1637 | 0.4940 | 0.0134 | 0.004 | 1.040 | 0.316 | 0.7970 | 0.6385 | 0.6881 |
| isotonic | 0.1664 | 0.1636 | 0.4935 | 0.0117 | 0.001 | 1.035 | 0.316 | 0.7971 | 0.6333 | 0.6850 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
