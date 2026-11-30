**SHAP for the tuned XGBoost**, full population, FARS 2021, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by +0.0007 (different platform or library build; see refit_check).

**Explained:** all 16,149 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.386; bias + SHAP equals the model's log-odds within 4.1e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.8835 | 24.9% | -0.0225 | 1 |
| 2 | BODY_TYP | 0.4402 | 12.4% | -0.0411 | 2 |
| 3 | AGE | 0.3725 | 10.5% | -0.0010 | 22 |
| 4 | PER_TYP | 0.2321 | 6.5% | +0.0073 | 6 |
| 5 | RELJCT2 | 0.2018 | 5.7% | -0.0191 | 5 |
| 6 | MOD_YEAR | 0.1890 | 5.3% | -0.0008 | 25 |
| 7 | VSPD_LIM | 0.1658 | 4.7% | -0.0051 | 24 |
| 8 | VALIGN | 0.1402 | 4.0% | +0.0069 | 14 |
| 9 | HOUR | 0.1392 | 3.9% | -0.0036 | 4 |
| 10 | RUR_URB | 0.1125 | 3.2% | +0.0031 | 18 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.299.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
