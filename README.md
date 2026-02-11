## Summary & Approach
**The Problem:** Win rate is declining despite stable pipeline volume.

This project diagnoses where revenue is leaking and translates those findings into clear, operational actions. It delivers:

* **Cohort-level win-rate decomposition**
* **Two operational metrics** (DQI and SED)
* **An interpretable driver model**
* **Per-deal risk scoring** for open opportunities
* **Alert logic and structural monitoring framework**

All analysis is reproducible via the notebooks, and model artifacts are saved under `/artifacts` and `/model`.

---

## 1. Core Business Problem
**Problem Statement:**

Which segments and behaviors are driving the win-rate decline, and what actions should leadership take?

This is framed as a diagnostic system, not a leaderboard model. The goal is to isolate structural drivers and translate them into decisions.

---

## 2. Key Decisions This System Enables
* **Which cohorts caused the decline?**
    * (Industry × Region × Product decomposition in `04_driver_analysis_model.ipynb`)
* **Is this a quality issue or execution issue?**
    * (Diagnosed using DQI and SED in `03_custom_metrics.ipynb`)
* **Which open deals are at immediate risk?**
    * (Per-deal scoring + risk buckets in driver notebook)
* **Where should leadership intervene this month?**
    * (Structural monitoring logic defined in `sales_insight_and_alert_system.md`)

---

## 3. Repository Structure
```
skygeni-sales-intelligence/
│
├── notebooks/
│   ├── 01_problem_framing.ipynb
│   ├── 02_eda_insights.ipynb
│   ├── 03_custom_metrics.ipynb
│   └── 04_driver_analysis_model.ipynb
│
├── data/
│   └── raw/skygeni_sales_data.csv
│
├── artifacts/
│   └── driver_summary_top_20.csv 
│   └── example_deal_actions.csv 
│   └── model_coefficients.csv
│   └── model_features.csv
│
├── model/
│   ├── win_rate_model.joblib
│
├── mini system design/
│   ├── high_level_architecture_diagram.jpg
│   └── sales_insight_and_alert_system.md
│
├── requirements.txt
└── README.md
```
---

## 4. How to Run the Project

Follow these steps to set up the environment and reproduce the analysis.

**Install Dependencies**
Ensure you have Python 3.12+ installed. From the project root, run:

```
python -m pip install -r requirements.txt
```
**Run EDA and Insight Generation, Generate Custom Metrics (DQI & SED) and Train Driver Analysis Model and Export Artifacts**
```
python -m nbconvert --execute --to notebook --inplace notebooks/02_eda_insights.ipynb;
python -m nbconvert --execute --to notebook --inplace notebooks/03_custom_metrics.ipynb;
python -m nbconvert --execute --to notebook --inplace notebooks/04_driver_analysis_model.ipynb
```

## 5. Three Business Insights

| Insight | Problem | Evidence | Action | Impact |
| :--- | :--- | :--- | :--- | :--- |
| **1. Win Rate Decline Is Concentrated** | The drop is driven by a small number of Product × Region cohorts. | Cohort decomposition shows a few segments account for most of the total win-rate decline. | Review positioning, pricing, and enablement for those specific cohorts. | Focuses intervention where revenue impact is highest. |
| **2. Execution Delay Reduces Conversion** | Delayed deals convert at materially lower rates. | SED-positive deals underperform the baseline win rate and skew toward Closed Lost. | Introduce stage SLAs and trigger daily SED alerts for stalled deals. | Addresses execution discipline rather than pipeline volume. |
| **3. Pipeline Quality Shift (DQI)** | Average DQI declined before win-rate deterioration became visible. | Lower DQI cohorts show consistently weaker close rates. | Tighten qualification criteria and review lead sources contributing low-DQI deals. | Separates quality degradation from rep performance issues. |

---

## 6. Two Custom Metrics
### Metric 1 - Deal Quality Index (DQI)
**Purpose:** Measure intrinsic opportunity quality independent of execution speed.

**Built From:**
* Normalized deal size
* Rep historical performance
* Contextual cohort benchmarks

**Business Use:**
* Identify “High Value, Low Quality” deals early
* Detect pipeline degradation before it hits reported win-rate

*Output visualizations are available in `03_custom_metrics.ipynb`, with distribution and outcome comparison plots.*

---

### Metric 2 - Sales Execution Delay (SED)
**Purpose:** Measure execution discipline.

**Definition:**
* Percentage of deals exceeding expected duration.

**Business Use:**
* Detect stalled pipeline regions or products
* Trigger SLA-based alerts
* Diagnose whether decline is execution-driven rather than quality-driven

*Cohort-level SED breakdowns are included in `03_custom_metrics.ipynb`.*

---

## 7. Decision Engine
The primary diagnostic model is a Logistic Regression trained on historical closed deals.

**Why this model:**
* **Coefficients** directly show direction and strength of drivers
* **Easier executive interpretation**
* **Stable and reproducible**

**Outputs include:**
* Global driver coefficients
* Per-deal win probabilities
* Risk bucket classification
* Top contributing negative drivers per deal

*All model artifacts are saved under `/model/`.*

---

### Risk Buckets
| Win Probability | Risk Tier | Operational Action |
| :--- | :--- | :--- |
| < 30% | **High Risk** | Immediate leadership review |
| 30–60% | **Monitor** | Enforce SLA + validate next step |
| > 60% | **Healthy** | Continue standard motion |

*Example are saved in `artifacts/example_deal_actions.csv`.*

---

## 9. Failure Modes & Limitations
* **No intermediate stage timestamps** → SED uses total age proxy
* **No engagement data (calls/emails)** → Limits execution diagnosis
* **Rep win-rate feature** → blends skill with deal quality

*This system provides directional intelligence, not definitive attribution.*

---

## 10. Reflection
### Weakest Assumption
Timestamps and outcome labels are accurate and complete.

### What Breaks in Production
* **CRM schema changes**
* **Feature drift** after product launches
* **Imbalanced cohorts** triggering false alerts

### 30-Day Extension Plan
* **A/B test interventions** on high-risk deals
* **Add engagement signals** to improve DQI
* **Add drift detection** on feature distributions
---