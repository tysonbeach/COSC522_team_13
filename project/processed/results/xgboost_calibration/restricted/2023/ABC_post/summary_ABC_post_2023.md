**Calibration of the tuned XGBoost**, restricted population, FARS 2023, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0021 (different platform or library build; see refit_check).

**Holdout:** 10,915 occupants, observed fatal share 0.312; no-skill Brier 0.2147.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1217 | 0.1201 | 0.3700 | 0.0117 | 0.008 | 1.050 | 0.314 | 0.8967 | 0.7941 | 0.7910 |
| sigmoid | 0.1218 | 0.1201 | 0.3699 | 0.0118 | 0.009 | 1.037 | 0.313 | 0.8967 | 0.7941 | 0.7910 |
| isotonic | 0.1217 | 0.1201 | 0.3690 | 0.0056 | 0.005 | 1.031 | 0.313 | 0.8963 | 0.7881 | 0.7939 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
