**SHAP for the tuned XGBoost**, restricted population, FARS 2021, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 200, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0020 (different platform or library build; see refit_check).

**Explained:** all 11,637 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.775; bias + SHAP equals the model's log-odds within 2.9e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.5983 | 23.3% | -0.0716 | 2 |
| 2 | BODY_TYP | 0.3981 | 15.5% | -0.0717 | 1 |
| 3 | AGE | 0.3834 | 14.9% | -0.0165 | 21 |
| 4 | MOD_YEAR | 0.1643 | 6.4% | -0.0073 | 24 |
| 5 | VSPD_LIM | 0.1274 | 5.0% | -0.0025 | 25 |
| 6 | PER_TYP | 0.1191 | 4.6% | +0.0026 | 15 |
| 7 | RELJCT2 | 0.1126 | 4.4% | -0.0038 | 6 |
| 8 | RUR_URB | 0.1035 | 4.0% | -0.0008 | 14 |
| 9 | SEAT_POS | 0.0904 | 3.5% | -0.0106 | 3 |
| 10 | TOW_VEH | 0.0710 | 2.8% | -0.0069 | 7 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.252.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
