**SHAP for the tuned XGBoost**, full population, FARS 2018, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0013 (different platform or library build; see refit_check).

**Explained:** all 14,077 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.423; bias + SHAP equals the model's log-odds within 6.7e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.8733 | 24.4% | -0.0128 | 1 |
| 2 | BODY_TYP | 0.4302 | 12.0% | -0.0491 | 2 |
| 3 | AGE | 0.3803 | 10.6% | -0.0059 | 22 |
| 4 | PER_TYP | 0.2172 | 6.1% | +0.0042 | 7 |
| 5 | MOD_YEAR | 0.2052 | 5.7% | -0.0054 | 24 |
| 6 | RELJCT2 | 0.1954 | 5.5% | -0.0119 | 5 |
| 7 | VSPD_LIM | 0.1939 | 5.4% | -0.0094 | 25 |
| 8 | HOUR | 0.1462 | 4.1% | -0.0144 | 4 |
| 9 | SEAT_POS | 0.1270 | 3.5% | -0.0046 | 3 |
| 10 | VALIGN | 0.1204 | 3.4% | -0.0009 | 14 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.352.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
