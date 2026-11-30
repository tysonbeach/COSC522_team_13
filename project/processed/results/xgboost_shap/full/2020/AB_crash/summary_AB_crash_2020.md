**SHAP for the tuned XGBoost**, full population, FARS 2020, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.1, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0006 (different platform or library build; see refit_check).

**Explained:** all 14,172 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.369; bias + SHAP equals the model's log-odds within 1.4e-05.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.8401 | 14.5% | -0.0535 | 3 |
| 2 | PERMVIT | 0.8355 | 14.4% | +0.3135 | 15 |
| 3 | HARM_EV | 0.5998 | 10.4% | -0.3409 | 2 |
| 4 | BODY_TYP | 0.4421 | 7.6% | -0.0674 | 4 |
| 5 | AGE | 0.3825 | 6.6% | +0.0142 | 35 |
| 6 | P_CRASH2 | 0.3782 | 6.5% | -0.1921 | 1 |
| 7 | PCRASH5 | 0.2927 | 5.1% | +0.0661 | 5 |
| 8 | IMPACT1 | 0.1951 | 3.4% | -0.0578 | 7 |
| 9 | VSPD_LIM | 0.1618 | 2.8% | -0.0140 | 37 |
| 10 | DR_DRINK | 0.1476 | 2.6% | +0.0192 | 31 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.317.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
