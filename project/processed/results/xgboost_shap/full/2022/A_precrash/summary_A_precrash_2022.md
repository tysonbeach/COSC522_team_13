**SHAP for the tuned XGBoost**, full population, FARS 2022, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0007 (different platform or library build; see refit_check).

**Explained:** all 15,933 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.387; bias + SHAP equals the model's log-odds within 5.7e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.9321 | 26.1% | -0.0179 | 1 |
| 2 | BODY_TYP | 0.4445 | 12.5% | -0.0457 | 2 |
| 3 | AGE | 0.3847 | 10.8% | -0.0134 | 23 |
| 4 | PER_TYP | 0.2847 | 8.0% | +0.0021 | 6 |
| 5 | RELJCT2 | 0.2124 | 6.0% | -0.0270 | 5 |
| 6 | MOD_YEAR | 0.1752 | 4.9% | -0.0043 | 25 |
| 7 | VSPD_LIM | 0.1682 | 4.7% | -0.0146 | 24 |
| 8 | HOUR | 0.1363 | 3.8% | -0.0085 | 4 |
| 9 | VALIGN | 0.1317 | 3.7% | -0.0010 | 15 |
| 10 | RUR_URB | 0.0970 | 2.7% | -0.0049 | 18 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.265.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
