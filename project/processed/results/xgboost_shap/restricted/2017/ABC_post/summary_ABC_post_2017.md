**SHAP for the tuned XGBoost**, restricted population, FARS 2017, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0008 (different platform or library build; see refit_check).

**Explained:** all 10,627 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.812; bias + SHAP equals the model's log-odds within 9.1e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | AGE | 0.4537 | 9.5% | -0.0428 | 38 |
| 2 | EXTRICAT | 0.4298 | 9.0% | -0.0474 | 4 |
| 3 | DEFORMED | 0.3955 | 8.2% | -0.1457 | 5 |
| 4 | PERMVIT | 0.3817 | 8.0% | -0.0622 | 30 |
| 5 | REST_USE | 0.3715 | 7.7% | -0.0600 | 9 |
| 6 | BODY_TYP | 0.3472 | 7.2% | -0.0657 | 3 |
| 7 | EJECTION | 0.3192 | 6.7% | -0.0753 | 6 |
| 8 | HARM_EV | 0.2242 | 4.7% | -0.1247 | 2 |
| 9 | IMPACT1 | 0.2018 | 4.2% | -0.0118 | 7 |
| 10 | P_CRASH2 | 0.1963 | 4.1% | -0.0801 | 1 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.406.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
