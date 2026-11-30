**SHAP for the tuned XGBoost**, full population, FARS 2021, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0001 (different platform or library build; see refit_check).

**Explained:** all 16,149 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.390; bias + SHAP equals the model's log-odds within 1.3e-05.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | PERMVIT | 0.7928 | 13.6% | +0.2845 | 16 |
| 2 | REST_USE | 0.6297 | 10.8% | -0.0509 | 1 |
| 3 | EJECTION | 0.5250 | 9.0% | +0.0005 | 7 |
| 4 | HARM_EV | 0.4688 | 8.0% | -0.2438 | 2 |
| 5 | EXTRICAT | 0.4200 | 7.2% | -0.0689 | 5 |
| 6 | AGE | 0.3827 | 6.6% | -0.0041 | 38 |
| 7 | BODY_TYP | 0.3198 | 5.5% | -0.0717 | 6 |
| 8 | DEFORMED | 0.2957 | 5.1% | -0.1306 | 9 |
| 9 | AIR_BAG | 0.2387 | 4.1% | -0.0346 | 10 |
| 10 | P_CRASH2 | 0.2371 | 4.1% | -0.1327 | 3 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.530.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
