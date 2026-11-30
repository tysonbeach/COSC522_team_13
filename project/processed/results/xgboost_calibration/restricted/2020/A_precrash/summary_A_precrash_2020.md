**Calibration of the tuned XGBoost**, restricted population, FARS 2020, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0011 (different platform or library build; see refit_check).

**Holdout:** 10,242 occupants, observed fatal share 0.315; no-skill Brier 0.2157.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1675 | 0.1682 | 0.5060 | 0.0168 | -0.102 | 0.907 | 0.323 | 0.7855 | 0.6277 | 0.6879 |
| sigmoid | 0.1673 | 0.1679 | 0.5051 | 0.0101 | -0.050 | 0.973 | 0.321 | 0.7855 | 0.6277 | 0.6854 |
| isotonic | 0.1675 | 0.1680 | 0.5054 | 0.0116 | -0.057 | 0.961 | 0.321 | 0.7853 | 0.6201 | 0.6879 |

**Method chosen by the CV rule (training data only):** sigmoid. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
