**SHAP for the tuned XGBoost**, restricted population, FARS 2018, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0022 (different platform or library build; see refit_check).

**Explained:** all 10,152 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.798; bias + SHAP equals the model's log-odds within 9.5e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.5591 | 13.9% | -0.0731 | 5 |
| 2 | AGE | 0.4310 | 10.7% | -0.0296 | 33 |
| 3 | BODY_TYP | 0.3887 | 9.7% | -0.0754 | 3 |
| 4 | PERMVIT | 0.3855 | 9.6% | -0.0352 | 23 |
| 5 | HARM_EV | 0.3400 | 8.5% | -0.1692 | 2 |
| 6 | P_CRASH2 | 0.2560 | 6.4% | -0.1172 | 1 |
| 7 | IMPACT1 | 0.2030 | 5.1% | -0.0302 | 4 |
| 8 | VSPD_LIM | 0.1776 | 4.4% | -0.0171 | 36 |
| 9 | MOD_YEAR | 0.1613 | 4.0% | -0.0165 | 38 |
| 10 | PCRASH5 | 0.1608 | 4.0% | +0.0032 | 8 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.229.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
