**Calibration of the tuned XGBoost**, restricted population, FARS 2016, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0003 (different platform or library build; see refit_check).

**Holdout:** 10,522 occupants, observed fatal share 0.314; no-skill Brier 0.2153.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1222 | 0.1208 | 0.3741 | 0.0106 | 0.017 | 1.030 | 0.313 | 0.8953 | 0.7866 | 0.7911 |
| sigmoid | 0.1222 | 0.1208 | 0.3740 | 0.0106 | 0.015 | 1.012 | 0.313 | 0.8953 | 0.7866 | 0.7910 |
| isotonic | 0.1223 | 0.1209 | 0.3747 | 0.0083 | 0.011 | 0.997 | 0.312 | 0.8950 | 0.7816 | 0.7939 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
