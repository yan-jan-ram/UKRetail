![Status](https://img.shields.io/badge/Status-Complete-brightgreen)
![Built with](https://img.shields.io/badge/Built%20with-Power%20BI-yellow)
![ETL](https://img.shields.io/badge/ETL-Power%20Query-blue)
![Measures](https://img.shields.io/badge/Measures-DAX-purple)
![Dataset](https://img.shields.io/badge/Dataset-Online%20Retail%20II-orange)

# UK Online Retail Analysis — Sales, Customer & Product Performance

**Short summary:**  
An end-to-end Power BI project analysing UK-based online retail transactions to evaluate sales performance, purchasing behaviour, product trends, customer contribution and cancellation patterns.

Power Query was used for data cleaning and transformation, while Power BI handled data modelling, DAX calculations, time intelligence, dynamic parameters and interactive dashboards.

The project focuses on converting transactional data into actionable business insights through three analytical sections: Executive Dashboard, Detailed Analysis, and Insights & Recommendations.

---

## Business Objective

Help retail businesses and management teams understand:

- Overall sales and purchase performance.
- Monthly and quarterly sales trends.
- Product performance and sales contribution.
- Customer purchasing behaviour and repeat purchases.
- Cancellation patterns and revenue concentration.
- Geographic sales distribution.
- Weekday versus weekend purchasing behaviour.
- Peak purchasing periods and seasonal demand.

The analysis supports business decision-making such as:

- Identifying high-performing products and customers.
- Reducing cancellation-related losses.
- Optimising inventory for seasonal demand.
- Understanding customer purchasing patterns.
- Identifying products with high quantities but relatively low sales value.
- Improving customer retention and operational efficiency.

---

## Tech Stack

| Component | Usage |
|---|---|
| Power BI Desktop | Data modelling, dashboards and visualizations |
| Power Query | Data cleaning and transformation |
| DAX | Measures, KPIs, rankings and time intelligence |
| Power BI Field Parameters | Dynamic metric selection |
| Power BI Visualizations | Sales trends, customer analysis and geographical analysis |
| UCI Machine Learning Repository | Dataset source |
| GitHub | Documentation and project hosting |

---

## Dataset Overview

The project uses the **Online Retail II** dataset from the UCI Machine Learning Repository.

**Dataset Source:**  
[Online Retail II – UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online%2Bretail%2Bii)

The original dataset contains transactional records from a UK-based online retail business covering the period from December 2009 to December 2011.

### Primary fact table:

```text
online_retail_II
```

### Key attributes include:

| Category | Attributes |
|---|---|
| Transaction Information | Invoice, InvoiceDate, Invoice_Date |
| Product Information | StockCode, Description |
| Sales Information | Quantity, Price, Sales |
| Customer Information | Customer ID |
| Geographic Information | Country |
| Time Information | Invoice_Time, Time_Bucket, Time_Bucket_Priority |
| Transaction Classification | Order_Type |

### Dataset Characteristics

| Attribute | Details |
|---|---|
| Dataset | Online Retail II |
| Source | UCI Machine Learning Repository |
| Original Dataset Instances | 1,067,371 |
| Power BI Table Rows | 10,033,036 (as displayed in the project screenshot) |
| Period | December 2009 – December 2011 |
| Business Domain | Online Retail / E-commerce |
| Currency | British Pound (£) |

**Note:** The original UCI dataset reports 1,067,371 instances, while the Power BI table screenshot displays 10,033,036 rows. These figures are reported separately rather than treated as equivalent dataset counts.

---

## Data Preparation & Modelling

### Data Cleaning

Power Query within Power BI was used for data cleaning and transformation.

The preparation process included working with transactional records, product descriptions, invoice information, dates, quantities and sales-related attributes.

Additional analytical columns were created to support purchasing behaviour and time-based analysis.

### Data Model

The project uses a relational data model with a primary transaction table supported by dedicated dimension and calculation tables.

#### Primary fact table:

```text
online_retail_II
```

#### Supporting tables:

```text
Calendar_Table
DimDescription
Calculated_Measures
Dashboard Parameter
Top_Performer
```

#### Model View

![Data Model](Screenshots/DataModeling.png)

### Data Modelling Highlights

- Calendar table for date-based analysis.
- Product description dimension for product-level analysis.
- Dedicated calculated measures table for organizing DAX calculations.
- Separate field parameter table for dynamic metric selection.
- Top performer table for identifying the highest-performing product.

---

## Key Performance Indicators

The dashboard tracks the following KPIs:

| KPI | Description |
|---|---|
| Total Valid Sales | Total sales after excluding invalid transactions |
| Total Valid Quantity | Total quantity associated with valid purchases |
| Total Valid Purchases | Count of valid purchase transactions |
| Total Valid Customers | Number of distinct customers making valid purchases |
| Total Valid Products | Number of distinct valid products |
| Purchase Efficiency | Percentage of valid purchases relative to the relevant purchase base |
| Month-over-Month Growth | Percentage change in sales compared with the previous month |
| Quarter-over-Quarter Growth | Percentage change in sales compared with the previous quarter |
| Cancellation Concentration | Concentration of cancellations within the analysed transaction base |
| Three-Month Rolling Average | Moving average of sales over a three-month period |

---

## Key Insights & Findings

### 1. Overall Sales Performance

- Total valid sales reached approximately **£20.47M**.
- Total valid quantity stood at approximately **11M units**.
- Total valid purchases were approximately **1M**.
- The dashboard identified **5,942 valid customers**.
- Approximately **6K valid products** were represented.
- Purchase efficiency stood at **98.15%**.

### 2. Time-Based Analysis

- Valid sales increased by **3.2% Month-over-Month** in the selected reporting context.
- Valid sales increased by **19.2% Quarter-over-Quarter**.
- Monthly sales trends showed stronger performance towards the end of the year.
- November recorded a prominent sales peak.
- The three-month rolling average provides a smoother view of sales performance over time.

### 3. Product Performance

- Regency Cakestand 3 Tier emerged as the highest-performing product by valid sales, generating approximately **£0.33M**.
- White Hanging Heart T-Light Holder contributed approximately **£0.26M**.
- Assorted Colour Bird Ornament generated approximately **£0.13M**.
- The highest-volume product was identified as **WORLD WAR 2 GLIDERS ASSTD DESIGNS**.
- Product quantity does not always translate proportionately into sales value, highlighting opportunities for pricing and product-mix analysis.

### 4. Customer Behaviour

- The dashboard identified **Customer ID 17841** as the most repeated customer.
- The Top 5 Customers analysis highlights customer concentration in valid sales.
- The highest-contributing customer generated approximately **£580.99K** in valid sales.
- Customer contribution analysis helps identify high-value and repeat customers.

### 5. Cancellation Analysis

- Approximately **19K cancelled purchases** were identified.
- The cancellation concentration metric stood at **7.87%**.
- Regency Cakestand 3 Tier recorded the highest displayed cancellation count, with 341 cancelled purchases.
- Postage was another prominent cancellation-related product category in the displayed analysis.

### 6. Geographic & Purchasing Behaviour

- The dashboard provides country-wise valid sales distribution.
- Weekday purchases generated approximately **£18.66M**, representing **91.16%** of valid sales.
- Weekend purchases contributed approximately **£1.81M**, representing **8.84%**.
- Thursday at **2:41 PM** was identified as the peak purchasing period.

---

## Business Problems & Recommendations

The analysis highlights several business challenges and corresponding opportunities.

### 1. Reduce Cancellation-Related Losses

Identify products and transaction patterns with the highest cancellation volumes and investigate the underlying causes.

Prioritize corrective action on the most cancellation-prone products.

### 2. Prepare for Seasonal Demand

Monthly sales trends show stronger peaks towards the end of the year.

Increase inventory readiness and operational capacity ahead of historically high-demand periods.

### 3. Review High-Volume, Low-Value Products

Products with very high quantities but comparatively low sales value should be reviewed for:

- Pricing strategy.
- Product bundling.
- Product positioning.
- Inventory efficiency.

### 4. Strengthen Relationships with High-Value Customers

Monitor the business contribution and purchasing frequency of major customers.

Develop customer retention and personalized engagement strategies for high-value and repeat customers.

### 5. Prioritize Weekday Operations

With approximately 91% of valid sales occurring on weekdays, prioritize inventory availability, fulfilment capacity and operational resources around weekday demand.

---

## DAX Measures & Implementations

The project uses DAX extensively for sales calculations, time intelligence, customer analysis, product ranking and dynamic dashboard interactions.

### 1. Sales & Purchase Performance

Key measures developed:

- `Total_Valid_Sales`
- `Total_Valid_Purchases`
- `Total_Valid_Quantity`
- `Net_Sales`
- `Net_Purchases`
- `Net_Quantity`
- `Purchase Efficiency %`

These measures form the foundation of the dashboard's business KPIs and performance analysis.

### 2. Time Intelligence

Important measures:

- `MoM %` – Month-over-Month growth.
- `MoM Display` – Dynamic percentage display.
- `QoQ %` – Quarter-over-Quarter growth.
- `QoQ Display` – Dynamic percentage display.
- `3 Month Rolling Avg` – Moving average of sales.

These calculations support period comparisons, trend analysis and sales performance monitoring.

### 3. Most Repeated Customer

Uses `ADDCOLUMNS()`, `VALUES()`, `TOPN()` and `MAXX()` to dynamically identify the customer with the highest number of valid purchases.

**DAX Implementation:**

```DAX
Most Repeated Customer =
VAR tempTable =
    ADDCOLUMNS(
        VALUES(online_retail_II[Customer ID]),
        "Purchases", [Total_Valid_Purchases]
    )

VAR customer =
    TOPN(
        1,
        tempTable,
        [Purchases],
        DESC
    )

RETURN
    MAXX(
        customer,
        online_retail_II[Customer ID]
    )
```

### 4. Dynamic Top Performer Identification

Uses `TOPN()` and `ADDCOLUMNS()` to identify the product generating the highest valid sales.

**DAX Implementation:**

```DAX
Top_Performer =
TOPN(
    1,
    ADDCOLUMNS(
        VALUES(DimDescription[Description]),
        "Sales", [Total_Valid_Sales]
    ),
    [Sales],
    DESC
)
```

This calculated table dynamically identifies the highest-performing product based on valid sales contribution.

### 5. Dynamic Metric Selection – Field Parameters

Power BI Field Parameters allow users to switch between different analytical metrics without creating separate visualizations.

**Dashboard Parameter:**

```DAX
Dashboard Parameter = {
    ("Valid Sales", NAMEOF('Calculated_Measures'[Total_Valid_Sales]), 0),
    ("Valid Purchases", NAMEOF('Calculated_Measures'[Total_Valid_Purchases]), 1),
    ("Valid Quantity", NAMEOF('Calculated_Measures'[Total_Valid_Quantity]), 2)
}
```

This implementation provides interactive metric selection, allowing users to analyse sales, purchase volume and quantity through the same visual.

### 6. Product & Cancellation Analysis

Additional measures developed:

| Measure | Purpose |
|---|---|
| `Highest Volume Product` | Identifies the product with the highest quantity sold. |
| `Distinct_Stock_Codes` | Calculates the number of distinct stock codes. |
| `Cancellation Concentration` | Evaluates cancellation concentration. |
| `Top_5_Rank` | Supports product/customer ranking. |
| `Top_Performer %` | Evaluates top performer contribution. |

### 7. Peak Purchasing Behaviour

Measures developed:

- `Peak Purchase Day`
- `Peak Purchase Time`
- `Peak Day & Time Display`

These calculations identify the busiest purchasing periods and support operational planning.

This calculation evaluates product descriptions against total valid sales and returns the highest-performing product.

It enables dynamic identification of the top-performing product based on sales contribution.

---

## Key Dashboards / Screenshots

The Power BI report consists of three main analytical sections.

### 1. Executive Dashboard

![Executive Dashboard](Screenshots/ExecutiveDashboard.png)

#### Shows overall business performance:

- Top Performer Contribution
- Total Cancelled Purchases
- Total Valid Products
- Month-over-Month Sales Growth
- Quarter-over-Quarter Sales Growth
- Sales vs Quantity Analysis
- Valid Sales Trendline
- Three-Month Rolling Average
- Top 5 Products by Cancelled Purchases
- Top 5 Customers by Valid Sales

### 2. Detailed Analysis

![Detailed Analysis](Screenshots/DetailedAnalysis.png)

#### Focus areas:

- Total Valid Sales
- Total Valid Quantity
- Total Valid Purchases
- Total Valid Customers
- Purchase Efficiency
- Dynamic Metric Selection
- Time Bucket Analysis
- Country-wise Valid Sales
- Weekday vs Weekend Sales
- Monthly Sales Trends
- Top 5 Products by Valid Sales

### 3. Insights & Recommendations

![Insights & Recommendations](Screenshots/InsightsRecommendations.png)

#### Highlights:

- Peak Purchase Period
- Most Repeated Customer
- Weekday Sales Contribution
- Cancellation Concentration
- Highest Volume Product
- Key Business Problems
- Business Opportunities
- Actionable Recommendations
- CEO Takeaway

---

## Project Structure

```text
UK-Online-Retail-Analysis
│
├── README.md
│
├── data
│   └── online_retail_II.xlsx
│
├── powerbi
│   └── UK-Online-Retail-Dashboard.pbix
│
├── screenshots
│   ├── ExecutiveDashboard.png
│   ├── DetailedAnalysis.png
│   ├── InsightsRecommendations.png
│   └── DataModeling.png
│
└── docs
    └── project_notes.md
```

---

## Future Improvements

#### Possible extensions:

- Implement customer segmentation using RFM analysis.
- Develop customer cohort and retention analysis.
- Introduce sales forecasting for seasonal demand.
- Analyse customer lifetime value.
- Develop deeper cancellation pattern analysis.
- Implement dynamic drill-through pages for product and customer analysis.
- Explore product bundling and cross-selling opportunities.

---

#### Dataset Reference

Chen, D. (2012). Online Retail II [Dataset]. UCI Machine Learning Repository.

[UCI Online Retail II – Dataset Documentation](https://archive.ics.uci.edu/dataset/502/online%2Bretail%2Bii)

License: Creative Commons Attribution 4.0 International (CC BY 4.0).

---

#### Author

Janakiram Yandapalli

#### LinkedIn

www.linkedin.com/in/janaki-ram-yandapalli

#### GitHub

https://github.com/yan-jan-ram

