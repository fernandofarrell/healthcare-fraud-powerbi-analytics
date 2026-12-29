# Healthcare Provider Fraud Analytics (Power BI)

An end-to-end Business Intelligence project analyzing **558,211 Medicare inpatient and outpatient claims** totaling **$556.54M** to detect potential provider fraud, quantify financial exposure, and identify high-risk billing anomalies.

---

## Executive Summary
* **Total Reimbursed Claims:** $556.54M across 558K+ transactions
* **Total Fraud Exposure:** $295.68M (**53.13%** of total claim value)
* **Fraudulent Providers:** Only **9.35%** of total providers are flagged for potential fraud, yet they account for more than half of total reimbursed payouts.

---

## Dashboard Preview

### 1. Executive Overview
![Executive Overview](images/page1_executive_overview.jpg)
*Tracks overall financial exposure, monthly claim trends (Fraud vs. Non-Fraud), inpatient vs. outpatient split, and the top 10 high-risk providers.*

### 2. Provider Deep Dive
![Provider Deep Dive](images/page2_provider_deep_dive.jpg)
*Separates high-frequency billing anomalies from high-cost outliers using a scatter risk matrix against the **$997.01** industry average claim benchmark.*

### 3. Patient Profile
![Patient Profile](images/page3_patient_profile.jpg)
*Examines claim distribution across patient chronic condition counts (0–11) and highlights the top 10 states by fraud exposure.*

---

## Data Modeling & Technical Implementation

### Star Schema
![Star Schema](images/star_schema_model.jpg)

* **ETL (Power Query):** Appended raw Inpatient and Outpatient claim tables into a unified `Fact_Claims` table, standardized 11 chronic condition flags, and engineered `ClaimDuration`, `LengthOfStay`, and `TotalChronicConditions`.
* **Data Model:** Implemented a clean **Star Schema** (`Fact_Claims` connected via `1:*` single-direction relationships to `Dim_Provider`, `Dim_Beneficiary`, and a dedicated DAX `Dim_Date` table).
* **Key DAX Measures:**
  * `Fraud Exposure` & `% Fraud Exposure` using `CALCULATE` and `DIVIDE`
  * `MoM Claims Growth %` using Time Intelligence (`DATEADD`)
  * `Industry Avg Claim` dynamic benchmark using `ALL(Dim_Provider)`

---

## Key Insights & Business Recommendations
1. **Extreme Risk Concentration:** Inpatient claims drive the vast majority of financial exposure. Top outlier providers (e.g., `PRV52019` at **$6.0M** with an average claim of **$3,057.65**) bill over 3x the industry average.
2. **Targeted Audit Strategy:** Rather than random claim audits, risk teams should prioritize providers positioned above the $997.01 industry benchmark line or exhibiting extreme claim volumes (>2,000 claims).
3. **Geographic & Clinical Hotspots:** Fraud exposure is heavily concentrated in specific states—led by **State 5 ($28.6M)** and **State 10 ($23.7M)**—and peaks among patients with **4 to 6 chronic conditions**.

---

## Tools & Data Source
* **Tools:** Power BI Desktop, Power Query (M), DAX
* **Dataset:** [Healthcare Provider Fraud Detection Analysis (Kaggle)](https://www.kaggle.com/datasets/rohitrox/healthcare-provider-fraud-detection-analysis)
