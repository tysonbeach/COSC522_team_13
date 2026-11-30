**SHAP for the tuned XGBoost**, full population, FARS 2023, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0004 (different platform or library build; see refit_check).

**Explained:** all 15,423 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.412; bias + SHAP equals the model's log-odds within 8.1e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | PERMVIT | 0.7580 | 13.1% | +0.2287 | 19 |
| 2 | REST_USE | 0.6471 | 11.2% | -0.0364 | 1 |
| 3 | EJECTION | 0.5341 | 9.2% | +0.0086 | 8 |
| 4 | HARM_EV | 0.4552 | 7.9% | -0.2294 | 2 |
| 5 | EXTRICAT | 0.3947 | 6.8% | -0.0555 | 4 |
| 6 | AGE | 0.3729 | 6.4% | -0.0241 | 40 |
| 7 | P_CRASH2 | 0.3130 | 5.4% | -0.1862 | 3 |
| 8 | DEFORMED | 0.2740 | 4.7% | -0.1206 | 12 |
| 9 | BODY_TYP | 0.2665 | 4.6% | -0.0500 | 6 |
| 10 | AIR_BAG | 0.2590 | 4.5% | -0.0528 | 11 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.463.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
