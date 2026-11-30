**SHAP for the tuned XGBoost**, full population, FARS 2022, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0000 (different platform or library build; see refit_check).

**Explained:** all 15,933 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.389; bias + SHAP equals the model's log-odds within 9.8e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | PERMVIT | 0.7816 | 13.3% | +0.2522 | 17 |
| 2 | REST_USE | 0.6227 | 10.6% | -0.0378 | 1 |
| 3 | EJECTION | 0.5204 | 8.9% | +0.0078 | 7 |
| 4 | HARM_EV | 0.4895 | 8.3% | -0.2667 | 2 |
| 5 | AGE | 0.3735 | 6.4% | -0.0179 | 38 |
| 6 | EXTRICAT | 0.3714 | 6.3% | -0.0606 | 5 |
| 7 | BODY_TYP | 0.3116 | 5.3% | -0.0552 | 6 |
| 8 | AIR_BAG | 0.3108 | 5.3% | -0.0676 | 9 |
| 9 | DEFORMED | 0.2948 | 5.0% | -0.1346 | 10 |
| 10 | P_CRASH2 | 0.2539 | 4.3% | -0.1489 | 3 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.552.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
