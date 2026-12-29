# Delivery Logistics Multi-Partner Exploratory Data Analysis

## Project Title
**Delivery Logistics – Multi-Partner Exploratory Data Analysis**

## Brief Problem Statement
This project analyses **25,000 delivery records** covering nine delivery partners and five operating regions. The objective is to understand shipment composition and explore how delivery outcomes, recorded costs and customer ratings vary across partners, package types, vehicles, delivery modes, regions and weather conditions.

The analysis was performed using Python and common data-analysis libraries, primarily Pandas, NumPy, Matplotlib and Seaborn. It includes data-quality checks, univariate analysis of categorical and numerical variables, bivariate comparisons, multivariate segment analysis, visualisations and selected statistical tests. The project focuses on describing patterns and associations in the supplied data; it does not claim that the observed relationships are causal.

## Summary of Findings
- The dataset contains **25,000 shipment records** and **15 source attributes**, covering **nine delivery partners**, **five regions**, six vehicle types and four delivery modes.
- No missing values or exact duplicate rows were detected in the supplied records.
- The `delivery_id` field is not a unique row identifier: **24,502 distinct IDs** occur across 25,000 rows, with repeated IDs present. Records were therefore not deduplicated solely on this field.
- **Xpressbees** is the most frequent delivery-partner category, accounting for approximately **11.3%** of the shipment records. This reflects shipment volume, not necessarily superior or inferior performance.
- Delivery outcomes and the separate `delayed` flag were examined across partners, package types, vehicles, delivery modes, regions and weather conditions. The two source fields were treated as distinct measures rather than assumed to be interchangeable.
- Recorded delivery cost and average customer ratings vary across operational categories. These are unadjusted group comparisons and may reflect differences in shipment mix and operating context.
- Partner-by-region and vehicle-by-weather comparisons show why single-variable averages can hide differences between operational segments.
- Chi-square tests were used to assess associations between selected categorical variables and delivery outcomes; Kruskal–Wallis tests were used to compare selected numerical distributions across partners. Statistical significance was interpreted alongside effect size and with no causal claims.
- The source fields `delivery_time_hours` and `expected_time_hours` are stored in timestamp-like formats that do not represent clearly interpretable hour quantities. They were not used to calculate delivery-time durations.
- Overall, the dataset supports a broad descriptive analysis of delivery operations, but repeated identifiers and unreliable time-field encoding should be considered when interpreting the results.

## Tools and Libraries
- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- SciPy (for selected statistical tests)

## Project Files
- `Delivery_Logistics.csv` — source dataset
- `Delivery_Logistics_EDA.ipynb` / `Delivery_Logistics_EDA_Updated.ipynb` — analysis notebooks
- `Delivery_Logistics_EDA_Presentation_Final.pdf` — final presentation of the analysis and findings

---
*All findings are based on the supplied dataset. They describe observed patterns and associations, not causal effects or independently verified performance claims.*
