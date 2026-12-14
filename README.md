# Electric-Vehicle-Population-Dashboard-using-Tableau

This project is an interactive Electric Vehicle Data Analysis dashboard created using Tableau to analyze electric vehicle population data and identify actionable insights related to electric range, vehicle types (BEV vs. PHEV), model years, geographic distribution by state, manufacturers, models, and CAFV eligibility.

## 🚗 Electric Vehicle Data Analysis – Tableau Project

### 📌 Project Overview

The **Electric Vehicle Data Analysis** dashboard is a Tableau data analytics project designed to analyze electric vehicle registration data and generate meaningful insights into EV adoption, powertrain mix, manufacturer dominance, and policy eligibility.

This dashboard provides an overview of average electric range, total vehicles, BEV and PHEV counts and shares, model year growth trends, state-level counts, top makes, CAFV eligibility breakdown, and top vehicle models using KPI cards, interactive filters, trend visuals, a choropleth map, a donut chart, and a breakdown table.

The main objective of this project is to transform raw electric vehicle dataset records into clear visual insights that help explore EV adoption trends, model popularity, and regional concentration.

### 🎯 Project Objectives

* Track headline KPIs including **Avg Electric Range (67.83 Miles)**, **Total Vehicles (1,50,413)**, **Total BEV Vehicles (1,16,745 / 77.6%)**, and **Total PHEV Vehicles (33,668 / 22.4%)**.
* Analyze historical adoption and model year volume from **2012 to 2024** against the **10.7K** average benchmark.
* Map vehicle distribution across U.S. states, highlighting concentration in **Washington (1,50,082)**.
* Compare vehicle counts and share across the **Top 10 Makes** led by **Tesla (68,939 / 52.70%)** and **Nissan (13,497 / 10.32%)**.
* Evaluate **CAFV Eligibility** across **CAFV Unknown (69,697 / 46.34%)**, **CAFV Eligible (62,887 / 41.81%)**, and **CAFV Not Eligible (17,829 / 11.85%)**.
* Inspect top individual models such as **Model Y (28,501 / 18.95%)**, **Model 3 (27,708 / 18.42%)**, and **Leaf (13,187 / 8.77%)**.

### 🛠️ Tools & Technologies Used

* Tableau Desktop / Tableau Public
* Interactive Filters (`(CAFV) Eligibility`, `EV Type`, `Model`, `State`) & `Top 10` Parameter/Filter
* KPI Cards, Area/Line Trend Chart, Choropleth Map, Donut Chart & Highlighted Table
* Data Cleaning and Data Analysis
* Data Visualization & Insight Generation

### 📊 Dashboard KPIs

The dashboard includes the following key performance indicators:

| KPI | Value |
| :--- | :--- |
| Avg Electric Range | 67.83 Miles |
| Total Vehicles | 1,50,413 |
| Total BEV Vehicles | 1,16,745 (77.6% of Total) |
| Total PHEV Vehicles | 33,668 (22.4% of Total) |

### 📈 Dashboard Visualizations

The dashboard contains six main visualizations plus four sidebar filters and a Top N control:

1. **Total Vehicles by Model Year**: Tracks vehicle volume from 2012 to 2024 with a dashed average reference line at **10.7K**.
2. **Total Vehicles by State**: Maps state-level counts across the U.S., with **1,50,082** in Washington and smaller counts across other states (plus `2 unknown`).
3. **Top 10 Total Vehicles by Make**: Ranks top manufacturers (including `Tesla`, `Nissan`, `Chevrolet`, `Ford`, `BMW`, `Kia`, `Toyota`, `Volkswagen`, `Volvo`, and `Jeep`) with a `Top 10` filter input.
4. **Total Vehicles by CAFV Eligibility**: Donut chart breaking down `CAFV Unknown`, `CAFV Eligible`, and `CAFV Not Eligible` vehicles.
5. **Total Vehicles by Model**: Ranked table showing `Model`, `Make`, `EV Type`, `Total Vehicles`, and `% of Total`.
6. **Interactive Filter Panel**: Filter by `(CAFV) Eligibility`, `EV Type`, `Model`, and `State`.

### 🔍 Key Insights

* **Total Fleet & Average Range**: The dataset covers **1,50,413** electric vehicles with an average electric range of **67.83 miles**.
* **BEV Dominance Over PHEV**: Battery Electric Vehicles (**1,16,745** or **77.6%**) outnumber Plug-in Hybrid Electric Vehicles (**33,668** or **22.4%**) by more than **3.4x**.
* **Surge After 2020**: Model year volume grew steadily from **1.6K** (2012) to **14.4K** (2018), dipped to **10.7K** (2019) and **11.3K** (2020), and then climbed sharply to **18.7K** (2021), **27.8K** (2022), and **37.1K** (2023), before dropping to **0.6K** in **2024** (likely partial/early data for that model year).
* **Heavy Washington Concentration**: **Washington** accounts for **1,50,082** vehicles (~**99.78%** of the **1,50,413** total), with minor out-of-state counts elsewhere (such as **92** in California, **33**, **20**,
