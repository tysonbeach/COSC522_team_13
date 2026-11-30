**SHAP for the tuned XGBoost**, full population, FARS 2018, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0002 (different platform or library build; see refit_check).

**Explained:** all 14,077 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.423; bias + SHAP equals the model's log-odds within 1.2e-05.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | PERMVIT | 0.8147 | 13.8% | +0.2563 | 16 |
| 2 | REST_USE | 0.6000 | 10.1% | -0.0527 | 3 |
| 3 | EJECTION | 0.5252 | 8.9% | +0.0090 | 6 |
| 4 | HARM_EV | 0.5231 | 8.8% | -0.2987 | 1 |
| 5 | DEFORMED | 0.4090 | 6.9% | -0.1321 | 7 |
| 6 | EXTRICAT | 0.3952 | 6.7% | -0.0633 | 2 |
| 7 | AGE | 0.3830 | 6.5% | -0.0222 | 40 |
| 8 | BODY_TYP | 0.3086 | 5.2% | -0.0577 | 5 |
| 9 | AIR_BAG | 0.2000 | 3.4% | -0.0331 | 13 |
| 10 | P_CRASH2 | 0.1976 | 3.3% | -0.0834 | 4 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.509.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
