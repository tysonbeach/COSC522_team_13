**Calibration of the tuned XGBoost**, restricted population, FARS 2018, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0001 (different platform or library build; see refit_check).

**Holdout:** 10,152 occupants, observed fatal share 0.311; no-skill Brier 0.2144.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1195 | 0.1202 | 0.3718 | 0.0093 | 0.021 | 0.994 | 0.309 | 0.8956 | 0.7878 | 0.7931 |
| sigmoid | 0.1195 | 0.1203 | 0.3719 | 0.0100 | 0.020 | 0.985 | 0.308 | 0.8956 | 0.7878 | 0.7932 |
| isotonic | 0.1195 | 0.1203 | 0.3719 | 0.0065 | 0.016 | 0.970 | 0.308 | 0.8955 | 0.7829 | 0.7950 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
