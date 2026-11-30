**Calibration of the tuned XGBoost**, full population, FARS 2021, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0007 (different platform or library build; see refit_check).

**Holdout:** 16,149 occupants, observed fatal share 0.406; no-skill Brier 0.2411.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1528 | 0.1534 | 0.4693 | 0.0100 | -0.029 | 1.002 | 0.410 | 0.8485 | 0.8023 | 0.7613 |
| sigmoid | 0.1528 | 0.1533 | 0.4693 | 0.0087 | -0.011 | 1.013 | 0.408 | 0.8485 | 0.8023 | 0.7611 |
| isotonic | 0.1528 | 0.1535 | 0.4693 | 0.0072 | -0.013 | 1.007 | 0.408 | 0.8484 | 0.7982 | 0.7587 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
