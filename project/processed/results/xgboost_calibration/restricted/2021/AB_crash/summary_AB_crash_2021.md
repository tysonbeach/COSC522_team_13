**Calibration of the tuned XGBoost**, restricted population, FARS 2021, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0003 (different platform or library build; see refit_check).

**Holdout:** 11,637 occupants, observed fatal share 0.313; no-skill Brier 0.2149.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1420 | 0.1406 | 0.4285 | 0.0087 | 0.012 | 1.001 | 0.311 | 0.8556 | 0.7232 | 0.7454 |
| sigmoid | 0.1421 | 0.1406 | 0.4286 | 0.0092 | -0.000 | 0.980 | 0.311 | 0.8556 | 0.7232 | 0.7460 |
| isotonic | 0.1421 | 0.1406 | 0.4296 | 0.0120 | -0.005 | 0.962 | 0.311 | 0.8555 | 0.7183 | 0.7428 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
