**Calibration of the tuned XGBoost**, full population, FARS 2023, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0004 (different platform or library build; see refit_check).

**Holdout:** 15,423 occupants, observed fatal share 0.400; no-skill Brier 0.2400.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.0974 | 0.0988 | 0.3065 | 0.0100 | 0.023 | 1.027 | 0.399 | 0.9383 | 0.9161 | 0.8499 |
| sigmoid | 0.0975 | 0.0988 | 0.3064 | 0.0121 | 0.024 | 0.994 | 0.398 | 0.9383 | 0.9161 | 0.8499 |
| isotonic | 0.0974 | 0.0986 | 0.3054 | 0.0068 | 0.023 | 0.984 | 0.398 | 0.9382 | 0.9137 | 0.8529 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
