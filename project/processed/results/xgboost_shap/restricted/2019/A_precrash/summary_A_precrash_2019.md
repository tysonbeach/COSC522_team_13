**SHAP for the tuned XGBoost**, restricted population, FARS 2019, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 200, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0008 (different platform or library build; see refit_check).

**Explained:** all 10,050 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.807; bias + SHAP equals the model's log-odds within 2.6e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.5849 | 22.8% | -0.0848 | 1 |
| 2 | AGE | 0.3935 | 15.3% | -0.0268 | 20 |
| 3 | BODY_TYP | 0.3711 | 14.4% | -0.0421 | 2 |
| 4 | VSPD_LIM | 0.1658 | 6.5% | -0.0098 | 23 |
| 5 | MOD_YEAR | 0.1642 | 6.4% | -0.0052 | 25 |
| 6 | PER_TYP | 0.1302 | 5.1% | +0.0008 | 21 |
| 7 | RELJCT2 | 0.1080 | 4.2% | -0.0044 | 6 |
| 8 | RUR_URB | 0.0944 | 3.7% | -0.0007 | 8 |
| 9 | TOW_VEH | 0.0820 | 3.2% | -0.0076 | 11 |
| 10 | SEAT_POS | 0.0797 | 3.1% | -0.0067 | 3 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.165.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
