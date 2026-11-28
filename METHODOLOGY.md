# Methodology and limits

This document summarizes the private analysis without distributing customer data or the course data dictionary.

1. **Validate inputs:** check schema, numeric types, missingness, duplicate rows and unique matching customer identifiers. Join the two original tables by identifier rather than row order. Record hashes and lineage.
2. **Clean conservatively:** apply fixed row-wise rules for clear invalid values and unsafe denominators. Investigate outliers rather than delete them to improve scores. Retain ambiguous billing adjustments with documented limits.
3. **Separate learning and evaluation:** use a seeded stratified 60/20/20 training/validation/test split with disjoint customers. Learn medians and scaling only from training rows. A random split does not establish future performance or rule out related-household dependence.
4. **Study behaviour:** training-only exploratory graphs and group comparisons cover device lifecycle, engagement, service experience, pricing and tenure. Report effect sizes and pointwise confidence intervals; apply Holm correction to seven exploratory comparisons. Associations are not intervention effects.
5. **Compare models:** preserve the original baseline settings and frozen XGBoost benchmark. Add a shallow tree, Random Forest, LightGBM and CatBoost on a consistent feature set. New candidates use validation only. Three-fold training-only cross-validation checks fixed XGBoost settings; no exhaustive hyperparameter search is claimed.
6. **Audit reliance:** remove missing-value flags and ambiguous change features in validation-only ablations. Calculate native TreeSHAP contributions for a stratified validation subset and check additive log-odds. Correlated-feature reliance is not causal attribution. Field availability timestamps remain unverified.
7. **Compare decisions:** evaluate random, risk-only and risk-times-revenue policies at fixed contact budgets. Use validation for the new policy comparison. Further analyses on the previously examined test set remain exploratory.
8. **Estimate contribution:** keep response, duration, margin and cost assumptions explicit. Test sensitivity. Distinguish revenue exposure, hypothetical retained revenue and net contribution. No verified customer lifetime value or realized treatment effect is available.
9. **Check local engineering:** persist and reload models, compare predictions, repeat batch scoring in separate processes, reject missing columns and duplicate identifiers, and retain model cards. These local checks do not constitute production deployment.
10. **Propose a pilot:** randomize eligible shortlisted customers to contact or usual care. Determine the efficacy sample size from a live baseline and minimum useful effect. Analyze by assignment and evaluate both financial benefit and customer harm.

## What has and has not been tested

The private Version 3 analysis ran 33 code cells in a fresh kernel in a relocated Windows folder. Local model persistence, batch parity, source hashes and financial arithmetic were checked. This public repository does not include the private inputs needed to reproduce those tests.

Clean dependency installation, another operating system, production feature timing, later-time generalization, live response effects and operational monitoring remain untested. The LightGBM validation advantage is small and independently unconfirmed. No production API or cloud deployment is claimed.
