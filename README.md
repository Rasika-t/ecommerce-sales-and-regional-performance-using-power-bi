# E-Commerce Sales & Regional Performance Dashboard (Power BI)

**Submitted by:** Rasika T

An interactive, two-page executive Power BI report analyzing e-commerce sales performance, monthly target achievement, product profitability, and state/city revenue and order trends.

---

## Business Objectives
- **Sales & Target Tracking:** Monitor **Total Sales Amount** (`$431.502K`), **Total Sales Target** (`$435.9K`), **Minimum Target by Category**, and monthly revenue trends over time.
- **Sub-Category Profitability:** Evaluate gross sales, net profit, quantity sold, and maximum profit margins across product sub-categories.
- **Regional Performance:** Identify top-performing states and cities by revenue and order count (including standardizing `"Kashmir"` to **Srinagar** for clean map geocoding) to guide regional inventory and marketing focus.

---

## Dashboard Preview

### Page 1: Executive Sales & Target Overview
![Executive Sales and Target Overview](images/dashboard-page-1.png)

### Page 2: Product & Regional Analysis
![Product and Regional Analysis](images/dashboard-page-2.png)

---

## Data Model & Preparation
- **Tables Used**
  - **List of Orders / orders details:** Order-level and transaction attributes (`Order ID`, `Order Date`, `CustomerName`, `State`, `City`, `Location`, `Country`, `Amount`, `Profit`, `Quantity`, `Category`, `Sub-Category`)
  - **Order Details:** Line-item transaction table containing calculated columns (`Category Type`, `Revenue per Order`, `Sales Category`) and core fields
  - **Sales target / Sales target by month:** Monthly category-level revenue targets (`Month of Order Date`, `Category`, `Target`)
  - **Calendar:** Custom DAX date table built with `CALENDARAUTO()` and `ADDCOLUMNS()` (`Year`, `Month Number`, `Month Name`, `Month-Year`, `Quarter`) linked to order dates for time-intelligence filtering
- **Data Cleaning & Modeling**
  - Cleaned and standardized date fields, geographic data categories (`State or Province`, `City`, `Country`), and column data types in Power Query and Table Tools
  - Standardized `"Kashmir"` to **Srinagar** and cleaned location strings so geographic mapping plots accurately in India
  - Connected `Calendar`, `List of Orders`, `Order Details`, and `Sales target` in a star-schema-style data model

---

## DAX Measures & Calculated Columns

### Key Measures
- **Profit Margin %** — Calculates overall net profit margin percentage across the active filter context:
  ```dax
  Profit Margin % = DIVIDE(SUM('Order Details'[Profit]), SUM('Order Details'[Amount]), 0)
  ```
- **Order Count** — Counts orders in `Order Details`:
  ```dax
  Order Count = DISTINCTCOUNT('Order Details'[Order ID])
  ```
- **Average Profit in Delhi** — Calculates average profit for orders placed in **Delhi** within the active filter context:
  ```dax
  Average Profit in Delhi =
  CALCULATE(
      AVERAGE('Order Details'[Profit]),
      'List of Orders'[City] = "Delhi"
  )
  ```
- **Year-to-Date (YTD) Sales** — Accumulates total sales from the beginning of the calendar year up to the selected date:
  ```dax
  YTD Sales =
  TOTALYTD(
      SUM('Order Details'[Amount]),
      'Calendar'[Date]
  )
  ```

### Calculated Columns (`Order Details`)
- **Category Type** — Combines `Category` and `Sub-Category` into a single descriptive label:
  ```dax
  Category Type = 'Order Details'[Category] & " - " & 'Order Details'[Sub-Category]
  ```
- **Revenue per Order** — Computes order-level revenue from `Amount` and `Quantity`:
  ```dax
  Revenue per Order = 'Order Details'[Amount] * 'Order Details'[Quantity]
  ```
- **Sales Category** — Categorizes order rows as `Above Average` or `Below Average` relative to average `Amount`:
  ```dax
  Sales Category =
  IF(
      'Order Details'[Amount] > AVERAGE('Order Details'[Amount]),
      "Above Average",
      "Below Average"
  )
  ```

---

## Report Pages & Visuals

### 1. Sales & Target Overview
- **KPI Cards & Multi-Row Card:** Displays **Total Sales Amount** (`$431.502K`), **Total Sales Target** (`$435.9K`), and **Minimum Target by Category** (`Clothing`, `Electronics`, `Furniture`).
- **Sales Target Achievement by Category:** Clustered column chart comparing actual sales against sales targets by category.
- **Monthly Sales Trend:** Line chart tracking monthly sales revenue across the year.
- **Max Profit Margin by Sub-Category:** Donut chart highlighting top profit margins across product sub-categories.
- **Sales Performance Matrix:** Matrix comparing actual sales versus targets across categories and months.

### 2. Product & Regional Analysis
- **KPI Cards:** Displays **Total Profit** (`24K`), **Quantity Sold** (`6K`), and **Profit Margin %** (`5.55%`).
- **Comparison of Profit and Quantity by Sub-Category:** Scatter chart comparing unit volume (`Sum of Quantity`) against net profit (`Sum of Profit`) across sub-categories.
- **Geographic & Regional Visuals:** Includes state-level sales, **Order Count Analysis by State** (funnel chart), **Sales Distribution by Sub-Category** (treemap), and **Total Sales By City** map visualization.
- **Interactive Navigation & Slicers:** Includes **Page Navigator** buttons (`Sales & Target Overview` and `Product and Regional Analysis`) and slicers for **Month-Year**, **Category**, and **State**.

---

## Key Insights
- **Profitability Drivers:** High-revenue sub-categories such as **Printers**, **Bookcases**, **Saree**, and **Phones** drive top-line sales, while items like **Tables** show negative profit margins and warrant pricing or discount review.
- **Regional Concentration:** **Madhya Pradesh** and **Maharashtra** lead state-level revenue, with cities such as **Indore**, **Mumbai**, and **Pune** generating strong regional sales.
- **Overall Margin:** Across all categories, the business records an overall profit margin of **5.55%** across **6K** units sold.

---

## Tools & Skills Demonstrated
- **Microsoft Power BI Desktop:** Data modeling, star-schema relationships, DAX calculated columns and measures, Page Navigator, conditional formatting, and executive dashboard layout.
- **Power Query:** Data cleaning, text standardization, geographic data cleanup, and transformation workflows.
