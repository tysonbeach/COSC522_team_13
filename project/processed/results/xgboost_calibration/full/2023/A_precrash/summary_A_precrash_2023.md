**Calibration of the tuned XGBoost**, full population, FARS 2023, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0007 (different platform or library build; see refit_check).

**Holdout:** 15,423 occupants, observed fatal share 0.400; no-skill Brier 0.2400.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1516 | 0.1487 | 0.4562 | 0.0144 | 0.004 | 1.016 | 0.400 | 0.8571 | 0.8114 | 0.7664 |
| sigmoid | 0.1516 | 0.1487 | 0.4563 | 0.0149 | 0.028 | 1.032 | 0.398 | 0.8571 | 0.8114 | 0.7658 |
| isotonic | 0.1518 | 0.1487 | 0.4560 | 0.0125 | 0.025 | 1.027 | 0.398 | 0.8570 | 0.8086 | 0.7630 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
