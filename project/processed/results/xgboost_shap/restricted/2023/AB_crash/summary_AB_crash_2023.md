**SHAP for the tuned XGBoost**, restricted population, FARS 2023, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0019 (different platform or library build; see refit_check).

**Explained:** all 10,915 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.799; bias + SHAP equals the model's log-odds within 1.1e-05.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.5744 | 14.7% | -0.0978 | 4 |
| 2 | AGE | 0.4340 | 11.1% | -0.0066 | 30 |
| 3 | PERMVIT | 0.3763 | 9.6% | -0.0484 | 22 |
| 4 | BODY_TYP | 0.3468 | 8.9% | -0.0571 | 3 |
| 5 | P_CRASH2 | 0.3129 | 8.0% | -0.1632 | 1 |
| 6 | HARM_EV | 0.3058 | 7.8% | -0.1441 | 2 |
| 7 | IMPACT1 | 0.1630 | 4.2% | -0.0269 | 5 |
| 8 | VSPD_LIM | 0.1588 | 4.1% | -0.0070 | 37 |
| 9 | PCRASH5 | 0.1223 | 3.1% | +0.0039 | 8 |
| 10 | MOD_YEAR | 0.1057 | 2.7% | -0.0081 | 38 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.295.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
