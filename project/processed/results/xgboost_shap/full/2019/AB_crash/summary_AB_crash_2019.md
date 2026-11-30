**SHAP for the tuned XGBoost**, full population, FARS 2019, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0002 (different platform or library build; see refit_check).

**Explained:** all 14,049 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.424; bias + SHAP equals the model's log-odds within 1.3e-05.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | PERMVIT | 0.7700 | 15.6% | +0.2178 | 12 |
| 2 | REST_USE | 0.7667 | 15.6% | -0.0446 | 3 |
| 3 | HARM_EV | 0.6408 | 13.0% | -0.3387 | 1 |
| 4 | AGE | 0.3718 | 7.5% | -0.0167 | 33 |
| 5 | BODY_TYP | 0.3562 | 7.2% | -0.0445 | 4 |
| 6 | P_CRASH2 | 0.2905 | 5.9% | -0.1502 | 2 |
| 7 | PCRASH5 | 0.2542 | 5.2% | +0.0498 | 5 |
| 8 | VSPD_LIM | 0.1729 | 3.5% | -0.0071 | 36 |
| 9 | IMPACT1 | 0.1449 | 2.9% | -0.0285 | 6 |
| 10 | MOD_YEAR | 0.1094 | 2.2% | -0.0073 | 38 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.376.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
