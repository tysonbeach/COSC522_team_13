**SHAP for the tuned XGBoost**, restricted population, FARS 2023, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0021 (different platform or library build; see refit_check).

**Explained:** all 10,915 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.800; bias + SHAP equals the model's log-odds within 7.6e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | AGE | 0.4484 | 9.5% | -0.0227 | 38 |
| 2 | EXTRICAT | 0.4311 | 9.1% | -0.0675 | 4 |
| 3 | REST_USE | 0.4038 | 8.5% | -0.0618 | 9 |
| 4 | PERMVIT | 0.3756 | 7.9% | -0.0457 | 30 |
| 5 | EJECTION | 0.3274 | 6.9% | -0.0646 | 5 |
| 6 | BODY_TYP | 0.3254 | 6.9% | -0.0575 | 3 |
| 7 | P_CRASH2 | 0.2716 | 5.7% | -0.1405 | 1 |
| 8 | AIR_BAG | 0.2705 | 5.7% | -0.0256 | 8 |
| 9 | DEFORMED | 0.2427 | 5.1% | -0.1009 | 7 |
| 10 | HARM_EV | 0.2350 | 5.0% | -0.1266 | 2 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.388.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
