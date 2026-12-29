# Telco Customer Churn Prediction & Executive Dashboard

An end-to-end data analytics and machine learning project analyzing customer churn across **7,043 telecom customers**—combining **Python (Logistic Regression)**, **MS Excel**, and **Power BI** to identify high-risk customers and quantify monthly revenue at risk.

---

## Project Preview

### Power BI Executive Dashboard
![Power BI Dashboard](images/powerbi_dashboard.png)

### Excel Executive Summary
![Excel Executive Summary](images/excel_summary.png)

---

## Business Problem
Telecom companies lose significant recurring revenue when existing customers cancel their service. Rather than only looking at historical churn, this project aims to:
1. Identify the key drivers behind customer churn (contract type, tenure, payment method, and service type).
2. Predict each customer's probability of churning using machine learning.
3. Segment customers into actionable **Risk Tiers** and quantify **Monthly Revenue at Risk** for retention teams.

---

## Tech Stack
- **Python:** Pandas, NumPy, Scikit-Learn (`LogisticRegression`)
- **MS Excel:** Pivot Tables, Pivot Charts, Conditional Formatting, Connected Slicers
- **Power BI:** Power Query (Conditional Columns), DAX Measures, Interactive Visuals & Cross-Filtering

---

## Project Workflow

Raw Telco Dataset (CSV)
        │
        ▼
Phase 1: Python (Data Cleaning & ML)
  • Handled missing values & prepared features
  • Trained Logistic Regression model (Predicted_Churn & Churn_Probability)
  • Exported telco_churn_cleaned_with_ml.csv
        │
        ▼
Phase 2: MS Excel (Analytical Reporting)
  • Built 3-sheet workbook: Data | Pivots | Executive Summary
  • Added Risk Tier segmentation (High / Medium / Low)
  • Created 3 Pivot Tables, 3 Pivot Charts & connected Slicers
        │
        ▼
Phase 3: Power BI (Executive Dashboard)
  • Power Query: Created Risk Tier & Tenure Group columns
  • DAX: Total Customers, Churn Rate %, Revenue at Risk
  • Built KPI cards, Slicers & interactive 2×2 visual grid