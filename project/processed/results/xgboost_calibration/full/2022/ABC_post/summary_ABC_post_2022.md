**Calibration of the tuned XGBoost**, full population, FARS 2022, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0000 (different platform or library build; see refit_check).

**Holdout:** 15,933 occupants, observed fatal share 0.399; no-skill Brier 0.2398.

| Method | CV Brier | Brier | Log loss | ECE | Intercept | Slope | Mean predicted | ROC-AUC | AP | Macro-F1 |
|---|---|---|---|---|---|---|---|---|---|---|
| uncalibrated | 0.0959 | 0.0975 | 0.3023 | 0.0132 | 0.052 | 1.026 | 0.395 | 0.9394 | 0.9187 | 0.8509 |
| sigmoid | 0.0960 | 0.0976 | 0.3023 | 0.0145 | 0.048 | 0.986 | 0.394 | 0.9394 | 0.9187 | 0.8512 |
| isotonic | 0.0960 | 0.0975 | 0.3013 | 0.0086 | 0.044 | 0.976 | 0.394 | 0.9393 | 0.9164 | 0.8489 |

**Method chosen by the CV rule (training data only):** uncalibrated. Holdout values are reported for all methods and did not affect the choice.

ECE: mean absolute gap between predicted and observed fatal share over 10 equal-count bins. Intercept/slope: logistic regression of FATAL on logit(probability); 0 and 1 are ideal, slope < 1 means over-confident. Associations within FARS fatal crashes, not causal effects.
