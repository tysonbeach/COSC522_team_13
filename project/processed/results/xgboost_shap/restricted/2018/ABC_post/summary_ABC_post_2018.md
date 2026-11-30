**SHAP for the tuned XGBoost**, restricted population, FARS 2018, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0001 (different platform or library build; see refit_check).

**Explained:** all 10,152 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.800; bias + SHAP equals the model's log-odds within 7.6e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | AGE | 0.4507 | 9.1% | -0.0489 | 38 |
| 2 | EXTRICAT | 0.4421 | 8.9% | -0.0732 | 5 |
| 3 | PERMVIT | 0.3839 | 7.7% | -0.0260 | 33 |
| 4 | DEFORMED | 0.3821 | 7.7% | -0.1433 | 2 |
| 5 | REST_USE | 0.3682 | 7.4% | -0.0541 | 10 |
| 6 | BODY_TYP | 0.3563 | 7.2% | -0.0762 | 3 |
| 7 | EJECTION | 0.3399 | 6.8% | -0.0733 | 6 |
| 8 | HARM_EV | 0.2431 | 4.9% | -0.1444 | 4 |
| 9 | AIR_BAG | 0.2381 | 4.8% | -0.0338 | 12 |
| 10 | P_CRASH2 | 0.2160 | 4.3% | -0.0822 | 1 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.361.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
