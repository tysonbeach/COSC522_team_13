**SHAP for the tuned XGBoost**, restricted population, FARS 2016, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0012 (different platform or library build; see refit_check).

**Explained:** all 10,522 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.807; bias + SHAP equals the model's log-odds within 6.7e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.5527 | 13.7% | -0.0936 | 5 |
| 2 | AGE | 0.4473 | 11.1% | -0.0174 | 31 |
| 3 | PERMVIT | 0.3888 | 9.6% | -0.0377 | 23 |
| 4 | BODY_TYP | 0.3606 | 8.9% | -0.0608 | 2 |
| 5 | HARM_EV | 0.3469 | 8.6% | -0.1962 | 3 |
| 6 | P_CRASH2 | 0.2193 | 5.4% | -0.1126 | 1 |
| 7 | PCRASH5 | 0.2088 | 5.2% | -0.0048 | 8 |
| 8 | IMPACT1 | 0.1888 | 4.7% | -0.0379 | 4 |
| 9 | VSPD_LIM | 0.1637 | 4.0% | -0.0106 | 37 |
| 10 | MOD_YEAR | 0.1354 | 3.4% | -0.0184 | 38 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.283.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
