**SHAP for the tuned XGBoost**, full population, FARS 2020, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0002 (different platform or library build; see refit_check).

**Explained:** all 14,172 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.359; bias + SHAP equals the model's log-odds within 6.7e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.9010 | 25.7% | -0.0283 | 1 |
| 2 | BODY_TYP | 0.4351 | 12.4% | -0.0429 | 2 |
| 3 | AGE | 0.3593 | 10.3% | +0.0018 | 22 |
| 4 | SEAT_POS | 0.2726 | 7.8% | -0.0014 | 3 |
| 5 | RELJCT2 | 0.2153 | 6.1% | -0.0124 | 5 |
| 6 | MOD_YEAR | 0.1863 | 5.3% | +0.0044 | 25 |
| 7 | VSPD_LIM | 0.1540 | 4.4% | -0.0140 | 24 |
| 8 | HOUR | 0.1469 | 4.2% | -0.0087 | 4 |
| 9 | VALIGN | 0.1338 | 3.8% | +0.0045 | 13 |
| 10 | RUR_URB | 0.1147 | 3.3% | -0.0035 | 19 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.292.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
