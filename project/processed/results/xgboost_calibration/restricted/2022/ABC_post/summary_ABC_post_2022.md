**Calibration of the tuned XGBoost**, restricted population, FARS 2022, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0004 (different platform or library build; see refit_check).

**Holdout:** 11,299 occupants, observed fatal share 0.312; no-skill Brier 0.2147.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1207 | 0.1216 | 0.3749 | 0.0137 | 0.004 | 1.003 | 0.312 | 0.8931 | 0.7888 | 0.7942 |
| sigmoid | 0.1207 | 0.1216 | 0.3749 | 0.0140 | 0.003 | 0.997 | 0.312 | 0.8931 | 0.7888 | 0.7940 |
| isotonic | 0.1207 | 0.1217 | 0.3743 | 0.0110 | -0.000 | 0.988 | 0.312 | 0.8928 | 0.7835 | 0.7965 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
