**SHAP for the tuned XGBoost**, full population, FARS 2016, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0004 (different platform or library build; see refit_check).

**Explained:** all 14,497 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.401; bias + SHAP equals the model's log-odds within 5.5e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.8798 | 25.2% | +0.0146 | 1 |
| 2 | BODY_TYP | 0.4124 | 11.8% | -0.0553 | 2 |
| 3 | AGE | 0.3775 | 10.8% | -0.0143 | 22 |
| 4 | PER_TYP | 0.3046 | 8.7% | +0.0075 | 7 |
| 5 | RELJCT2 | 0.2059 | 5.9% | -0.0199 | 5 |
| 6 | MOD_YEAR | 0.1724 | 4.9% | -0.0030 | 25 |
| 7 | VSPD_LIM | 0.1681 | 4.8% | -0.0117 | 24 |
| 8 | HOUR | 0.1321 | 3.8% | -0.0040 | 4 |
| 9 | VALIGN | 0.1246 | 3.6% | +0.0012 | 13 |
| 10 | RUR_URB | 0.1050 | 3.0% | -0.0060 | 15 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.322.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
