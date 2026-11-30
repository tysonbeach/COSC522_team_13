**SHAP for the tuned XGBoost**, full population, FARS 2016, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0004 (different platform or library build; see refit_check).

**Explained:** all 14,497 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.404; bias + SHAP equals the model's log-odds within 1.3e-05.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | PERMVIT | 0.8119 | 14.0% | +0.2787 | 15 |
| 2 | EJECTION | 0.5687 | 9.8% | -0.0137 | 4 |
| 3 | REST_USE | 0.5507 | 9.5% | -0.0155 | 6 |
| 4 | HARM_EV | 0.5317 | 9.2% | -0.3040 | 1 |
| 5 | EXTRICAT | 0.3777 | 6.5% | -0.0510 | 5 |
| 6 | AGE | 0.3757 | 6.5% | -0.0225 | 37 |
| 7 | DEFORMED | 0.3473 | 6.0% | -0.0976 | 8 |
| 8 | BODY_TYP | 0.2890 | 5.0% | -0.0419 | 7 |
| 9 | PCRASH5 | 0.2018 | 3.5% | +0.0247 | 3 |
| 10 | P_CRASH2 | 0.1707 | 2.9% | -0.0691 | 2 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.553.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
