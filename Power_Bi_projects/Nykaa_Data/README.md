# 🛍️ Nykaa Data Analysis & Business Intelligence Dashboard

## 📌 Project Overview

The **Nykaa Data Analysis Project** focuses on analyzing customer behavior, order patterns, product performance, and marketing channel effectiveness using Microsoft Power BI.

The project uses an interconnected data model consisting of four major tables: Channels, Customers, Orders, and Products. These tables help organize business information and enable meaningful analysis of customer demographics, purchasing behavior, product categories, and marketing performance.

The primary objective is to transform raw business data into meaningful insights that support data-driven decision-making and improve business performance.

## 🎯 Project Objectives

- Analyze customer demographics and purchasing behavior.
- Evaluate order trends and order distribution.
- Understand product performance across different brands and categories.
- Analyze customer acquisition channels.
- Evaluate marketing channel spending.
- Examine customer distribution across cities and city tiers.
- Understand the impact of discounts and welcome offers.
- Develop an interactive business intelligence dashboard.

## 🗂️ Dataset Overview

The dataset is structured into four interconnected tables:

### 1. Channels Table
Contains information about customer acquisition and marketing channels.

**Columns:**
- Acquisition Channel
- Channel Type
- Spend Jun-Aug (₹)
- What the money paid for

**Analysis Opportunities:**
- Marketing channel performance.
- Marketing expenditure analysis.
- Comparison of different acquisition channels.

### 2. Customers Table
Contains customer demographic and acquisition information.

**Columns:**
- Acquisition Channel
- Age Group
- City
- City Tier
- Customer ID
- First Order Date
- Welcome Offer

**Analysis Opportunities:**
- Customer segmentation by age group.
- City-wise customer distribution.
- Customer acquisition analysis.
- Welcome offer analysis.

### 3. Orders Table
Contains transaction and order-related information.

**Columns:**
- Customer ID
- Discount %
- Order Date
- Order ID
- Order Type
- Product ID
- Quantity

**Analysis Opportunities:**
- Order trends over time.
- Order type distribution.
- Discount analysis.
- Product quantity analysis.
- Customer ordering patterns.

### 4. Products Table
Contains product information and pricing details.

**Columns:**
- Brand
- Category
- MRP (₹)
- Product ID
- Product Name

**Analysis Opportunities:**
- Brand-wise product analysis.
- Category-wise product distribution.
- Product pricing analysis.
- Product-level performance analysis.

## 🔗 Data Model & Relationships

The project follows a relational data model with the following relationships:

| Primary Table | Related Table | Relationship |
|---|---|---|
| Channels | Customers | One-to-Many |
| Customers | Orders | One-to-Many |
| Products | Orders | One-to-Many |

**Relationship Keys:**
- Channels → Customers: Acquisition Channel
- Customers → Orders: Customer ID
- Products → Orders: Product ID

This data model connects customer acquisition information, customer demographics, order transactions, and product details for integrated analysis.

## 🛠️ Tools & Technologies

- **Microsoft Power BI** – Data visualization and dashboard development.
- **Power Query** – Data cleaning and transformation.
- **DAX** – Calculated measures and business metrics.
- **Data Modeling** – Table relationships and data organization.

## 📊 Key Business Questions

1. Which acquisition channels bring in the most customers?
2. Which marketing channels have the highest spending?
3. Which age groups contribute the most customers?
4. Which cities and city tiers have the highest customer distribution?
5. How do orders change over time?
6. Which product categories and brands are represented in the dataset?
7. What is the distribution of orders by order type?
8. How do discounts vary across orders?
9. What is the relationship between welcome offers and customer acquisition?
10. Which products have the highest order quantities?

## 💡 Business Value

This analysis can help businesses:

- Understand customer demographics and purchasing patterns.
- Identify important customer acquisition channels.
- Monitor marketing expenditure.
- Evaluate product and category performance.
- Understand order trends and discount patterns.
- Make informed business decisions using data-driven insights.

## 📁 Project Structure

```text
Nykaa-Data-Analysis-PowerBI/
│
├── Dataset/
│   └── Nykaa_Dataset.xlsx
│
├── Dashboard/
│   └── Nykaa_Dashboard.pbix
│
├── Screenshots/
│   └── Dashboard.png
│
└── README.md
```

*Note: Update the file and folder names according to your actual GitHub repository structure.*

## 🚀 Conclusion

The Nykaa Data Analysis Project demonstrates the practical application of Power BI, data modeling, business intelligence, and data analysis techniques.

By connecting customer, order, product, and marketing channel information, the project provides a structured foundation for exploring business performance and generating actionable insights.

---

**Project Category:** Data Analytics | Business Intelligence

**Tool:** Microsoft Power BI

**Author:** Sachin Chavan
