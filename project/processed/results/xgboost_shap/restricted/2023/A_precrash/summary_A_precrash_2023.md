**SHAP for the tuned XGBoost**, restricted population, FARS 2023, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 200, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0005 (different platform or library build; see refit_check).

**Explained:** all 10,915 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.797; bias + SHAP equals the model's log-odds within 3.3e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.6064 | 24.2% | -0.0879 | 2 |
| 2 | AGE | 0.4058 | 16.2% | -0.0197 | 21 |
| 3 | BODY_TYP | 0.3580 | 14.3% | -0.0549 | 1 |
| 4 | PER_TYP | 0.1410 | 5.6% | +0.0018 | 16 |
| 5 | MOD_YEAR | 0.1362 | 5.4% | -0.0038 | 25 |
| 6 | VSPD_LIM | 0.1255 | 5.0% | -0.0015 | 23 |
| 7 | RELJCT2 | 0.1018 | 4.1% | -0.0087 | 5 |
| 8 | RUR_URB | 0.0979 | 3.9% | +0.0003 | 15 |
| 9 | TOW_VEH | 0.0759 | 3.0% | -0.0083 | 7 |
| 10 | HOUR | 0.0703 | 2.8% | -0.0049 | 4 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.240.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
