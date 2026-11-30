**SHAP for the tuned XGBoost**, restricted population, FARS 2020, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0017 (different platform or library build; see refit_check).

**Explained:** all 10,242 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.752; bias + SHAP equals the model's log-odds within 8.6e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | EXTRICAT | 0.4550 | 9.5% | -0.0710 | 1 |
| 2 | AGE | 0.4182 | 8.7% | -0.0370 | 39 |
| 3 | REST_USE | 0.3974 | 8.3% | -0.0553 | 9 |
| 4 | EJECTION | 0.3523 | 7.3% | -0.0749 | 5 |
| 5 | BODY_TYP | 0.3491 | 7.3% | -0.0669 | 4 |
| 6 | PERMVIT | 0.3416 | 7.1% | -0.0532 | 32 |
| 7 | DEFORMED | 0.2969 | 6.2% | -0.1120 | 7 |
| 8 | HARM_EV | 0.2670 | 5.6% | -0.1701 | 3 |
| 9 | AIR_BAG | 0.2538 | 5.3% | -0.0305 | 10 |
| 10 | P_CRASH2 | 0.2092 | 4.4% | -0.0999 | 2 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.378.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
