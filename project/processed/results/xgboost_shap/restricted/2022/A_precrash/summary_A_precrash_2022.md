**SHAP for the tuned XGBoost**, restricted population, FARS 2022, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 200, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0005 (different platform or library build; see refit_check).

**Explained:** all 11,299 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.789; bias + SHAP equals the model's log-odds within 3.3e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.6116 | 23.7% | -0.0860 | 2 |
| 2 | BODY_TYP | 0.4175 | 16.1% | -0.0569 | 1 |
| 3 | AGE | 0.4006 | 15.5% | -0.0293 | 21 |
| 4 | PER_TYP | 0.1628 | 6.3% | +0.0063 | 14 |
| 5 | MOD_YEAR | 0.1529 | 5.9% | -0.0054 | 25 |
| 6 | VSPD_LIM | 0.1473 | 5.7% | -0.0002 | 24 |
| 7 | RELJCT2 | 0.1140 | 4.4% | -0.0080 | 6 |
| 8 | RUR_URB | 0.0844 | 3.3% | +0.0018 | 13 |
| 9 | TOW_VEH | 0.0727 | 2.8% | -0.0091 | 8 |
| 10 | HOUR | 0.0597 | 2.3% | -0.0052 | 4 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.266.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
