**SHAP for the tuned XGBoost**, restricted population, FARS 2017, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0023 (different platform or library build; see refit_check).

**Explained:** all 10,627 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.813; bias + SHAP equals the model's log-odds within 8.1e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.5481 | 13.9% | -0.0970 | 4 |
| 2 | AGE | 0.4389 | 11.2% | -0.0251 | 32 |
| 3 | PERMVIT | 0.3857 | 9.8% | -0.0618 | 23 |
| 4 | BODY_TYP | 0.3691 | 9.4% | -0.0601 | 3 |
| 5 | HARM_EV | 0.2714 | 6.9% | -0.1152 | 2 |
| 6 | P_CRASH2 | 0.2665 | 6.8% | -0.1331 | 1 |
| 7 | IMPACT1 | 0.1835 | 4.7% | -0.0051 | 5 |
| 8 | VSPD_LIM | 0.1553 | 4.0% | -0.0092 | 37 |
| 9 | PCRASH5 | 0.1410 | 3.6% | -0.0025 | 8 |
| 10 | MOD_YEAR | 0.1298 | 3.3% | -0.0078 | 38 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.321.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
