**SHAP for the tuned XGBoost**, restricted population, FARS 2019, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0011 (different platform or library build; see refit_check).

**Explained:** all 10,050 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.808; bias + SHAP equals the model's log-odds within 1.2e-05.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | EXTRICAT | 0.4495 | 9.3% | -0.0430 | 3 |
| 2 | AGE | 0.4336 | 9.0% | -0.0347 | 38 |
| 3 | REST_USE | 0.3984 | 8.3% | -0.0720 | 7 |
| 4 | PERMVIT | 0.3822 | 7.9% | -0.0433 | 30 |
| 5 | HARM_EV | 0.3301 | 6.9% | -0.2032 | 2 |
| 6 | BODY_TYP | 0.3252 | 6.8% | -0.0484 | 4 |
| 7 | EJECTION | 0.2825 | 5.9% | -0.0591 | 8 |
| 8 | DEFORMED | 0.2824 | 5.9% | -0.1127 | 5 |
| 9 | AIR_BAG | 0.2731 | 5.7% | -0.0411 | 10 |
| 10 | P_CRASH2 | 0.1979 | 4.1% | -0.0602 | 1 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.403.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
