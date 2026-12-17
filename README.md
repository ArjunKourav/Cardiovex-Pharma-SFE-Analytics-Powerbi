# CardioVex Pharmaceutical SFE & Omnichannel Analytics

An end-to-end commercial analytics Power BI solution simulating the **FY 2026 launch of *CardioVex*** across **12 Indian territories, 36 field reps, and 600 healthcare professionals (HCPs)**. Built to diagnose Sales Force Effectiveness (SFE) misalignment, evaluate omnichannel lift, and simulate call-reallocation revenue impact using interactive What-If modeling.

---

## Dashboard Previews

### 1. Commercial Overview
Tracks national launch KPIs, monthly TRx/NRx trajectory, conditional territory quota attainment (`<90%` Red, `90%–100%` Amber, `≥100%` Green), and geographic revenue footprint.
![Commercial Overview](Assets/Page1_Commercial_Overview.png)

### 2. SFE & Decile Allocation
Diagnoses HCP call-frequency misalignment across potential deciles (1–10), diminishing returns on low-decile visits, planned vs. actual call curves, and individual rep workload/quota attainment.
![SFE & Decile Allocation](Assets/Page2_SFE_Diagnostics.png)

### 3. Omnichannel Lift & What-If Simulator
Compares field-only vs. omnichannel engagement by decile and models revenue upside from reallocating excess low-decile calls (Deciles 1–4) to high-potential doctors (Deciles 8–10).
![Omnichannel Lift & What-If Simulator](Assets/Page3_Omnichannel_Simulator.png)

### 4. Data Model Schema
Connects `Fact_Sales_Activity` with dimension tables alongside a dedicated `_Measures` container and disconnected `Call Reallocation %` What-If parameter.
![Data Model Schema](Assets/Data_Model_Schema.png)

---

## Business Problem & Objectives

Pharmaceutical launch teams frequently hit national call-volume targets while still missing territory quotas because rep effort clusters around accessible, lower-value doctors instead of high-decile prescribers. This dashboard answers three core commercial questions:

1. **Where are we winning or falling behind?** Identify revenue drivers, launch momentum, and underperforming territories relative to quota.
2. **Is field effort aligned with prescriber potential?** Quantify over-calling in low deciles (1–4), under-calling in top deciles (8–10), and rep-level workload balance.
3. **What is the revenue upside of fixing call allocation and adding digital touchpoints?** Simulate how shifting excess calls toward Deciles 8–10 closes the national quota gap.

---

## Headline Metrics (FY 2026 Baseline & 50% Reallocation Scenario)

| Page | Metric | Value |
| :--- | :--- | :--- |
| **Commercial Overview** | Total Revenue | `₹272.55M` |
| **Commercial Overview** | National Quota Attainment | `95.85%` (`4.15%` gap) |
| **Commercial Overview** | Total TRx / Total NRx | `114K` / `34K` |
| **Commercial Overview** | Frequency Attainment | `102.21%` |
| **SFE Diagnostics** | Actual Calls Completed | `16.90K` |
| **SFE Diagnostics** | Top-Decile (8–10) Frequency Attainment | `54.93%` |
| **SFE Diagnostics** | Low-Decile (1–4) Frequency Attainment | `246.57%` (`~3.4K` excess calls) |
| **SFE Diagnostics** | Overall NRx per Call | `2.0` (`0.2` in D1 → `4.5` in D10) |
| **What-If Simulator** | Field-Only vs. Omnichannel Avg NRx | `3.35` vs. `6.70` |
| **What-If Simulator** | Reallocated Calls (50% Cap) | `1.7K` |
| **What-If Simulator** | Projected Revenue Lift | `₹46.83M` |
| **What-If Simulator** | Simulated Total Revenue | `₹319.38M` |

---

## Key Analytical Insights

* **Severe Decile Misalignment:** While overall frequency attainment looks healthy at `102.21%`, low-decile HCPs (Deciles 1–4) receive **`246.57%`** of planned frequency (`~3.4K` excess calls), starving Deciles 8–10 at **`54.93%`** even though efficiency climbs steeply from **`0.2` NRx/call** (Decile 1) to **`4.5` NRx/call** (Decile 10).
* **Metro Quota Drag vs. Emerging-Market Beats:** High-potential metros carry steeper targets—**Mumbai Metro** (`84.82%–84.95%` rep attainment) and **Delhi NCR** (`85.72%–85.86%`) sit below `90%` (red band), while **Bhubaneswar**, **Patna**, **Jaipur**, and **Chennai** beat `100%` quota. Absolute revenue remains highest in **Hyderabad** and **Lucknow**.
* **Mix Shift vs. Within-Decile Lift (Simpson's Paradox):** Overall headline averages show a `2.00×` gap (`3.35` field-only vs. `6.70` omnichannel NRx), whereas individual deciles (1–10) show a smaller **`~1.2×–1.35×` lift** across most deciles—separating true channel lift from targeting mix.
* **Actionable Reallocation Upside:** Shifting **50%** of excess Decile 1–4 calls (`1.7K` calls) to Deciles 8–10 and layering digital touchpoints (email/webinars) into overloaded metros projects **`₹46.83M`** in incremental revenue (`₹319.38M` total), closing the **`4.15%`** national quota gap.

---

## Data Modeling & DAX Engineering

* **Context-Safe Territory & Rep Quota Measure:** Resolved a filter-context mismatch where territory-level visuals divided each city's revenue by the full national quota (since `City` did not directly filter `Rep Info` in single-direction mode) without enabling model-wide bidirectional relationships:

```dax
Annual Quota =
CALCULATE(
    SUMX(
        VALUES('Rep Info'[Rep_ID]),
        CALCULATE(MAX('Rep Info'[Monthly_Quota_INR])) * DISTINCTCOUNT('Calendar'[Date_Key])
    ),
    KEEPFILTERS(
        TREATAS(VALUES('City'[Territory_ID]), 'Rep Info'[Territory_ID])
    )
)
```

* **Dynamic What-If Parameter:** Disconnected numeric range parameter (`Call Reallocation %`, `0%`–`50%`, `5%` increments) wired to `Reallocated Calls`, `Projected Revenue Lift`, and `Simulated Total Revenue` for live executive scenario testing.
* **UI/UX Design:** Built on a `1280 × 720` consulting dark-navy grid (`#0F172A` canvas, `#1E293B` cards, `#334155` `1 px` borders, `8 px` rounded corners) with accessible semantic accents (`#06B6D4` cyan, `#F59E0B` amber, `#EF4444` red, `#10B981` green).

---

## Repository Structure

```text
cardiovex-pharma-sfe-analytics-powerbi/
├── Assets/
│   ├── Data_Model_Schema.png
│   ├── Page1_Commercial_Overview.png
│   ├── Page2_SFE_Diagnostics.png
│   └── Page3_Omnichannel_Simulator.png
├── DATA/
│   ├── Dim_Calendar.csv
│   ├── Dim_HCP.csv
│   ├── Dim_Rep.csv
│   ├── Dim_Territory.csv
│   └── Fact_Sales_Activity.csv
├── dax/
│   └── measures.md
├── CardioVex_SFE_Omnichannel_Analytics.pbix
└── README.md
```

---

## How to Run Locally

1. Install **Power BI Desktop**.
2. Download or clone this repository and open **`CardioVex_SFE_Omnichannel_Analytics.pbix`**.
3. *(If refreshing data)* Update source file paths under **`Transform data → Data source settings`** to point to your local **`DATA/`** folder.
4. Go to **`3. Omnichannel Lift & What-If Simulator`** and adjust the **`Call Reallocation %`** slider (`0%`–`50%`) to explore scenario outcomes.

---

## Author

**Arjun Kourav** — B.Tech Electrical Engineering, MANIT Bhopal  
*Simulated portfolio project built for Pharmaceutical Commercial Analytics, SFE, and DAA/BTSA consulting workflows.*
