**SHAP for the tuned XGBoost**, full population, FARS 2023, block A_precrash (25 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0007 (different platform or library build; see refit_check).

**Explained:** all 15,423 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.409; bias + SHAP equals the model's log-odds within 5.0e-06.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | REST_USE | 0.9223 | 26.5% | -0.0184 | 1 |
| 2 | BODY_TYP | 0.4284 | 12.3% | -0.0372 | 2 |
| 3 | AGE | 0.3778 | 10.8% | -0.0191 | 22 |
| 4 | RELJCT2 | 0.2025 | 5.8% | -0.0174 | 5 |
| 5 | PER_TYP | 0.1942 | 5.6% | +0.0028 | 8 |
| 6 | MOD_YEAR | 0.1638 | 4.7% | +0.0021 | 25 |
| 7 | VSPD_LIM | 0.1578 | 4.5% | -0.0071 | 24 |
| 8 | VALIGN | 0.1350 | 3.9% | +0.0029 | 12 |
| 9 | HOUR | 0.1260 | 3.6% | -0.0062 | 4 |
| 10 | SEAT_POS | 0.1219 | 3.5% | -0.0081 | 3 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.306.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
