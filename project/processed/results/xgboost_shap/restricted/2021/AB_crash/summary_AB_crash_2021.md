**SHAP for the tuned XGBoost**, restricted population, FARS 2021, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0003 (different platform or library build; see refit_check).

**Explained:** all 11,637 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.779; bias + SHAP equals the model's log-odds within 6.7e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.5634 | 13.9% | -0.0813 | 5 |
| 2 | BODY_TYP | 0.4115 | 10.2% | -0.0815 | 2 |
| 3 | AGE | 0.4057 | 10.0% | -0.0102 | 33 |
| 4 | PERMVIT | 0.3806 | 9.4% | -0.0666 | 16 |
| 5 | HARM_EV | 0.3647 | 9.0% | -0.1951 | 3 |
| 6 | P_CRASH2 | 0.2611 | 6.4% | -0.1438 | 1 |
| 7 | IMPACT1 | 0.1831 | 4.5% | -0.0614 | 4 |
| 8 | VSPD_LIM | 0.1680 | 4.1% | +0.0020 | 37 |
| 9 | PCRASH5 | 0.1671 | 4.1% | -0.0021 | 8 |
| 10 | MOD_YEAR | 0.1240 | 3.1% | -0.0102 | 38 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.328.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
