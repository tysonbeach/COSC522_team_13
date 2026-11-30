**SHAP for the tuned XGBoost**, full population, FARS 2018, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0000 (different platform or library build; see refit_check).

**Explained:** all 14,077 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.425; bias + SHAP equals the model's log-odds within 7.2e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | PERMVIT | 0.8002 | 16.2% | +0.2568 | 11 |
| 2 | REST_USE | 0.7842 | 15.9% | -0.0417 | 3 |
| 3 | HARM_EV | 0.6311 | 12.8% | -0.3200 | 1 |
| 4 | BODY_TYP | 0.3901 | 7.9% | -0.0498 | 4 |
| 5 | AGE | 0.3656 | 7.4% | -0.0059 | 34 |
| 6 | P_CRASH2 | 0.2557 | 5.2% | -0.1152 | 2 |
| 7 | PCRASH5 | 0.2485 | 5.0% | +0.0319 | 5 |
| 8 | VSPD_LIM | 0.1709 | 3.5% | -0.0118 | 37 |
| 9 | IMPACT1 | 0.1676 | 3.4% | -0.0510 | 7 |
| 10 | MOD_YEAR | 0.1252 | 2.5% | -0.0039 | 38 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.422.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
