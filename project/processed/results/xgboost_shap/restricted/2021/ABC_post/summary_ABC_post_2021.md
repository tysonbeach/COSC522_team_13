**SHAP for the tuned XGBoost**, restricted population, FARS 2021, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0006 (different platform or library build; see refit_check).

**Explained:** all 11,637 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.782; bias + SHAP equals the model's log-odds within 1.9e-05.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | EXTRICAT | 0.4592 | 9.5% | -0.0565 | 5 |
| 2 | AGE | 0.4201 | 8.7% | -0.0263 | 37 |
| 3 | REST_USE | 0.3881 | 8.0% | -0.0497 | 9 |
| 4 | PERMVIT | 0.3834 | 7.9% | -0.0552 | 31 |
| 5 | BODY_TYP | 0.3751 | 7.7% | -0.0895 | 3 |
| 6 | EJECTION | 0.3390 | 7.0% | -0.0727 | 4 |
| 7 | HARM_EV | 0.3051 | 6.3% | -0.1951 | 2 |
| 8 | DEFORMED | 0.2864 | 5.9% | -0.1374 | 7 |
| 9 | AIR_BAG | 0.2804 | 5.8% | -0.0474 | 10 |
| 10 | IMPACT1 | 0.1886 | 3.9% | -0.0140 | 6 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.361.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
