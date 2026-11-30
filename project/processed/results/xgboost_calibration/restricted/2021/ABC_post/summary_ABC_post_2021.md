**Calibration of the tuned XGBoost**, restricted population, FARS 2021, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0006 (different platform or library build; see refit_check).

**Holdout:** 11,637 occupants, observed fatal share 0.313; no-skill Brier 0.2149.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1216 | 0.1190 | 0.3682 | 0.0120 | 0.000 | 1.028 | 0.314 | 0.8985 | 0.7897 | 0.7934 |
| sigmoid | 0.1216 | 0.1190 | 0.3682 | 0.0116 | -0.000 | 1.016 | 0.313 | 0.8985 | 0.7897 | 0.7934 |
| isotonic | 0.1216 | 0.1191 | 0.3689 | 0.0077 | -0.007 | 1.001 | 0.314 | 0.8983 | 0.7843 | 0.7977 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
