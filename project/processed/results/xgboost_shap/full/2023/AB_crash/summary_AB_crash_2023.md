**SHAP for the tuned XGBoost**, full population, FARS 2023, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.1, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0007 (different platform or library build; see refit_check).

**Explained:** all 15,423 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.421; bias + SHAP equals the model's log-odds within 1.6e-05.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.8515 | 15.1% | -0.0540 | 3 |
| 2 | PERMVIT | 0.7580 | 13.5% | +0.2206 | 15 |
| 3 | HARM_EV | 0.6045 | 10.7% | -0.2930 | 1 |
| 4 | BODY_TYP | 0.4390 | 7.8% | -0.0530 | 4 |
| 5 | P_CRASH2 | 0.4110 | 7.3% | -0.2325 | 2 |
| 6 | AGE | 0.4012 | 7.1% | -0.0181 | 35 |
| 7 | PCRASH5 | 0.2228 | 4.0% | +0.0596 | 5 |
| 8 | IMPACT1 | 0.2009 | 3.6% | -0.0751 | 6 |
| 9 | VSPD_LIM | 0.1768 | 3.1% | -0.0180 | 37 |
| 10 | SPEEDREL | 0.1264 | 2.2% | -0.0091 | 20 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.366.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
