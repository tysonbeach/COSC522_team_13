**Calibration of the tuned XGBoost**, full population, FARS 2018, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0000 (different platform or library build; see refit_check).

**Holdout:** 14,077 occupants, observed fatal share 0.402; no-skill Brier 0.2404.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1140 | 0.1136 | 0.3500 | 0.0117 | 0.028 | 1.065 | 0.401 | 0.9168 | 0.8934 | 0.8232 |
| sigmoid | 0.1140 | 0.1135 | 0.3496 | 0.0105 | 0.017 | 1.021 | 0.401 | 0.9168 | 0.8934 | 0.8232 |
| isotonic | 0.1140 | 0.1140 | 0.3508 | 0.0130 | 0.014 | 1.009 | 0.401 | 0.9167 | 0.8908 | 0.8247 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
