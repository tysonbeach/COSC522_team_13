**SHAP for the tuned XGBoost**, full population, FARS 2019, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0003 (different platform or library build; see refit_check).

**Explained:** all 14,049 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.420; bias + SHAP equals the model's log-odds within 6.2e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.8661 | 24.6% | -0.0185 | 1 |
| 2 | BODY_TYP | 0.4058 | 11.5% | -0.0403 | 3 |
| 3 | AGE | 0.3974 | 11.3% | -0.0222 | 22 |
| 4 | PER_TYP | 0.2163 | 6.1% | +0.0006 | 7 |
| 5 | VSPD_LIM | 0.1998 | 5.7% | -0.0056 | 24 |
| 6 | MOD_YEAR | 0.1828 | 5.2% | -0.0058 | 25 |
| 7 | RELJCT2 | 0.1825 | 5.2% | -0.0188 | 5 |
| 8 | VALIGN | 0.1477 | 4.2% | +0.0043 | 11 |
| 9 | HOUR | 0.1457 | 4.1% | -0.0068 | 4 |
| 10 | RUR_URB | 0.1130 | 3.2% | -0.0052 | 15 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.328.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
