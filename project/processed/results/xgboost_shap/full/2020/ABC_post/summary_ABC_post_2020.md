**SHAP for the tuned XGBoost**, full population, FARS 2020, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0007 (different platform or library build; see refit_check).

**Explained:** all 14,172 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.362; bias + SHAP equals the model's log-odds within 9.5e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | PERMVIT | 0.8019 | 13.6% | +0.2824 | 16 |
| 2 | REST_USE | 0.6136 | 10.4% | -0.0462 | 1 |
| 3 | EJECTION | 0.5344 | 9.1% | -0.0029 | 7 |
| 4 | HARM_EV | 0.4740 | 8.1% | -0.2686 | 2 |
| 5 | EXTRICAT | 0.4130 | 7.0% | -0.0631 | 5 |
| 6 | AGE | 0.3522 | 6.0% | +0.0020 | 39 |
| 7 | DEFORMED | 0.3118 | 5.3% | -0.0958 | 10 |
| 8 | BODY_TYP | 0.2795 | 4.8% | -0.0539 | 6 |
| 9 | P_CRASH2 | 0.2679 | 4.6% | -0.1563 | 3 |
| 10 | PCRASH5 | 0.2153 | 3.7% | +0.0217 | 4 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.498.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
