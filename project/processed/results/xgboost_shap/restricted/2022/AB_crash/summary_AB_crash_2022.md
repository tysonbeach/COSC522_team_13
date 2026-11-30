**SHAP for the tuned XGBoost**, restricted population, FARS 2022, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0004 (different platform or library build; see refit_check).

**Explained:** all 11,299 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.793; bias + SHAP equals the model's log-odds within 6.2e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.5862 | 14.7% | -0.0936 | 4 |
| 2 | AGE | 0.4234 | 10.6% | -0.0246 | 33 |
| 3 | BODY_TYP | 0.4053 | 10.2% | -0.0644 | 3 |
| 4 | PERMVIT | 0.3735 | 9.4% | -0.0370 | 19 |
| 5 | HARM_EV | 0.3089 | 7.7% | -0.1684 | 2 |
| 6 | P_CRASH2 | 0.3041 | 7.6% | -0.1490 | 1 |
| 7 | IMPACT1 | 0.1806 | 4.5% | -0.0331 | 5 |
| 8 | VSPD_LIM | 0.1714 | 4.3% | -0.0028 | 36 |
| 9 | PCRASH5 | 0.1311 | 3.3% | -0.0049 | 8 |
| 10 | MOD_YEAR | 0.1294 | 3.2% | -0.0088 | 38 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.220.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
