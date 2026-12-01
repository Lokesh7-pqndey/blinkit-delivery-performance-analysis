# Blinkit Delivery Performance & Delay Impact Analysis

### Power BI Portfolio Project | Delivery Operations | Revenue & Customer Behavior

**Author:** Lokesh Pandey

---

## 📌 Executive Summary

This project analyzes **Blinkit delivery performance, operational delays, revenue impact, and customer order behavior** using Power BI and DAX.

The analysis investigates whether delivery delays are creating a measurable business impact on revenue and customer purchasing behavior.

A key finding from the analysis is that approximately **30.6% of orders were delivered late**, while overall revenue and Average Order Value (AOV) remained relatively stable.

This highlights an important business insight:

> **Stable financial performance does not necessarily mean stable operational performance.**

The project uses a structured **star schema data model**, reusable DAX measures, and an interactive Power BI dashboard to analyze operational performance from multiple business perspectives.

---

## 🎯 Business Problem

In quick-commerce businesses, delivery speed is a critical part of the customer experience.

A high percentage of delayed orders can potentially affect:

- Customer satisfaction
- Repeat purchases
- Order value
- Revenue
- Operational efficiency
- Product and category performance

However, financial KPIs alone may not immediately reveal these operational risks.

The objective of this analysis is to understand:

**If a significant percentage of orders are delayed, why does revenue remain relatively stable?**

---

## 🎯 Project Objectives

The analysis focuses on five key objectives:

1. Measure overall delivery performance.
2. Identify the proportion of delayed orders.
3. Compare revenue and AOV between delayed and on-time orders.
4. Identify whether delays are concentrated in specific product categories.
5. Understand whether operational risks are visible through financial KPIs.

---

## ❓ Key Business Questions

### Delivery Performance

- What percentage of orders are delivered late?
- How significant is the delivery delay problem?
- Are delays concentrated in particular areas of the business?

### Revenue Impact

- Do delayed orders contribute significantly to total revenue?
- Does delivery delay affect Average Order Value?
- Is revenue performance hiding operational problems?

### Product Performance

- Are some product categories more affected by delays?
- Is revenue concentrated in a small number of products?

### Customer Behavior

- How is revenue distributed across customers?
- Is the business highly dependent on a small customer segment?

---

## 📊 Key Findings

### 1. Approximately 30.6% of Orders Were Delayed

The analysis identified that approximately **30.6% of orders were delivered late**.

This represents a significant operational risk because nearly one-third of orders experienced a delivery delay.

---

### 2. Delayed Orders Still Generated Significant Revenue

Revenue generated from delayed orders was approximately proportional to their share of total orders.

This indicates that delivery delays were not limited to low-value transactions.

Therefore, operational delays can affect a meaningful portion of business revenue even when overall revenue remains stable.

---

### 3. Average Order Value Remained Relatively Stable

The analysis compared AOV across different delivery performance groups.

The results showed that delivery delays did not create a major visible difference in Average Order Value.

This suggests that:

**Delivery delay ≠ immediate decline in transaction value.**

However, this does not eliminate the possibility of longer-term customer experience or retention risks.

---

### 4. Delays Were Not Strongly Concentrated in One Product Category

Delivery delay rates were relatively similar across product categories.

This suggests that the problem may be related to a broader **fulfillment or operational process** rather than being isolated to a specific product category.

---

### 5. Financial KPIs Can Hide Operational Risk

One of the most important insights from this project is that strong or stable revenue does not automatically indicate healthy operations.

A business can maintain:

- Stable revenue
- Stable AOV
- Diversified product revenue

while simultaneously experiencing a significant number of delayed orders.

Therefore, operational KPIs should be monitored alongside financial KPIs.

---

# 🧩 Data Model

The project uses a **Star Schema** approach in Power BI.

### Fact Table

**FactOrderItems**

Contains order-item level transactional information used for revenue and order analysis.

### Dimension Tables

- **DimDate**
- **DimCustomer**
- **DimProduct**

The model separates transactional data from descriptive dimensions, making the analytical model easier to maintain and allowing reusable KPI calculations.

---

## 📐 KPI Framework

The dashboard uses reusable DAX measures to calculate key business metrics.

### Total Revenue

```DAX
Total Revenue =
SUM(FactOrderItems[line_revenue])
```

### Total Orders

```DAX
Total Orders =
DISTINCTCOUNT(FactOrderItems[order_id])
```

### Average Order Value

```DAX
Average Order Value =
DIVIDE(
    [Total Revenue],
    [Total Orders]
)
```

### Orders Delayed

```DAX
Orders Delayed =
CALCULATE(
    [Total Orders],
    FactOrderItems[Delay Bucket] <> "On Time / Early"
)
```

### Percentage of Orders Delayed

```DAX
% Orders Delayed =
DIVIDE(
    [Orders Delayed],
    [Total Orders]
)
```

### Revenue from Delayed Orders

```DAX
Revenue (Delayed Orders) =
CALCULATE(
    [Total Revenue],
    FactOrderItems[Delay Bucket] <> "On Time / Early"
)
```

### Percentage Revenue from Delayed Orders

```DAX
% Revenue from Delayed Orders =
DIVIDE(
    [Revenue (Delayed Orders)],
    [Total Revenue]
)
```

### Revenue from Top 10 Products

```DAX
Revenue Top 10 Products =
CALCULATE(
    [Total Revenue],
    TOPN(
        10,
        VALUES(DimProduct[product_name]),
        [Total Revenue],
        DESC
    )
)
```

### Percentage Revenue from Top 10 Products

```DAX
% Revenue Top 10 Products =
DIVIDE(
    [Revenue Top 10 Products],
    [Total Revenue]
)
```

---

# 📊 Dashboard Structure

The Power BI dashboard is divided into four analytical views.

## 1. Business Baseline

Provides an overall view of business performance including:

- Revenue
- Orders
- Average Order Value
- Delivery performance
- Overall business KPIs

---

## 2. Revenue Structure

Analyzes how revenue is distributed across:

- Products
- Categories
- Customers
- Order segments

The objective is to identify revenue concentration and understand the overall revenue structure.

---

## 3. Operational Performance

Focuses on delivery-related KPIs including:

- On-time orders
- Delayed orders
- Delay buckets
- Delivery performance
- Category-level delivery performance

This page helps identify operational risks that may not be visible from financial KPIs alone.

---

## 4. Impact Analysis

Connects operational performance with business outcomes.

The analysis focuses on:

- Delayed-order revenue
- AOV comparison
- Revenue contribution
- Product performance
- Customer behavior

This allows business users to understand whether delivery delays are translating into measurable financial impact.

---

# 🖼️ Dashboard Preview

![Dashboard Preview](dashboards/Dashboard_preview.gif)

### Dashboard Pages

#### Business Baseline

![Business Baseline](dashboards/dashboard_business_baseline.png)

#### Revenue Structure

![Revenue Structure](dashboards/dashboard_revenue_structure.png)

#### Operational Performance

![Operational Performance](dashboards/dashboard_operational_performance.png)

#### Impact Analysis

![Impact Analysis](dashboards/dashboard_impact_analysis.png)

---

# 🛠️ Tools & Technologies

- **Power BI**
- **DAX**
- **Star Schema Data Modeling**
- **Data Visualization**
- **Business Intelligence**
- **Operational Analytics**
- **Hypothesis-Driven Analysis**

---

# 📂 Dataset

The analysis uses the **Blinkit Sales Dataset**, a publicly available dataset from Kaggle.

The dataset contains information related to:

- Orders
- Products
- Customers
- Delivery performance
- Quantities
- Revenue
- Transaction-level information

### Dataset Source

[Kaggle — Blinkit Sales Dataset](https://www.kaggle.com/datasets/akxiit/blinkit-sales-dataset)

**Note:** This is a portfolio analysis project using publicly available/sample data. It is not based on proprietary Blinkit company data.

---

# 📁 Project Structure

```text
blinkit-delivery-performance-analysis/
│
├── assets/
│   ├── Category_Icons.xlsx
│   └── Rating_Icon.xlsx
│
├── dashboards/
│   ├── Dashboard_preview.gif
│   ├── dashboard_business_baseline.png
│   ├── dashboard_revenue_structure.png
│   ├── dashboard_operational_performance.png
│   └── dashboard_impact_analysis.png
│
├── data/
│   ├── blinkit_customer_feedback.csv
│   ├── blinkit_customers.csv
│   ├── blinkit_delivery_performance.csv
│   ├── blinkit_inventory.csv
│   ├── blinkit_inventoryNew.csv
│   ├── blinkit_marketing_performance.csv
│   ├── blinkit_order_items.csv
│   ├── blinkit_orders.csv
│   └── blinkit_products.csv
│
├── pbix/
│   └── Blinkit_Ecommerce_Semantic_Model.pbix
│
├── semantic-model/
│   └── star_schema_model.png
│
└── README.md
```

---

# 🔍 Analytical Approach

The project follows a structured analytical workflow:

### Step 1 — Business Understanding

Defined the primary business problem around delivery delays and their potential impact on revenue.

### Step 2 — Data Preparation

Reviewed and structured order, customer, product, and delivery-related data for analysis.

### Step 3 — Data Modeling

Built a **star schema** consisting of fact and dimension tables.

### Step 4 — KPI Development

Created reusable DAX measures for revenue, orders, AOV, delayed orders, and revenue contribution.

### Step 5 — Dashboard Development

Created multiple Power BI views to analyze:

- Business performance
- Revenue structure
- Operational performance
- Delay impact

### Step 6 — Business Interpretation

Connected operational metrics with financial and customer-level indicators to identify hidden business risks.

---

# 💡 Business Recommendations

Based on the analysis, businesses should consider:

### 1. Monitor Delivery KPIs Alongside Revenue

Revenue should not be the only indicator of business health.

Delivery delay rate, on-time delivery percentage, and delay severity should be monitored regularly.

### 2. Investigate Structural Fulfillment Issues

Since delays appear across product categories, the issue may require investigation at the fulfillment or operational-process level.

### 3. Create Delay-Based Segmentation

Orders can be segmented into:

- On Time / Early
- Slight Delay
- Significant Delay

This allows operations teams to prioritize high-impact delays.

### 4. Track Operational Risk Before Financial Impact Appears

Operational problems may appear before they become visible in revenue or AOV.

Therefore, delivery performance should be included in regular business reviews.

---

# 🚀 How to Explore This Project

1. Clone or download this repository.
2. Open the `.pbix` file using Power BI Desktop.
3. Review the data model and relationships.
4. Explore the DAX measures.
5. Navigate through the four dashboard pages.
6. Review the analytical insights and business recommendations.

---

# 🎯 Skills Demonstrated

This project demonstrates practical experience in:

- **Power BI Dashboard Development**
- **DAX Measures**
- **Data Modeling**
- **Star Schema Design**
- **KPI Development**
- **Operational Analytics**
- **Revenue Analysis**
- **Customer Behavior Analysis**
- **Business Problem Solving**
- **Data Storytelling**

---

# 👤 Author

## Lokesh Pandey

Aspiring **Data Analyst / Data Scientist** with experience in retail and pharma operations and a strong interest in data-driven decision making.

### Core Skills

**Python | SQL | Power BI | Excel | Machine Learning | GenAI | Data Analytics**

---

⭐ If you find this project useful, feel free to explore the dashboard, data model, and analytical approach.