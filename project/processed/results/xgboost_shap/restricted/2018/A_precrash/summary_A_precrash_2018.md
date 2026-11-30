**SHAP for the tuned XGBoost**, restricted population, FARS 2018, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 200, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0012 (different platform or library build; see refit_check).

**Explained:** all 10,152 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.796; bias + SHAP equals the model's log-odds within 3.1e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.5835 | 22.3% | -0.0593 | 2 |
| 2 | AGE | 0.3984 | 15.2% | -0.0366 | 21 |
| 3 | BODY_TYP | 0.3900 | 14.9% | -0.0719 | 1 |
| 4 | MOD_YEAR | 0.2042 | 7.8% | -0.0149 | 24 |
| 5 | VSPD_LIM | 0.1510 | 5.8% | -0.0105 | 25 |
| 6 | PER_TYP | 0.1336 | 5.1% | +0.0072 | 15 |
| 7 | RELJCT2 | 0.1095 | 4.2% | -0.0070 | 5 |
| 8 | RUR_URB | 0.0904 | 3.5% | +0.0008 | 12 |
| 9 | SEAT_POS | 0.0799 | 3.1% | +0.0020 | 3 |
| 10 | HOUR | 0.0666 | 2.5% | -0.0004 | 4 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.220.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
