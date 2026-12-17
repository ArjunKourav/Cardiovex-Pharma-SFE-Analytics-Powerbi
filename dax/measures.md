# DAX Measures & Calculation Reference

All business logic is centralized inside a dedicated **`_Measures`** display table (with a disconnected **`Call Reallocation %`** parameter table for What-If simulation).

> **Note:** `Annual Quota` and `Quota Attainment %` match the confirmed formulas from the model. Before finalizing publicly, verify the template expressions below against your active **Power BI Desktop** formula bars—especially `TREATAS` vs. `CROSSFILTER`, the decile cutoff inside `Low-Decile Freq %` / `Excess Low-Decile Calls`, exact column names in `Fact_Sales_Activity`, and the omnichannel/lift definitions.

---

## Model Tables Referenced

| Table | Role | Key Columns |
| :--- | :--- | :--- |
| `Fact_Sales_Activity` | Fact | `Activity_ID`, `Date_Key`, `HCP_ID`, `Rep_ID`, `Actual_Calls`, `Planned_Calls`, `NRx_Count`, `Revenue_INR`, `Digital_Emails_Opened` *(plus remaining columns such as `TRx_Count` / `Territory_ID` if present)* |
| `Rep Info` | Dimension | `Rep_ID`, `Rep_Name`, `Territory_ID`, `Monthly_Quota_INR`, `Tenure_Months` |
| `Doctor Details` | Dimension | `HCP_ID`, `Doctor_Name`, `Territory_ID`, `Specialty`, `Hospital_Tier`, `Potential_Decile`, `Baseline_Patient_Volume` |
| `City` | Dimension | `Territory_ID`, `City`, `State`, `Zone`, `Account_Load_Index` |
| `Calendar` | Dimension | `Date_Key`, `Month_Name`, `Month_Num`, `Quarter`, `Year`, `Launch_Phase` |
| `Call Reallocation %` | Disconnected Parameter | `Call Reallocation %` (column), `Call Reallocation % Value` (measure) |
| `_Measures` | Measure Container | Centralized folder for all KPIs, ratios, and simulation calculations |

---

## 1. Core Commercial & Launch KPIs (`1. Commercial Overview`)

### `Total Revenue`
*Display format: Currency (`₹`), `M` display units on KPI card → baseline **`₹272.55M`***
```dax
Total Revenue =
SUM('Fact_Sales_Activity'[Revenue_INR])
```

### `Annual Quota` *(Confirmed — Context-Safe Territory & Rep Fix)*
Passes `City[Territory_ID]` into `'Rep Info'[Territory_ID]` via `TREATAS` while `KEEPFILTERS` preserves row-level `Rep_Name` filtering on Page 2—avoiding bidirectional model relationships.
*(If your `.pbix` used `CROSSFILTER('Fact_Sales_Activity'[Rep_ID], 'Rep Info'[Rep_ID], Both)` instead of `TREATAS`, swap that filter argument to match.)*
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

### `Quota Attainment %` *(Confirmed)*
*Display format: Percentage (`0.00%`) → national baseline **`95.85%`***
```dax
Quota Attainment % =
DIVIDE([Total Revenue], [Annual Quota], 0)
```

### `Total TRx`
*Display format: Whole number, `K` display units on KPI card → baseline **`114K`***
*(Update `'Fact_Sales_Activity'[TRx_Count]` if the column is named differently in your file.)*
```dax
Total TRx =
SUM('Fact_Sales_Activity'[TRx_Count])
```

### `Total NRx`
*Display format: Whole number, `K` display units on KPI card → baseline **`34K`***
```dax
Total NRx =
SUM('Fact_Sales_Activity'[NRx_Count])
```

### `Planned Calls` & `Actual Calls`
*Display format: Whole number (`16.90K` displayed on Page 2)*
```dax
Planned Calls =
SUM('Fact_Sales_Activity'[Planned_Calls])

Actual Calls =
SUM('Fact_Sales_Activity'[Actual_Calls])
```

### `Frequency Attainment %`
*Display format: Percentage (`0.00%`) → baseline **`102.21%`***
```dax
Frequency Attainment % =
DIVIDE([Actual Calls], [Planned Calls], 0)
```

---

## 2. SFE Diagnostics & Decile Efficiency (`2. SFE & Decile Allocation`)

### `Top-Decile Freq %`
*Display format: Percentage (`0.00%`) → baseline **`54.93%`***
```dax
Top-Decile Freq % =
CALCULATE(
    [Frequency Attainment %],
    'Doctor Details'[Potential_Decile] >= 8
)
```

### `Low-Decile Freq %`
*Display format: Percentage (`0.00%`) → baseline **`246.57%`***
*(Verify in your `.pbix` whether this uses `<= 3` or `<= 4`—on the Page 2 combo chart, Deciles 1–3 average roughly `246%` actual-to-planned while Decile 4 sits lower.)*
```dax
Low-Decile Freq % =
CALCULATE(
    [Frequency Attainment %],
    'Doctor Details'[Potential_Decile] <= 3
)
```

### `Excess Low-Decile Calls`
*Display format: Whole number (`3.4K` displayed on Page 2)*
*(Confirm your exact decile threshold and whether negatives are floored to `0` at the HCP/rep grain using `SUMX`.)*
```dax
Excess Low-Decile Calls =
CALCULATE(
    MAX(0, [Actual Calls] - [Planned Calls]),
    'Doctor Details'[Potential_Decile] <= 4
)
```

### `NRx per Call`
*Display format: Decimal (`0.0` or `0.00`) → baseline **`2.0`** (`0.2` in Decile 1 → `4.5` in Decile 10)*
```dax
NRx per Call =
DIVIDE([Total NRx], [Actual Calls], 0)
```

---

## 3. Omnichannel Lift & What-If Simulator (`3. Omnichannel Lift & What-If Simulator`)

### What-If Parameter Table: `Call Reallocation %`
Created via **Modeling → New parameter → Numeric range** (`0%` to `50%`, `5%` step, default `50%`).
```dax
Call Reallocation % =
GENERATESERIES(0, 0.5, 0.05)

Call Reallocation % Value =
SELECTEDVALUE('Call Reallocation %'[Call Reallocation %], 0.5)
```

### `Field Only Avg NRx` *(Template — Verify Against `.pbix`)*
*Display format: Decimal (`0.00`) → baseline **`3.35`***
*(If omnichannel flags also check webinar/sample columns, include those conditions below.)*
```dax
Field Only Avg NRx =
CALCULATE(
    AVERAGE('Fact_Sales_Activity'[NRx_Count]),
    'Fact_Sales_Activity'[Digital_Emails_Opened] = 0
)
```

### `Omnichannel Avg NRx` *(Template — Verify Against `.pbix`)*
*Display format: Decimal (`0.00`) → baseline **`6.70`***
```dax
Omnichannel Avg NRx =
CALCULATE(
    AVERAGE('Fact_Sales_Activity'[NRx_Count]),
    'Fact_Sales_Activity'[Digital_Emails_Opened] > 0
)
```
> **Analytical Note (Mix Shift vs. True Lift):** Headline KPIs show a `2.00×` ratio (`3.35` vs. `6.70`), whereas individual deciles (1–10) exhibit a smaller `~1.2×–1.35×` lift across most deciles. Confirm whether the headline spread reflects **Simpson's Paradox** (higher digital outreach concentrated in top deciles) before presenting in stakeholder reviews.

### `Reallocated Calls`
*Display format: Whole number, `1` decimal `K` unit → **`1.7K`** at `50%` slider*
```dax
Reallocated Calls =
[Excess Low-Decile Calls] * [Call Reallocation % Value]
```

### `Projected Revenue Lift` *(Template — Verify Against `.pbix`)*
*Display format: Currency (`₹`), `M` display units → **`₹46.83M`** at `50%` slider*
*(Replace the incremental NRx/revenue logic below with the exact expression stored in your `.pbix`.)*
```dax
Projected Revenue Lift =
VAR AvgRevPerNRx = DIVIDE([Total Revenue], [Total NRx], 0)
VAR TopDecileNRxPerCall =
    CALCULATE([NRx per Call], 'Doctor Details'[Potential_Decile] >= 8)
VAR LowDecileNRxPerCall =
    CALCULATE([NRx per Call], 'Doctor Details'[Potential_Decile] <= 4)
RETURN
    [Reallocated Calls] * MAX(0, TopDecileNRxPerCall - LowDecileNRxPerCall) * AvgRevPerNRx
```

### `Simulated Total Revenue`
*Display format: Currency (`₹`), `M` display units → **`₹319.38M`** (`₹272.55M` + `₹46.83M`)*
```dax
Simulated Total Revenue =
[Total Revenue] + [Projected Revenue Lift]
```

---

## 4. Conditional Formatting Rules (Pages 1 & 2)

Applied to **Page 1 (`Territory Quota Attainment %` bars)** and **Page 2 (`Rep Workload & Quota Matrix` → `Quota %` font color)** using **Rules → Number**:

| Rule Range | Color | Hex Code | Meaning |
| :--- | :--- | :--- | :--- |
| `>= 0` and `< 0.90` | Red | `#EF4444` | Below target (Mumbai Metro, Delhi NCR) |
| `>= 0.90` and `< 1.00` | Amber | `#F59E0B` | Near target (Pune Urban, Kolkata, Bengaluru, Lucknow, Ahmedabad, Hyderabad) |
| `>= 1.00` and `<= 2` | Green | `#10B981` | Target achieved / exceeded (Bhubaneswar, Patna, Jaipur, Chennai) |
