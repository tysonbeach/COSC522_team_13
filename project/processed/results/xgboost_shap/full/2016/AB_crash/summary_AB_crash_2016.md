**SHAP for the tuned XGBoost**, full population, FARS 2016, block AB_crash (38 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0002 (different platform or library build; see refit_check).

**Explained:** all 14,497 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.404; bias + SHAP equals the model's log-odds within 1.0e-05.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.7937 | 16.0% | -0.0296 | 3 |
| 2 | PERMVIT | 0.7797 | 15.8% | +0.2330 | 13 |
| 3 | HARM_EV | 0.6260 | 12.7% | -0.3304 | 2 |
| 4 | AGE | 0.3585 | 7.2% | -0.0114 | 32 |
| 5 | BODY_TYP | 0.3573 | 7.2% | -0.0423 | 5 |
| 6 | PCRASH5 | 0.3053 | 6.2% | +0.0449 | 4 |
| 7 | P_CRASH2 | 0.1942 | 3.9% | -0.0866 | 1 |
| 8 | IMPACT1 | 0.1563 | 3.2% | -0.0457 | 6 |
| 9 | VSPD_LIM | 0.1521 | 3.1% | -0.0181 | 36 |
| 10 | PER_TYP | 0.1299 | 2.6% | +0.0042 | 10 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.452.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
