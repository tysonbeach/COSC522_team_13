**Calibration of the tuned XGBoost**, restricted population, FARS 2019, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0011 (different platform or library build; see refit_check).

**Holdout:** 10,050 occupants, observed fatal share 0.314; no-skill Brier 0.2154.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1216 | 0.1222 | 0.3760 | 0.0122 | -0.001 | 1.015 | 0.315 | 0.8923 | 0.7959 | 0.7870 |
| sigmoid | 0.1216 | 0.1222 | 0.3760 | 0.0129 | 0.001 | 1.004 | 0.314 | 0.8923 | 0.7959 | 0.7867 |
| isotonic | 0.1217 | 0.1223 | 0.3756 | 0.0110 | -0.005 | 0.997 | 0.314 | 0.8922 | 0.7906 | 0.7897 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
