**SHAP for the tuned XGBoost**, restricted population, FARS 2016, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0003 (different platform or library build; see refit_check).

**Explained:** all 10,522 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.807; bias + SHAP equals the model's log-odds within 8.6e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | AGE | 0.4609 | 9.5% | -0.0367 | 37 |
| 2 | EXTRICAT | 0.4115 | 8.5% | -0.0477 | 6 |
| 3 | PERMVIT | 0.3864 | 8.0% | -0.0301 | 29 |
| 4 | REST_USE | 0.3665 | 7.6% | -0.0484 | 10 |
| 5 | EJECTION | 0.3547 | 7.3% | -0.0844 | 5 |
| 6 | BODY_TYP | 0.3364 | 7.0% | -0.0587 | 2 |
| 7 | DEFORMED | 0.3260 | 6.8% | -0.1152 | 4 |
| 8 | HARM_EV | 0.2893 | 6.0% | -0.1828 | 3 |
| 9 | IMPACT1 | 0.1941 | 4.0% | -0.0052 | 7 |
| 10 | AIR_BAG | 0.1616 | 3.3% | -0.0159 | 12 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.411.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
