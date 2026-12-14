# Electric_Vehicle_Population-Dashboard-using-Tableau

This project is an interactive Electric Vehicle Population Analysis Dashboard created using Tableau to analyze registered Battery Electric Vehicles (BEVs) and Plug-in Hybrid Electric Vehicles (PHEVs) and uncover insights related to adoption growth, vehicle makes and models, electric range, Clean Alternative Fuel Vehicle (CAFV) eligibility, and geographic distribution.

## ⚡ Electric Vehicle Population Dashboard – Tableau Project

### 📌 Project Overview

The **Electric Vehicle Population Dashboard** is a Tableau data analytics project designed to analyze electric vehicle registration records and generate meaningful business and policy insights.

This dashboard provides an overview of total registered EVs, BEV vs. PHEV market split, year-over-year adoption trends by model year, leading manufacturers and models, average electric range, CAFV eligibility breakdown, and regional concentration across counties and cities using KPI cards, bar charts, line/area charts, donut/pie charts, and interactive maps.

The main objective of this project is to transform raw EV registration data into clear visual insights that help stakeholders evaluate clean mobility adoption, manufacturer dominance, battery range progression, and regional infrastructure demand.

### 🎯 Project Objectives

* Track overall EV adoption using core KPIs including **Total Vehicles**, **BEV vs. PHEV Count & Share**, and **Average Electric Range**.
* Analyze historical EV growth trends across **Model Years**.
* Identify the top-performing **Manufacturers (Makes)** and **Models** driving market share.
* Evaluate **Clean Alternative Fuel Vehicle (CAFV) Eligibility** status across the fleet.
* Map geographic concentration of registered EVs across **Counties**, **Cities**, and **Electric Utilities**.
* Compare battery electric range performance across vehicle types, makes, and model years.

### 🛠️ Tools & Technologies Used

* Tableau Desktop / Tableau Public
* Calculated Fields & Level of Detail (LOD) Expressions
* Interactive Filters, Parameters & Dashboard Actions
* KPI Cards, Bar Charts, Trend Lines, Donut Charts & Geospatial Maps
* Data Cleaning & Data Preparation
* Exploratory Data Analysis (EDA) & Data Visualization

### 📊 Dashboard KPIs

The dashboard tracks the following key performance indicators *(update values to match your dataset snapshot)*:

| KPI | Value |
| :--- | :--- |
| Total Registered EVs | `[e.g., 210,000+]` |
| Battery Electric Vehicles (BEV) | `[e.g., ~80% / Count]` |
| Plug-in Hybrid Electric Vehicles (PHEV) | `[e.g., ~20% / Count]` |
| Average Electric Range (Miles) | `[e.g., XX Miles]` |
| Top Make / Top County | `[e.g., Tesla / King County]` |

### 📈 Dashboard Visualizations

The dashboard includes the following core analytical views:

1. **EV Adoption Trend by Model Year**: Line/area chart tracking registration growth across vehicle model years.
2. **BEV vs. PHEV Distribution**: Donut/bar breakdown comparing Battery Electric Vehicles against Plug-in Hybrid Electric Vehicles.
3. **Top 10 EV Makes & Models**: Horizontal bar charts highlighting dominant brands (such as Tesla, Chevrolet, Nissan, Ford, Kia) and top models (Model Y, Model 3, Leaf, etc.).
4. **Geographic Distribution by County & City**: Filled/symbol map showing regional EV concentration across counties (such as King, Snohomish, Pierce) and cities.
5. **CAFV Eligibility Breakdown**: Visual distribution of Clean Alternative Fuel Vehicle eligibility categories.
6. **Electric Range Analysis**: Comparison of electric-only driving range across model years, vehicle types, and leading manufacturers.

### 🔍 Key Insights

* Battery Electric Vehicles (BEVs) account for the clear majority of the registered EV population compared to Plug-in Hybrid Electric Vehicles (PHEVs).
* EV registrations show strong exponential growth in recent model years, driven by wider model availability and consumer adoption.
* **Tesla** leads overall manufacturer market share by a wide margin, with **Model Y** and **Model 3** ranking as the most popular individual models.
* Adoption is heavily concentrated in major urban counties—led by **King County** and **Seattle**—highlighting strong correlation with charging infrastructure and population density.
* Newer model years include many vehicles marked as *"Eligibility unknown as battery range has not been researched"* in DOL records, reflecting updated EPA/reporting rules for newer EVs.
* Average reported electric range is substantially higher for BEVs than PHEVs, reflecting full-battery architecture versus hybrid powertrains.
* Regional electric utilities serving high-density metro areas bear the highest concentration of registered EVs, signaling targeted grid-planning priorities.

### 📂 Project Files

* `Electric_Vehicle_Population Dashboard.twbx` – Tableau Packaged Workbook containing the dataset, calculated fields, worksheets, and interactive dashboard.
* `Electric_Vehicle_Population_Data.csv` – Source dataset of registered Battery Electric Vehicles (BEVs) and Plug-in Hybrid Electric Vehicles (PHEVs).
* `Electric_Vehicle_Population Dashboard.png` – High-resolution screenshot of the completed Tableau dashboard.
* `README.md` – Project documentation covering overview, objectives, KPIs, visuals, insights, dataset schema, and usage instructions.

### 🗂️ Dataset Columns

The dataset (sourced from the Washington State Department of Licensing / Data.gov) contains the following columns:

| Column Name | Description |
| :--- | :--- |
| `VIN (1-10)` | First 10 characters of the Vehicle Identification Number (truncated for privacy) |
| `County` | County where the registered vehicle owner resides |
| `City` | City where the registered vehicle owner resides |
| `State` | U.S. state of registration (predominantly Washington - WA) |
| `Postal Code` | 5-digit ZIP code associated with the registered address |
| `Model Year` | Manufacturing model year of the vehicle decoded from the VIN |
| `Make` | Vehicle manufacturer/brand (e.g., Tesla, Nissan, Chevrolet, Ford) |
| `Model` | Specific vehicle model (e.g., Model Y, Model 3, Leaf, Bolt EV) |
| `Electric Vehicle Type` | Distinguishes Battery Electric Vehicle (BEV) vs. Plug-in Hybrid (PHEV) |
| `Clean Alternative Fuel Vehicle (CAFV) Eligibility` | Qualification status under clean alternative fuel vehicle guidelines |
| `Electric Range` | Maximum distance (in miles) the vehicle can travel purely on electric charge |
| `Base MSRP` | Manufacturer's Suggested Retail Price (where reported) |
| `Legislative District` | State legislative district associated with the vehicle owner's address |
| `DOL Vehicle ID` | Unique identification number assigned by the Department of Licensing |
| `Vehicle Location` | Geocoded point coordinates (longitude/latitude) for the postal code center |
| `Electric Utility` | Electric power retail service provider serving the vehicle's location |
| `2020 Census Tract` | 2020 U.S. Census tract identifier for geographic segmentation |

### 💡 Skills Demonstrated

* Data Cleaning and Data Transformation
* Exploratory Data Analysis (EDA)
* Calculated Fields & KPI Design in Tableau
* Geospatial Mapping & Regional Segmentation
* Interactive Dashboard Design & Action Filters
* Trend & Market Share Analysis
* Data Storytelling & Insight Generation

### 🚀 How to Use This Project

1. Download or clone this repository to your local machine.
2. Open the `.twbx` file in **Tableau Desktop** or **Tableau Public** (or view the published link / dashboard image).
3. Use the interactive filters (Make, Model Year, EV Type, County, CAFV Eligibility) to slice the visuals dynamically.
4. Hover over maps, trend lines, and bars to inspect detailed tooltips and exact vehicle counts.

### 🧑‍💻 Author

**Rupali Birajdar**  
Aspiring Data Analyst | Tableau | Power BI | Excel | SQL | Python
