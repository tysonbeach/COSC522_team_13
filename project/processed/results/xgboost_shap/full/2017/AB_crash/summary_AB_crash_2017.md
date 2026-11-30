**SHAP for the tuned XGBoost**, full population, FARS 2017, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.1, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0004 (different platform or library build; see refit_check).

**Explained:** all 14,582 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.415; bias + SHAP equals the model's log-odds within 1.1e-05.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | PERMVIT | 0.8818 | 15.7% | +0.2497 | 14 |
| 2 | REST_USE | 0.8148 | 14.5% | -0.0644 | 4 |
| 3 | HARM_EV | 0.5811 | 10.4% | -0.2962 | 1 |
| 4 | BODY_TYP | 0.4354 | 7.8% | -0.0507 | 3 |
| 5 | AGE | 0.4103 | 7.3% | -0.0148 | 34 |
| 6 | P_CRASH2 | 0.3583 | 6.4% | -0.1745 | 2 |
| 7 | PCRASH5 | 0.2328 | 4.2% | +0.0499 | 5 |
| 8 | IMPACT1 | 0.1944 | 3.5% | -0.0347 | 7 |
| 9 | VSPD_LIM | 0.1722 | 3.1% | -0.0130 | 37 |
| 10 | DR_DRINK | 0.1283 | 2.3% | +0.0120 | 27 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.361.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
