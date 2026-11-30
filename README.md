# Sumber Jaya Car Dealership Sales Data Modeling & Interactive Dashboard

An end-to-end business intelligence and relational data modeling project built in **Microsoft Excel** to clean, analyze, and visualize **10,000 car sales transactions** (`19,979` total vehicles sold) for Sumber Jaya Car Dealership. The workbook integrates a multi-table Power Pivot Data Model, sensitivity modeling, and an executive dashboard with dynamic slicers.

## Tools & Technologies
* **Spreadsheet & BI Platform:** Microsoft Excel
* **Data Modeling:** Power Pivot, Relational Data Model (Star-Schema Relationships), Calculated Measures, `CUBEVALUE` Functions
* **Formulas & Analysis:** `XLOOKUP`, `SUMIFS`, `IF`/`AND`, `TRIM`/`PROPER`, Structured Excel Tables, Named Ranges, What-If Analysis (One-Variable Data Table & Goal Seek)
* **Visualization:** Pivot Tables, Pivot Charts, Conditional Formatting, Interactive Slicers

## Key Features & Findings
* **Multi-Table Relational Data Model:** Connected `Sales`, `Cars`, and `Customers` tables via active primary/foreign key relationships (`Car_ID` and `Customer_ID`) in Power Pivot to eliminate manual flat-file redundancy.
* **Automated Data Cleaning & Feature Engineering:** Standardized text fields (`TRIM`, `PROPER`), joined pricing attributes dynamically with `XLOOKUP`, and classified transactions into profit tiers (`High Profit` vs. `Low Profit`) and customer segments (`Premium` vs. `Regular`) using nested `IF`/`AND` logic.
* **KPI Extraction & Sensitivity Modeling:** Engineered custom Power Pivot measures (`Total Profit`, `Total Car Sold`) queried directly via `CUBEVALUE` functions, alongside One-Variable Data Tables and Goal Seek models to evaluate break-even unit volumes and pricing sensitivity.
* **Executive Interactive Dashboard:** Combined 4 chart types (Bar, Line, Doughnut, and Combination charts) linked to **Brand** and **Payment Method** slicers, revealing top-performing brands (Mercedes, Tesla, Nissan) and balanced payment adoption across Installment (33.95%), Cash (33.54%), and Credit (32.51%).

## Repository Structure
```text
├── Sumber_Jaya_Car_Sales_Analysis.xlsx   # Complete Excel workbook (Data Model, What-If, Charts & Dashboard)
├── screenshots/                          # Screenshots of Data Model, formulas, charts, and final dashboard
└── README.md
```

## Screenshots
### Interactive Executive Dashboard
![Interactive Dashboard](screenshots/10_interactive_sales_dashboard.png)

### Power Pivot Relational Data Model
![Power Pivot Data Model](screenshots/05_power_pivot_data_model.png)

### Brand Performance & Payment Distribution
![Units vs Profit Combo Chart](screenshots/09_units_vs_profit_combo_chart.png)
![Payment Method Breakdown](screenshots/08_payment_method_doughnut_chart.png)

## How to Explore
1. Download `Sumber_Jaya_Car_Sales_Analysis.xlsx` (6.9 MB).
2. Open the file in **Microsoft Excel (Desktop 2019 / 365)** and click **Enable Content** if prompted so Power Pivot and Cube Functions refresh properly.
3. Navigate to the **`Dashboard`** tab and click the **Brand** and **Payment Method** slicers on the right to filter KPIs and charts dynamically.
4. Inspect the **`What_if`** tab for pricing/volume sensitivity scenarios and **`Power Pivot → Manage Data Model`** to view table relationships and DAX measures.
