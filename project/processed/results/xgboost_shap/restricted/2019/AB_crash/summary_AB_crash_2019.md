**SHAP for the tuned XGBoost**, restricted population, FARS 2019, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0011 (different platform or library build; see refit_check).

**Explained:** all 10,050 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.809; bias + SHAP equals the model's log-odds within 8.1e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.5450 | 13.5% | -0.0952 | 4 |
| 2 | AGE | 0.4259 | 10.6% | -0.0210 | 32 |
| 3 | PERMVIT | 0.3917 | 9.7% | -0.0441 | 22 |
| 4 | HARM_EV | 0.3855 | 9.6% | -0.2197 | 3 |
| 5 | BODY_TYP | 0.3650 | 9.1% | -0.0468 | 2 |
| 6 | P_CRASH2 | 0.2603 | 6.5% | -0.1075 | 1 |
| 7 | VSPD_LIM | 0.1810 | 4.5% | -0.0064 | 35 |
| 8 | IMPACT1 | 0.1809 | 4.5% | -0.0217 | 5 |
| 9 | PCRASH5 | 0.1584 | 3.9% | +0.0105 | 8 |
| 10 | MOD_YEAR | 0.1215 | 3.0% | -0.0101 | 38 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.276.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
