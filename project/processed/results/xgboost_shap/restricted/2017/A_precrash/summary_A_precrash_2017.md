**SHAP for the tuned XGBoost**, restricted population, FARS 2017, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 3, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0004 (different platform or library build; see refit_check).

**Explained:** all 10,627 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.809; bias + SHAP equals the model's log-odds within 3.8e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.5700 | 21.7% | -0.0881 | 2 |
| 2 | AGE | 0.4173 | 15.9% | -0.0253 | 10 |
| 3 | BODY_TYP | 0.3921 | 14.9% | -0.0560 | 1 |
| 4 | MOD_YEAR | 0.1750 | 6.7% | -0.0061 | 23 |
| 5 | VSPD_LIM | 0.1571 | 6.0% | -0.0077 | 24 |
| 6 | SEAT_POS | 0.1376 | 5.2% | +0.0023 | 3 |
| 7 | RELJCT2 | 0.1283 | 4.9% | -0.0112 | 7 |
| 8 | HOUR | 0.0746 | 2.8% | -0.0000 | 4 |
| 9 | VTRAFWAY | 0.0729 | 2.8% | -0.0031 | 18 |
| 10 | RUR_URB | 0.0714 | 2.7% | -0.0022 | 6 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.485.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
