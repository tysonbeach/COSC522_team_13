**SHAP for the tuned XGBoost**, full population, FARS 2019, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0001 (different platform or library build; see refit_check).

**Explained:** all 14,049 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.424; bias + SHAP equals the model's log-odds within 9.5e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | PERMVIT | 0.7865 | 13.6% | +0.2272 | 16 |
| 2 | REST_USE | 0.5482 | 9.5% | -0.0345 | 2 |
| 3 | HARM_EV | 0.5350 | 9.3% | -0.3102 | 1 |
| 4 | EJECTION | 0.5135 | 8.9% | +0.0005 | 9 |
| 5 | EXTRICAT | 0.4241 | 7.4% | -0.0537 | 3 |
| 6 | AGE | 0.3817 | 6.6% | -0.0287 | 39 |
| 7 | DEFORMED | 0.3023 | 5.2% | -0.1203 | 8 |
| 8 | BODY_TYP | 0.2673 | 4.6% | -0.0458 | 6 |
| 9 | P_CRASH2 | 0.2438 | 4.2% | -0.1151 | 4 |
| 10 | AIR_BAG | 0.2318 | 4.0% | -0.0376 | 12 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.519.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
