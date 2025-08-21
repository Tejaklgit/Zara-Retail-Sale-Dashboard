# Retail Sales Performance Dashboard

## Project Overview

This project analyzes Zara's retail sales data to generate insights
using Python for preprocessing and Power BI for visualization.\
It demonstrates end-to-end data handling, from cleaning raw datasets to
building a professional interactive dashboard.

------------------------------------------------------------------------

## 1. Python Preprocessing (`ZaraPY.ipynb`)

-   **Loading Dataset:** Read the Zara dataset (`zara.csv`) using
    pandas.
-   **Data Cleaning:**
    -   Removed unwanted columns (`url`, `terms`, `section`, etc.)
    -   Handled missing values if any.
    -   Standardized column names (e.g., `Product ID`,
        `Product Category`, `Sales Volume`, `Price`).
-   **Feature Engineering:**
    -   Added `Product Category` mapping (e.g., Jacket, Jeans, Shirt,
        T-shirt, Sneakers, Boots, Cardigan, Sweater, Loafer).
    -   Created `Total Sales Value` = `Sales Volume × Price`.
-   **Exported Clean Data:** Saved the processed data for Power BI.

------------------------------------------------------------------------

## 2. Power BI Visualization (`Zara Sales Dashboard.pbix`)

### KPIs Created

-   **Total Sales Value** → `SUM(Sales Volume × Price)`\
-   **Total Orders** → `COUNT(Product ID)`\
-   **Average Order Value (AOV)** → `Total Sales ÷ Orders`\
-   **Total Products Sold** → `SUM(Sales Volume)`

### Visuals Used

1.  **Sales by Product Category** → Bar Chart
    -   Axis: Product Category\
    -   Values: Total Sales Value
2.  **Sales by Promotion** → Donut Chart
    -   Legend: Promotion (Yes/No)\
    -   Values: Total Sales Value
3.  **Seasonal vs Non-Seasonal Sales** → Stacked Column Chart
    -   Axis: Seasonal (Yes/No)\
    -   Values: Total Sales Value
4.  **Gauge Chart for Sales Target**
    -   KPI: Total Sales\
    -   Target: 125% of Current Sales

------------------------------------------------------------------------

## 3. Files Included

-   `zara.csv` → Raw Dataset\
-   `ZaraPY.ipynb` → Python Preprocessing File\
-   `Zara Sales Dashboard.pbix` → Power BI Dashboard\
-   `README.md` → Documentation File

------------------------------------------------------------------------

## Author

**Teja Koppisetty**
