Here's the complete raw README markdown code — copy everything below:

```markdown
# 📊 Global Supply Chain Analytics Dashboard

An end-to-end Business Intelligence project focused on analyzing global supply chain performance, delivery efficiency, profitability leakage, product intelligence, and predictive forecasting using **Python, MySQL, SQL, Power BI, and Jupyter Notebook**.

---

# 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Business Problem](#-business-problem)
- [Project Objectives](#-project-objectives)
- [Tools & Technologies](#️-tools--technologies)
- [Project Structure](#-project-structure)
- [Dataset Information](#-dataset-information)
- [Data Cleaning & Preprocessing](#-data-cleaning--preprocessing)
- [SQL Analysis](#-sql-analysis)
- [Dashboard Pages](#-dashboard-pages)
- [Forecasting & Predictive Analytics](#-forecasting--predictive-analytics)
- [Key Business Insights](#-key-business-insights)
- [Business Impact](#-business-impact)
- [Strategic Recommendations](#-strategic-recommendations)
- [Dashboard Preview](#-dashboard-preview)
- [How to Use](#-how-to-use)
- [Author](#-author)

---

# 🚀 Project Overview

This project analyzes global supply chain transactional data to uncover:

- Delivery performance inefficiencies
- Profitability leakage caused by delays
- Loss-making order patterns
- Product demand and efficiency trends
- Regional and channel-level performance
- Seasonal demand fluctuations

The dashboard was designed to move beyond basic revenue reporting and help businesses understand:

> Where operational inefficiencies are silently eroding profitability.

The complete workflow includes:

- Data Cleaning using Python
- SQL-based business analysis in MySQL
- Data modeling in Power BI
- Interactive dashboard creation across 4 analytical pages
- Predictive forecasting using Python and Jupyter Notebook
- Business insight generation and strategic recommendations

---

# 🎯 Business Problem

Global supply chains generate massive volumes of operational and transactional data every day.

High order volume does not always mean:

- reliable delivery performance
- strong profit margins
- operational efficiency
- sustainable business growth

This project was built to solve questions such as:

- Why are more than half of all orders being delivered late?
- Which shipping modes are failing operationally?
- How much profit is being lost due to delivery delays?
- Which products are generating loss-making orders despite high demand?
- Which regions have the weakest profitability efficiency?
- How can future demand and operational pressure be forecasted proactively?

---

# 📌 Project Objectives

- Analyze delivery performance across regions and shipping modes
- Identify operational bottlenecks causing delivery delays
- Quantify profit leakage caused by operational inefficiencies
- Detect loss-making orders and their root categories
- Evaluate product-level revenue, demand, and profitability
- Identify high-risk geographic markets
- Build an interactive executive intelligence dashboard
- Forecast future demand and delivery risk using predictive analytics
- Generate actionable strategic recommendations

---

# 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning, preprocessing & forecasting |
| Jupyter Notebook | Predictive analytics & exploratory analysis |
| SQL | Data analysis & business querying |
| MySQL | Database management & transformation |
| Power BI | Dashboard development & visualization |
| DAX | KPI calculations & dynamic business measures |
| Power Query | Data transformation & schema mapping |

---

# 📂 Project Structure

```bash
Global-Supply-Chain-Analytics/
│
├── Dashboard/
│   └── Supply_Chain_Analytics_Dashboard.pbix
│
├── Dataset/
│   ├── DataCoSupplyChainDataset.xlsx
│   └── final_supply_chain_analytics.xlsx
│
├── Images/
│   ├── business_overview_dashboard.png
│   ├── delivery_performance_dashboard.png
│   ├── profit_cost_analysis_dashboard.png
│   └── product_insights_dashboard.png
│
├── Notebooks/
│   └── Supply_Chain_Forecasting.ipynb
│
├── Report/
│   └── Global_Supply_Chain_Analytics_Report.pdf
│
├── Sql/
│   └── Sql_Queries.sql
│
└── README.md
```

---

# 📊 Dataset Information

The dataset contains global supply chain transactional and operational data spanning 2015–2018.

### Dataset Includes

| Category | Description |
|---|---|
| Orders | 173K transactional records across all years |
| Products | 118 unique products across multiple categories |
| Shipping Modes | First Class, Same Day, Second Class, Standard Class |
| Regions | Global — Africa, Asia, Europe, Americas |
| Customers | Consumer, Corporate, Home Office segments |
| Dates | Multi-year monthly trend data for forecasting |
| Delay Metrics | Delay duration and delay bucket classification |
| Financials | Revenue, cost, profit, and margin per order |

---

# 🧹 Data Cleaning & Preprocessing

The raw supply chain data was cleaned and validated before dashboard development and forecasting.

### Cleaning Steps Performed

- Removed duplicate order records
- Handled and validated missing values across critical fields
- Standardized delivery status into On-Time and Delayed classifications
- Engineered delay buckets: On-Time, 1-Day Delay, 2–3 Days Delay, 4+ Days Delay
- Verified revenue, cost, and profit calculations for consistency
- Derived profit margin % per order
- Flagged loss-making orders for analysis
- Prepared monthly time-series data for forecasting models

Python libraries such as **Pandas** and **NumPy** were used for preprocessing.

---

# 🧠 SQL Analysis

Analytical SQL queries were written in MySQL to compute business KPIs and generate insights.

### SQL Analysis Included

- Revenue and profit trend analysis
- Late delivery rate calculation by region and shipping mode
- Delayed vs on-time order comparison by month
- Loss-making order identification by category and product
- Profit by delay level analysis
- Product-level revenue and profitability ranking
- Customer segment contribution analysis
- Regional revenue and margin analysis
- Monthly growth and order volume trends

---

# 📈 Dashboard Pages

---

## 1️⃣ Executive Overview

This page provides a high-level business performance summary across revenue, profit, orders, customer segments, and product categories.

### KPIs Included

- Total Revenue → **35M**
- Total Profit → **3.81M**
- Total Orders → **173K**
- Average Order Value → **203.83**
- Late Delivery % → **57.29**
- Profit Margin % → **10.81%**

### Visuals Included

- Profit and Revenue Trend by Month
- Categories by Revenue
- Revenue and Profit by Customer Segment
- Total Revenue by Order Region (Map)

### Key Insight

Consumer customers generated the highest revenue at **18.3M**. Fishing was the top-performing category at **6.6M**. Monthly revenue remained stable before declining in Q4 periods.

---

## 2️⃣ Delivery Performance

This page focuses on operational delivery efficiency across shipping modes and regions.

### KPIs Included

- Total Orders → **173K**
- Total Delayed Orders → **99K**
- Average Delay → **0.54**
- On-Time Delivery % → **42.71%**
- Late Delivery % → **57.29%**

### Visuals Included

- Delivery Risk Across High-Volume Product Categories
- Late Delivery % by Shipping Mode and Region (Heatmap)
- Delayed vs On-Time Orders by Month

### Key Insights

| Insight | Value |
|---|---|
| Late Delivery Rate | 57.29% — majority of orders fail on-time delivery |
| First Class Delay Rate | 100% across every region |
| Highest Delay Region | Central Africa — 60.15% |
| Monthly Pattern | Delayed orders exceeded on-time every single month |

### Business Insight

First Class shipping — the premium delivery option — recorded a **100% late delivery rate** across all regions. This represents a complete operational failure in the highest-priority shipping tier.

---

## 3️⃣ Profit & Cost Analysis

This page measures the financial impact of delivery inefficiencies and identifies loss-making operational areas.

### KPIs Included

- Total Profit → **3.81M**
- Profit Margin % → **10.81%**
- Avg Profit per Order → **22.03**
- Loss-Making Orders → **32K**
- Profit Lost Due to Delays → **2.06M**

### Visuals Included

- Profit by Delay Level
- Sales vs Profit by Category (Scatter)
- Loss-Making Orders by Category
- Revenue vs Margin % by Region

### Key Insights

- On-time orders generated **1.75M** profit — each delay level reduced this significantly
- Orders delayed 4+ days generated only **0.14M** profit — a **92% profitability collapse**
- **2.06M** in profit was lost directly due to delivery delays
- **Cleats** generated the most loss-making orders at **4.4K**
- **Oceania** recorded the lowest regional margin at **10.70%**

### Business Insight

Delivery delay is not just an operational problem — it is a **financial problem**. Every additional day of delay measurably reduces profitability, with severe delays nearly eliminating financial contribution entirely.

---

## 4️⃣ Product Insights

This page analyzes product-level demand, revenue performance, profitability, and operational risk exposure.

### KPIs Included

- Total Products → **118**
- Total Product Orders → **173K**
- Avg Revenue per Product → **0.30M**
- Avg Profit per Product → **32.26K**
- Product Delay Rate % → **57.29%**

### Visuals Included

- Total Revenue by Product
- Product Revenue vs Profitability Analysis (Scatter)
- Total Product Orders by Month
- Loss-Making Orders by Product

### Key Insights

| Insight | Value |
|---|---|
| Top Revenue Product | Field & Stream Sportsman — **6.6M** |
| Most Loss-Making Product | Perfect Fitness Perfect R — **4.4K** loss orders |
| Q4 Demand Decline | Orders dropped from **11.1K → 7.2K** (Oct–Dec) |
| Revenue vs Margin | High-revenue products ≠ high-margin products |

### Business Insight

Product demand declined sharply by **34%** during Q4. Several of the highest-demand products were simultaneously the largest contributors to loss-making orders — indicating that volume growth without margin management creates compounding financial risk.

---

# 🔮 Forecasting & Predictive Analytics

A separate forecasting layer was developed using **Python** and **Jupyter Notebook** to extend the analysis beyond historical reporting.

### Forecasting Focus Areas

- Revenue forecasting across product categories
- Demand forecasting for inventory planning
- Delivery risk forecasting by region and shipping mode
- Operational pressure prediction during seasonal peaks

### Predictive Insights

- Seasonal demand decline during Q4 was consistently predicted
- Future delivery risk aligned closely with historical bottleneck regions
- High-demand periods in Q1–Q2 showed increased predicted operational pressure
- Several product categories demonstrated stable long-term demand outside Q4

---

# 📌 Key Business Insights

## 1️⃣ Delivery Failure is the Primary Profitability Driver

Over **57%** of all orders arrived late. First Class shipping failed **100%** of the time across every region. Delivery delays caused **2.06M** in direct profit leakage.

---

## 2️⃣ On-Time Delivery = Profitability

On-time orders generated **1.75M** in profit. Orders delayed by 4+ days generated only **0.14M** — a 92% reduction. Operational efficiency is a direct financial metric, not just a service metric.

---

## 3️⃣ High Revenue ≠ High Profitability

Several high-revenue products and categories operated below average margin efficiency. Revenue growth without margin management creates financial risk, not business value.

---

## 4️⃣ Q4 Demand Collapse Requires Proactive Planning

Product orders dropped from **11.1K in January to 7.2K in December** — a 34% seasonal decline. Without forecasting-driven planning, this creates inventory imbalance and operational waste.

---

## 5️⃣ Loss-Making Orders Exist Inside High-Demand Products

Perfect Fitness Perfect R generated **4.4K loss-making orders** despite being the second-highest revenue product. High sales volume can mask deep profitability problems at the product level.

---

# 💼 Business Impact

The dashboard enables businesses to:

✅ Identify delivery bottlenecks before they compound financially  
✅ Quantify the exact profit cost of operational failures  
✅ Detect loss-making products hidden behind strong revenue figures  
✅ Optimize shipping allocation toward reliable delivery modes  
✅ Reduce geographic dependency on high-risk logistics regions  
✅ Forecast demand and operational pressure proactively  
✅ Focus on profitable growth rather than revenue volume alone  

---

# 📌 Strategic Recommendations

## Reduce Delivery Delays

Rebalance shipping allocation away from First Class (100% failure rate) toward Standard Class. Introduce SLA monitoring and region-level logistics escalation tracking.

---

## Recover Profit Leakage

Prioritize operational correction for high-delay, high-loss categories. Monitor delay-driven profit impact monthly through automated KPI alerts.

---

## Optimize Loss-Making Products

Review pricing and discount structures for Perfect Fitness Perfect R, Nike Men's CJ Elite 2 TD, and Nike Men's Dri-FIT Victor — which collectively generated over 12K loss-making orders.

---

## Address Q4 Demand Decline

Use predictive forecasting to anticipate seasonal demand drops. Adjust procurement and inventory planning before Q4 rather than reacting during it.

---

## Build Region-Specific Logistics Strategies

Create customized logistics plans for high-delay regions such as Central Africa (60.15%) and Western Europe (58.53%) rather than applying generic operational strategies globally.

---

## Integrate Forecasting into Planning

Embed predictive models into monthly operational reviews to shift the business from reactive reporting to proactive supply chain management.

---

# 🖼️ Dashboard Preview

## Executive Overview

![Executive Overview](Images/business_overview_dashboard.png)

---

## Delivery Performance

![Delivery Performance](Images/delivery_performance_dashboard.png)

---

## Profit & Cost Analysis

![Profit & Cost Analysis](Images/profit_cost_analysis_dashboard.png)

---

## Product Insights

![Product Insights](Images/product_insights_dashboard.png)

---

# ▶️ How to Use

1. Download or clone the repository
2. Open `Supply_Chain_Analytics_Dashboard.pbix` in Power BI Desktop
3. Explore all four dashboard pages interactively
4. Run SQL queries from `/Sql/Sql_Queries.sql` in MySQL
5. Open `Supply_Chain_Forecasting.ipynb` in Jupyter Notebook to review the forecasting models
6. Review the full analytical report in `/Report/Global_Supply_Chain_Analytics_Report.pdf`

---

# 👨‍💻 Author

## Adesh Bhosale

### 🔗 LinkedIn
https://www.linkedin.com/in/adeshbhosale/

---
```