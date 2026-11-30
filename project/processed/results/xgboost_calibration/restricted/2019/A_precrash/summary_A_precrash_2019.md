**Calibration of the tuned XGBoost**, restricted population, FARS 2019, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 200, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0008 (different platform or library build; see refit_check).

**Holdout:** 10,050 occupants, observed fatal share 0.314; no-skill Brier 0.2154.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1646 | 0.1658 | 0.5016 | 0.0119 | 0.046 | 1.052 | 0.312 | 0.7876 | 0.6406 | 0.6888 |
| sigmoid | 0.1646 | 0.1658 | 0.5015 | 0.0114 | 0.030 | 1.007 | 0.310 | 0.7876 | 0.6406 | 0.6916 |
| isotonic | 0.1648 | 0.1660 | 0.5019 | 0.0111 | 0.023 | 0.996 | 0.310 | 0.7873 | 0.6343 | 0.6861 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
