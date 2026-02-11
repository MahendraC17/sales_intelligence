# Mini System Design - Pipeline Risk & Driver Intelligence System

## 1. Overview
This system operates as an **external revenue intelligence service** that integrates with the CRM via daily exports. It combines predictive modeling, driver analysis, structural monitoring, and explainable alerts to enable proactive intervention before a deal is lost.

### Core Purposes
1.  **Predict Win Probability:** Assess the likelihood of success for all open deals.
2.  **Diagnose Structural Drivers:** Identify and analyze structural reasons behind win-rate changes.

---

## 2️. Data Flow

### Step 1: Daily CRM Export
The system will ingest a daily snapshot of CRM data.
* **Input Data:**
    * `deal_id`, `created_date`, `deal_amount`, `sales_rep_id`
    * `industry`, `region`, `product_type`, `lead_source`
    * `outcome` (Closed deals only)
    * `closed_date` (Closed deals only)
* **Routing:**
    * **Open deals** → Sent to Scoring Engine.
    * **Closed deals** → Sent to Training Set & Structural Monitoring.

### Step 2: Feature Engineering
Raw data will be transformed into predictive features.
* **Core Features:**
    * `rep_historical_win_rate`
    * `log_deal_amount`
    * `industry`, `region`, `product_type`, `lead_source`
    * `SED flag` (Sales Execution Delay)
    * `deal_quality_index (DQI)`
* **Interaction Modeling:**
    * Creates terms like **`sed × lead_source`** to detect compound risk patterns.
    * *Insight:* "Partner deals with execution delay have structurally lower win probability."

### Step 3: Model Training (Historical Deals)
* **Target:** `is_won (1)` vs `is_lost (0)`
* **Model Type:** Logistic Regression.
* **Driver Analysis:**
    * **Strongest Positive Driver**: Rep historical win rate
    * **Strong Negative Drivers**:
        * Partner lead source
        * Pro product
        * North America region
        * Partner deals with execution delay
        * Certain seasonal months

### Step 4: Scoring Open Deals
For every open deal, The system will calculate:
`predicted_win_probability = model.predict_proba(features)`

#### Risk Buckets
| Win Probability | Risk Level | Action |
| :--- | :--- | :--- |
| **< 30%** | **High Risk** | Immediate Alert |
| **30–60%** | **Monitor** | Watch List |
| **> 60%** | **Healthy** | Standard Flow |

#### 🚨 Example High-Risk Deal Alert
```json
{
  "Deal_ID": "D00072",
  "Product": "Pro",
  "Lead_Source": "Partner",
  "Region": "North America",
  "SED_Flag": 1,
  "Win_Probability": "36.6%",
  "Risk_Bucket": "High Risk",
  "Risk_Reason": [
    "Partner deal delayed beyond expected cycle",
    "Complex product with execution delay",
    "Stacked negative drivers detected"
  ]
}
```

## 3️. Structural Monitoring (Rolling 3-Month)

The system will perform a rolling analysiis to detect structural shifts in pipeline health, rather than just individual deal risks.

### Additional Structural Indicators

In addition to win-rate shifts, the system will monitor:

* Average Deal Quality Index (DQI) by cohort
* Sales Execution Delay (SED) by cohort

This allows separation of:
- Pipeline quality degradation (DQI drop)
- Execution breakdown (SED increase)

* Minimum Volume Guard:
  Cohort alerts will only trigger if sample size exceeds a predefined threshold to avoid noise-driven false alarms.

### Logic
The system will compare the **Recent 3 Months** against the **Previous 3 Months** to identify trends.

**Formula:**
$$\Delta \text{Win Rate} = \text{Win Rate}_{\text{Recent 3M}} - \text{Win Rate}_{\text{Previous 3M}}$$

### Example Structural Insight
**Alert: Structural degradation detected**

* **Segment:** FinTech
* **Product:** Core
* **Metric:** Win Rate
* **Change:** `-5.7 p.p.` (Percentage Points)

> **Interpretation:** The model has detected a possible **product-market fit degradation** specifically within the "Core" product line for "FinTech" customers compared to the previous period.

---

## 4️. Run Cadence

| Component | Frequency | Description |
| :--- | :--- | :--- |
| **Data Ingestion** | **Daily** | Will fetch fresh exports |
| **Deal Scoring** | **Daily** | Will update win probability for all open deals. |
| **Alert Generation** | **Daily** | Will push high-risk alerts to the sales team. |
| **Structural Monitoring** | **Weekly** | aggregated analysis of segment performance. |
| **Model Retraining** | **Monthly** | Re-calibrates the driver model on closed deals. |

---

## 5️. Failure Cases & Limitations

While the system is robust, the following limitations apply:

* **Limited Stage Visibility**: Only `created_date` and `closed_date` are available; without intermediate stage timestamps, the system cannot pinpoint exactly where deals stall.

* **No Single-Feature Determinism**: Win/loss outcomes are not explained by any singular feature; risk patterns emerge from feature combinations, limiting simplistic “root cause” attribution.

* **Missing Activity Signals**: The absence of call, email, and meeting data prevents distinguishing poor execution from weak deal quality.

* **Unknown Real-Time Deal State**: Open deals lack current-stage indicators, so alerts rely on statistical risk rather than live pipeline health signals.

* **Rep History Feedback Loop**: Incorporating historical rep win rate improves prediction but partially blends opportunity quality with individual performance history.

## 6️. Strategic Outcome

This system will shift revenue reviews from reactive pipeline inspection to proactive risk mitigation, enabling CROs and RevOps to isolate structural degradation, enforce execution discipline, and intervene on high-risk, high-value deals before revenue loss materializes.
