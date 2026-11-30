**SHAP for the tuned XGBoost**, full population, FARS 2017, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0001 (different platform or library build; see refit_check).

**Explained:** all 14,582 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.405; bias + SHAP equals the model's log-odds within 4.3e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.8730 | 24.7% | -0.0226 | 1 |
| 2 | BODY_TYP | 0.4058 | 11.5% | -0.0452 | 2 |
| 3 | AGE | 0.3814 | 10.8% | -0.0184 | 22 |
| 4 | SEAT_POS | 0.2664 | 7.5% | -0.0133 | 3 |
| 5 | RELJCT2 | 0.1984 | 5.6% | -0.0111 | 5 |
| 6 | VSPD_LIM | 0.1802 | 5.1% | -0.0086 | 24 |
| 7 | MOD_YEAR | 0.1729 | 4.9% | -0.0122 | 25 |
| 8 | HOUR | 0.1411 | 4.0% | -0.0026 | 4 |
| 9 | VALIGN | 0.1406 | 4.0% | +0.0011 | 13 |
| 10 | VNUM_LAN | 0.0894 | 2.5% | -0.0054 | 11 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.240.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
