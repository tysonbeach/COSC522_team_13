**SHAP for the tuned XGBoost**, full population, FARS 2021, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.1, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0002 (different platform or library build; see refit_check).

**Explained:** all 16,149 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.396; bias + SHAP equals the model's log-odds within 1.1e-05.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.8320 | 14.9% | -0.0591 | 4 |
| 2 | PERMVIT | 0.8137 | 14.5% | +0.2833 | 13 |
| 3 | HARM_EV | 0.6426 | 11.5% | -0.3105 | 1 |
| 4 | BODY_TYP | 0.4642 | 8.3% | -0.0648 | 3 |
| 5 | AGE | 0.3965 | 7.1% | +0.0080 | 36 |
| 6 | P_CRASH2 | 0.3416 | 6.1% | -0.1699 | 2 |
| 7 | PCRASH5 | 0.2371 | 4.2% | +0.0563 | 5 |
| 8 | IMPACT1 | 0.1813 | 3.2% | -0.0462 | 6 |
| 9 | VSPD_LIM | 0.1789 | 3.2% | -0.0118 | 37 |
| 10 | MOD_YEAR | 0.1218 | 2.2% | -0.0040 | 38 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.325.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
