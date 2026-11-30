**Calibration of the tuned XGBoost**, restricted population, FARS 2019, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0011 (different platform or library build; see refit_check).

**Holdout:** 10,050 occupants, observed fatal share 0.314; no-skill Brier 0.2154.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1389 | 0.1396 | 0.4246 | 0.0164 | 0.024 | 1.041 | 0.313 | 0.8567 | 0.7430 | 0.7415 |
| sigmoid | 0.1389 | 0.1396 | 0.4245 | 0.0173 | 0.010 | 1.015 | 0.313 | 0.8567 | 0.7430 | 0.7426 |
| isotonic | 0.1391 | 0.1393 | 0.4235 | 0.0113 | 0.008 | 1.012 | 0.314 | 0.8566 | 0.7368 | 0.7397 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
