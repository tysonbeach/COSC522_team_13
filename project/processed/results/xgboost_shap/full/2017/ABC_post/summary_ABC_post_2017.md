**SHAP for the tuned XGBoost**, full population, FARS 2017, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.1, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0001 (different platform or library build; see refit_check).

**Explained:** all 14,582 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.417; bias + SHAP equals the model's log-odds within 1.1e-05.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | PERMVIT | 0.9181 | 13.7% | +0.3002 | 20 |
| 2 | EJECTION | 0.5862 | 8.8% | -0.0060 | 9 |
| 3 | REST_USE | 0.5807 | 8.7% | -0.0473 | 3 |
| 4 | HARM_EV | 0.5236 | 7.8% | -0.2898 | 1 |
| 5 | AGE | 0.4399 | 6.6% | -0.0284 | 40 |
| 6 | EXTRICAT | 0.4187 | 6.3% | -0.0728 | 5 |
| 7 | DEFORMED | 0.3991 | 6.0% | -0.1307 | 8 |
| 8 | BODY_TYP | 0.3431 | 5.1% | -0.0675 | 4 |
| 9 | P_CRASH2 | 0.2700 | 4.0% | -0.1230 | 2 |
| 10 | PCRASH5 | 0.1971 | 2.9% | +0.0200 | 6 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.441.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
