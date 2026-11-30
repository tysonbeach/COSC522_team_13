**SHAP for the tuned XGBoost**, restricted population, FARS 2020, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0006 (different platform or library build; see refit_check).

**Explained:** all 10,242 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.750; bias + SHAP equals the model's log-odds within 9.5e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.5691 | 14.1% | -0.0772 | 4 |
| 2 | AGE | 0.4149 | 10.3% | -0.0271 | 32 |
| 3 | BODY_TYP | 0.4061 | 10.1% | -0.0654 | 3 |
| 4 | PERMVIT | 0.3490 | 8.7% | -0.0514 | 24 |
| 5 | HARM_EV | 0.3311 | 8.2% | -0.1827 | 2 |
| 6 | P_CRASH2 | 0.2533 | 6.3% | -0.1379 | 1 |
| 7 | PCRASH5 | 0.1875 | 4.7% | +0.0022 | 8 |
| 8 | IMPACT1 | 0.1711 | 4.2% | -0.0345 | 5 |
| 9 | VSPD_LIM | 0.1487 | 3.7% | -0.0031 | 37 |
| 10 | MOD_YEAR | 0.1147 | 2.8% | -0.0072 | 38 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.322.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
