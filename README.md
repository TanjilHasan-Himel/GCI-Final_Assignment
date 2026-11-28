![SETU — Customer Behaviour, Retention and Revenue Growth. A student project by Tanjil Hasan.](assets/banners/setu/github-1200x400.png)

# SETU — Customer Behaviour, Retention & Revenue Growth

**A Business Proposal for Company A**

Tanjil Hasan · GCI World 2026 September · November 2026

SETU means **bridge** in Bengali: connecting customer needs with business decisions. This public portfolio presents the project's methods, aggregate findings and proposed retention pilot.

## The business decision

If a team can contact only 10% of customers, should it prioritize the people most likely to churn, or the revenue most exposed to churn?

The answer depends on the objective. Risk ranking reaches more future churners. Risk-times-revenue ranking captures more revenue exposure under the stated assumptions. Neither establishes who will respond to an intervention.

## From analysis to action

```mermaid
flowchart LR
    A["Private course data"] --> B["Validate and clean"]
    B --> C["Explore behaviour<br/>Test associations"]
    C --> D["Train-only preprocessing<br/>Compare seven models"]
    D --> E["Evaluate and explain<br/>Audit leakage risks"]
    E --> F["Compare targeting<br/>and financial scenarios"]
    F --> G["Human needs review<br/>Proposed controlled pilot"]
    classDef data fill:#edf4f8,stroke:#397dd7,color:#142b49;
    classDef model fill:#142b49,stroke:#142b49,color:#ffffff;
    classDef action fill:#078b88,stroke:#078b88,color:#ffffff;
    class A,B,C data;
    class D,E model;
    class F,G action;
```

## What the evidence shows

| Finding | Business implication | Qualification |
|---|---|---|
| Older-device group: +15.82 percentage points churn versus the youngest group | Test device and service diagnosis | Association, not a device-replacement effect |
| Low recent/historical usage: +12.55 percentage points versus stable use | Ask why engagement fell; test package fit | Causes are not identified |
| Risk ranking reaches 1,551 future churners in a 2,000-contact validation list | Suitable when churner coverage is the objective | Contact does not guarantee retention |
| Value ranking reaches 1,167 churners but captures 167,409 MU monthly exposure versus 80,747 MU for risk | Test value ranking for a contribution objective | Revenue exposure is not retained revenue |

**MU means unspecified monetary units.** Company A's country, currency and live churn rate are unverified. Market comparisons inform hypotheses; local churn rates and currencies are not transferred to the course sample.

## Model comparison

![Seven-model validation comparison. The small LightGBM advantage has not been independently confirmed.](assets/previews/model-comparison.png)

| Model | Validation ROC AUC | Top-10% precision |
|---|---:|---:|
| Dummy | 0.5000 | 47.90% |
| Logistic Regression | 0.6152 | 66.30% |
| Decision Tree | 0.6213 | 68.00% |
| Random Forest | 0.6732 | 76.15% |
| CatBoost | 0.6766 | 76.50% |
| XGBoost | 0.6830 | 77.55% |
| LightGBM | 0.6853 | 78.60% |

All models use consistent numeric predictors and the same training/validation split, with preprocessing fitted on training rows. Settings are moderate and fixed rather than exhaustively tuned. Dummy scores are tied, so its top-10% value reflects stable ordering rather than useful ranking.

The original **frozen XGBoost test** remains separate: ROC AUC **0.6731**, top-10% precision **76.9%**, lift **1.55**. The test has already been examined. New candidates and ablations are validation-only; no new independent test result is claimed.

Machine-readable aggregate results: [model-results.csv](findings/model-results.csv).

## Financial decision and proposed pilot

For an illustrative scenario treating 2,000 selected customers:

```text
Monthly churner revenue exposure   167,408.56 MU
Assumed incremental save rate     10%
Assumed additional duration       6 months
Assumed contribution margin       40%
Campaign cost                     12,000 MU

Scenario net contribution = 167,408.56 × 10% × 6 × 40% − 12,000
                          ≈ +28,178 MU
```

At assumed save rates of 5% and 20%, the corresponding scenario nets are approximately +8,089 and +68,356 MU. With zero effect, the campaign loses 12,000 MU. These are conditional scenarios, not realized profit, a verified forecast or a customer lifetime value estimate.

**Recommendation:** proceed conditionally with a controlled pilot after checking feature timing, eligibility, live baselines and costs. A planning example assigns 1,000 customers to contact and 1,000 to usual care, with a 7,000 MU budget. This differs from the 2,000-treated scenario and still requires a live-data power calculation. Measure day-60 churn, six-month incremental contribution and complaint guardrails by assigned group.

## Engineering and scientific practice

- Input validation, data lineage and source hashes.
- Disjoint customer splits and training-only preprocessing.
- Statistical effect sizes, uncertainty and multiple-comparison adjustment.
- Feature ablation, calibration, lift and native XGBoost TreeSHAP.
- Local experiment tracking, model versions/cards, persistence and batch checks.
- Implemented local checks separated from proposed production monitoring.

This is an analysis and consulting proposal. It has no deployed production service, verified live retention effect or confirmed feature timestamps. Repeated validation use and unknown sampling limit generalization.

## Public contents and privacy

This repository contains the portfolio narrative, an aggregate seven-row model-results table and reviewed visual assets. Original datasets, customer records, source column dictionaries, course documents, full notebooks, saved models, private backups and their history are not distributed here. Reproduction requires the authorized private analysis package and original course inputs.

See [methodology](METHODOLOGY.md), [references](REFERENCES.md) and [visual credits](assets/SOURCES.txt).

## AI assistance

ChatGPT/Codex substantially assisted research, coding, analysis, writing, visual design and review. Student understanding and final academic compliance remain the student's responsibility. No percentage of AI authorship has been measured and no AI chat URL has been invented.
