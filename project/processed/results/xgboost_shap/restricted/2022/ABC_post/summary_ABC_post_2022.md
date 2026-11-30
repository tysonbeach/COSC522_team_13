**SHAP for the tuned XGBoost**, restricted population, FARS 2022, block ABC_post (44 features).

**Refit:** settings {"model__colsample_bytree": 0.8, "model__learning_rate": 0.05, "model__max_depth": 6, "model__n_estimators": 500, "model__subsample": 0.8}; differs from the saved holdout AP by -0.0004 (different platform or library build; see refit_check).

**Explained:** all 11,299 holdout occupants (exact TreeSHAP from XGBoost). Bias (base log-odds) -0.794; bias + SHAP equals the model's log-odds within 1.0e-05.

| Rank | Field | Mean abs SHAP | Share | Mean SHAP | Gain rank |
|---|---|---|---|---|---|
| 1 | AGE | 0.4277 | 8.9% | -0.0341 | 37 |
| 2 | EXTRICAT | 0.4207 | 8.8% | -0.0549 | 2 |
| 3 | REST_USE | 0.4125 | 8.6% | -0.0742 | 9 |
| 4 | BODY_TYP | 0.3810 | 7.9% | -0.0702 | 4 |
| 5 | PERMVIT | 0.3738 | 7.8% | -0.0337 | 32 |
| 6 | EJECTION | 0.3292 | 6.8% | -0.0627 | 5 |
| 7 | AIR_BAG | 0.3222 | 6.7% | -0.0467 | 7 |
| 8 | DEFORMED | 0.2697 | 5.6% | -0.1080 | 8 |
| 9 | HARM_EV | 0.2591 | 5.4% | -0.1480 | 3 |
| 10 | P_CRASH2 | 0.2323 | 4.8% | -0.1114 | 1 |

**Spearman correlation of field rankings, SHAP vs gain:** 0.413.

Field SHAP sums the field's one-hot and missing-indicator columns. Units are log-odds of a fatal outcome. Associations within FARS fatal crashes, not causal effects; related fields can share credit.
