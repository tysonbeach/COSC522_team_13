**Calibration of the tuned XGBoost**, full population, FARS 2022, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.1, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0000 (different platform or library build; see refit_check).

**Holdout:** 15,933 occupants, observed fatal share 0.399; no-skill Brier 0.2398.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.1105 | 0.1123 | 0.3436 | 0.0130 | -0.008 | 0.943 | 0.398 | 0.9189 | 0.8956 | 0.8276 |
| sigmoid | 0.1104 | 0.1121 | 0.3433 | 0.0101 | 0.006 | 0.984 | 0.398 | 0.9189 | 0.8956 | 0.8270 |
| isotonic | 0.1105 | 0.1120 | 0.3425 | 0.0062 | 0.008 | 0.980 | 0.397 | 0.9189 | 0.8930 | 0.8268 |

**Method chosen by the CV rule (training data only):** sigmoid. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
