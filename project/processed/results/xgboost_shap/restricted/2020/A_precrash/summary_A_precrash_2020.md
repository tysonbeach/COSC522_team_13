**SHAP for the tuned XGBoost**, restricted population, FARS 2020, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0011 (different platform or library build; see refit_check).

**Explained:** all 10,242 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.747; bias + SHAP equals the model's log-odds within 6.2e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.6417 | 20.7% | -0.0821 | 2 |
| 2 | BODY_TYP | 0.4723 | 15.2% | -0.0768 | 1 |
| 3 | AGE | 0.4195 | 13.5% | -0.0300 | 22 |
| 4 | MOD_YEAR | 0.1731 | 5.6% | -0.0091 | 24 |
| 5 | VSPD_LIM | 0.1609 | 5.2% | -0.0053 | 25 |
| 6 | RELJCT2 | 0.1510 | 4.9% | -0.0111 | 6 |
| 7 | SEAT_POS | 0.1443 | 4.6% | -0.0169 | 3 |
| 8 | HOUR | 0.1416 | 4.6% | -0.0063 | 4 |
| 9 | RUR_URB | 0.1055 | 3.4% | +0.0027 | 17 |
| 10 | PER_TYP | 0.0936 | 3.0% | -0.0007 | 21 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.193.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
