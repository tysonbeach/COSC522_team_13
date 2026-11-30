**SHAP for the tuned XGBoost**, full population, FARS 2022, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.1, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0000 (different platform or library build; see refit_check).

**Explained:** all 15,933 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.398; bias + SHAP equals the model's log-odds within 1.1e-05.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.8558 | 14.9% | -0.0501 | 3 |
| 2 | PERMVIT | 0.7869 | 13.7% | +0.2334 | 16 |
| 3 | HARM_EV | 0.6258 | 10.9% | -0.2984 | 1 |
| 4 | BODY_TYP | 0.4608 | 8.0% | -0.0633 | 4 |
| 5 | P_CRASH2 | 0.4073 | 7.1% | -0.2407 | 2 |
| 6 | AGE | 0.3943 | 6.9% | -0.0088 | 35 |
| 7 | PCRASH5 | 0.2591 | 4.5% | +0.0535 | 5 |
| 8 | IMPACT1 | 0.1874 | 3.3% | -0.0444 | 6 |
| 9 | VSPD_LIM | 0.1738 | 3.0% | -0.0183 | 37 |
| 10 | MOD_YEAR | 0.1456 | 2.5% | -0.0083 | 38 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.352.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
