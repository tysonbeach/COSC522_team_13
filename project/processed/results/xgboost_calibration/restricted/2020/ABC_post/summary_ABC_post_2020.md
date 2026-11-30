**Calibration of the tuned XGBoost**, restricted population, FARS 2020, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0017 (different platform or library build; see refit_check).

**Holdout:** 10,242 occupants, observed fatal share 0.315; no-skill Brier 0.2157.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1221 | 0.1228 | 0.3772 | 0.0158 | 0.014 | 1.004 | 0.313 | 0.8929 | 0.7876 | 0.7860 |
| sigmoid | 0.1222 | 0.1229 | 0.3772 | 0.0159 | 0.014 | 1.000 | 0.313 | 0.8929 | 0.7876 | 0.7860 |
| isotonic | 0.1223 | 0.1226 | 0.3760 | 0.0108 | 0.008 | 0.994 | 0.314 | 0.8928 | 0.7833 | 0.7852 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
