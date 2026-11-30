**Calibration of the tuned XGBoost**, full population, FARS 2018, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0002 (different platform or library build; see refit_check).

**Holdout:** 14,077 occupants, observed fatal share 0.402; no-skill Brier 0.2404.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.0975 | 0.0994 | 0.3085 | 0.0110 | 0.015 | 1.036 | 0.401 | 0.9371 | 0.9160 | 0.8482 |
| sigmoid | 0.0975 | 0.0995 | 0.3084 | 0.0121 | 0.017 | 1.005 | 0.400 | 0.9371 | 0.9160 | 0.8482 |
| isotonic | 0.0975 | 0.0993 | 0.3076 | 0.0051 | 0.015 | 1.000 | 0.400 | 0.9369 | 0.9134 | 0.8500 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
