# UPI-Transaction-Analysis

# 💳 UPI Transaction Analytics Dashboard | Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow)
![Excel](https://img.shields.io/badge/Excel-Data%20Source-green)
![Status](https://img.shields.io/badge/Project-Completed-success)
![Domain](https://img.shields.io/badge/Domain-Financial%20Analytics-blue)

## 📌 1. Project Overview

The **UPI Transaction Analytics Dashboard** is an interactive Business Intelligence project developed using Microsoft Power BI to analyze transaction performance, payment trends, customer behavior, and banking activities.

The project transforms raw transaction data into meaningful visual insights, enabling stakeholders to monitor transaction success rates, identify payment patterns, understand customer preferences, and evaluate financial performance.

The dashboard provides an interactive environment where users can explore transaction data through filters, slicers, charts, and tables.

## 📊 Dashboard Preview

## 📊 Dashboard Preview

<p align="center">
  <img src="./UPI.png" width="100%" alt="UPI Transaction Amount Line Chart"/>
</p>

<p align="center">
  <img src="./UPI1.png" width="100%" alt="UPI Transaction Amount Column Chart"/>
</p>

<p align="center">
  <img src="./UPI2.png" width="100%" alt="UPI Remaining Balance Line Chart"/>
</p>

<p align="center">
  <img src="./UPI3.png" width="100%" alt="UPI Remaining Balance Column Chart"/>
</p>

<p align="center">
  <img src="./UPI4.png" width="100%" alt="UPI Monthly Transaction Details"/>
</p>

## ❗ 2. Problem Statement

With the increasing adoption of digital payment systems, financial transactions generate large volumes of data every day.

However, raw transaction data alone does not provide meaningful business insights.

Businesses and financial stakeholders need an effective way to:

- Monitor successful and failed transactions.
- Identify transaction patterns and trends over time.
- Understand customer payment preferences.
- Analyze transaction distribution across cities.
- Compare payment methods and transaction types.
- Evaluate banking activities and merchant performance.
- Identify potential areas for improving payment reliability.

**Problem:** How can raw UPI transaction data be transformed into an interactive analytical dashboard that helps stakeholders understand transaction performance and make informed business decisions?

## 🎯 3. Project Objectives

The primary objectives of this project are:

1. Analyze overall transaction performance.
2. Track successful and failed transaction volumes.
3. Monitor transaction trends on a monthly basis.
4. Identify popular payment methods and transaction types.
5. Analyze transaction distribution across different cities.
6. Understand customer demographics and payment behavior.
7. Compare sending and receiving banks.
8. Evaluate transaction amounts and remaining balances.
9. Provide interactive visualizations for better decision-making.
10. Convert raw data into actionable business insights.

## 💼 4. Business Requirements

| Business Requirement | Analytical Purpose |
|---|---|
| Transaction Monitoring | Track total transaction volume |
| Success Rate Analysis | Monitor successful transactions |
| Failure Analysis | Identify failed transaction patterns |
| Monthly Analysis | Understand transaction trends |
| Payment Method Analysis | Compare QR Code, UPI ID and Phone Number |
| City Analysis | Understand geographical distribution |
| Customer Analysis | Explore age and gender distribution |
| Bank Analysis | Compare sending and receiving banks |
| Merchant Analysis | Understand merchant transaction patterns |
| Device Analysis | Analyze device usage |

## 📂 5. Dataset Description

The dataset contains **20,000 transaction records and 20 columns**, covering transaction activity from January 2024 to December 2024.

**Dataset Source:** Excel file (UPI Transactions.xlsx)

### Dataset Attributes

| Column Name | Description |
|---|---|
| TransactionID | Unique transaction identifier |
| TransactionDate | Date of transaction |
| TransactionTime | Time of transaction |
| Amount | Transaction amount |
| RemainingBalance | Balance remaining after transaction |
| BankNameSent | Sending bank name |
| BankNameReceived | Receiving bank name |
| City | Customer city |
| Gender | Customer gender |
| CustomerAge | Customer age |
| TransactionType | Payment or Transfer |
| Status | Success or Failed |
| PaymentMethod | QR Code, UPI ID or Phone Number |
| PaymentMode | Instant or Scheduled |
| DeviceType | Mobile, Laptop or Tablet |
| MerchantName | Merchant receiving payment |
| Purpose | Transaction purpose |
| Currency | Transaction currency |
| CustomerAccountNumber | Customer account reference |
| MerchantAccountNumber | Merchant account reference |

### Dataset Summary

| Parameter | Value |
|---|---:|
| Total Records | 20,000 |
| Total Columns | 20 |
| Time Period | 2024 |
| Transaction Statuses | 2 |
| Transaction Types | 2 |
| Payment Methods | 3 |
| Cities | 4 |
| Device Types | 3 |
| Currencies | 4 |

## 🛠️ 6. Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data cleaning and transformation |
| DAX | Calculated measures and analytical calculations |
| Microsoft Excel | Data source and initial exploration |
| Power BI Desktop | Report development and design |

### Technical Skills

- Data Cleaning
- Data Transformation
- Data Modeling
- Data Visualization
- Business Intelligence
- KPI Development
- Interactive Reporting
- Exploratory Data Analysis

## 🔄 7. Project Workflow

The project follows a structured data analytics workflow:

**Step 1: Data Collection**
- Imported the UPI transaction dataset from Microsoft Excel.
- Examined the available columns and data structure.

**Step 2: Data Understanding**
- Identified transaction-related attributes.
- Examined categorical and numerical fields.
- Understood the relationships between customers, banks, merchants, and transactions.

**Step 3: Data Cleaning & Transformation**
- Inspected missing and null values.
- Checked data types.
- Prepared date and time columns.
- Reviewed categorical values.
- Ensured numerical fields were suitable for analysis.

**Step 4: Data Modeling**
- Prepared the dataset for analytical reporting.
- Organized fields for efficient visual analysis.

**Step 5: DAX & KPI Development**
- Developed analytical calculations for transaction monitoring.
- Prepared measures for transaction volume, success rate, and financial analysis.

**Step 6: Dashboard Development**
- Created interactive charts and visualizations.
- Added slicers for dynamic filtering.
- Designed monthly transaction analysis.
- Used bookmark navigation for report interaction.

**Step 7: Insights & Recommendations**
- Evaluated transaction performance.
- Identified patterns in payment methods and customer behavior.
- Translated analytical findings into business recommendations.

## 📊 8. Key Performance Indicators (KPIs)

The following KPIs are relevant to the dashboard:

| KPI | Business Purpose |
|---|---|
| Total Transactions | Measures transaction volume |
| Successful Transactions | Measures completed payments |
| Failed Transactions | Measures unsuccessful payments |
| Transaction Success Rate | Evaluates payment reliability |
| Transaction Failure Rate | Measures transaction failures |
| Average Transaction Amount | Measures average payment value |
| Total Transaction Amount | Measures transaction value, after currency normalization |

### Suggested DAX Measures

**Total Transactions**
```dax
Total Transactions =
COUNT('UPI Transactions'[TransactionID])
```

**Successful Transactions**
```dax
Successful Transactions =
CALCULATE(
    [Total Transactions],
    'UPI Transactions'[Status] = "Success"
)
```

**Failed Transactions**
```dax
Failed Transactions =
CALCULATE(
    [Total Transactions],
    'UPI Transactions'[Status] = "Failed"
)
```

**Success Rate**
```dax
Success Rate =
DIVIDE(
    [Successful Transactions],
    [Total Transactions],
    0
)
```

**Failure Rate**
```dax
Failure Rate =
DIVIDE(
    [Failed Transactions],
    [Total Transactions],
    0
)
```

*Note: These are suggested measures for the project. Adjust the table name to match your Power BI model.*

## 📈 9. Dashboard Features

The Power BI report includes interactive analytical elements such as:

- Multiple slicers for dynamic data filtering.
- Monthly transaction trend analysis.
- Line charts for time-based analysis.
- Column charts for categorical comparisons.
- Bookmark navigation for interactive report navigation.
- Tabular transaction-level analysis.
- Interactive exploration of transaction attributes.

### Main Analysis Areas

**1. Transaction Performance**
- Successful versus failed transactions.
- Overall transaction volume.
- Transaction performance monitoring.

**2. Monthly Transaction Analysis**
- Monthly transaction trends.
- Changes in transaction activity.
- Time-based comparisons.

**3. Payment Method Analysis**
- QR Code transactions.
- UPI ID transactions.
- Phone Number transactions.

**4. Customer Analysis**
- Customer age distribution.
- Gender distribution.
- Customer transaction patterns.

**5. Banking & Geographical Analysis**
- Sending and receiving bank analysis.
- City-wise transaction distribution.
- Merchant-level transaction analysis.

## 🔍 10. Key Findings from the Dataset

Based on the uploaded dataset:

| Finding | Result |
|---|---:|
| Total Transactions | 20,000 |
| Successful Transactions | 16,000 |
| Failed Transactions | 4,000 |
| Success Rate | 80% |
| Failure Rate | 20% |
| Payment Transactions | 10,000 |
| Transfer Transactions | 10,000 |

### Additional Observations

- The dataset contains three payment methods: QR Code, UPI ID, and Phone Number.
- Four cities are represented: Delhi, Bangalore, Hyderabad, and Mumbai.
- Three device categories are available: Mobile, Laptop, and Tablet.
- Transactions are categorized into Instant and Scheduled payment modes.
- The dataset includes four currencies: INR, USD, EUR, and GBP.

These are dataset-level observations, not necessarily real-world market trends.

## 💡 11. Business Recommendations

Based on the analytical framework and observed transaction data, the following recommendations can be considered:

1. **Improve Transaction Reliability:** Investigate failed transactions to identify potential causes and improve payment success rates.

2. **Monitor Payment Trends:** Track monthly transaction performance to understand changes in payment activity.

3. **Optimize Payment Experience:** Analyze different payment methods to understand customer preferences.

4. **Strengthen Customer Experience:** Study transaction patterns across customer demographics and devices.

5. **Monitor Banking Performance:** Compare transaction activity across sending and receiving banks.

6. **Improve Financial Reporting:** Standardize currencies before calculating consolidated financial KPIs.

## 📁 12. Project Structure

```text
UPI-Transaction-Analytics/
│
├── README.md
│
├── Dataset/
│   └── UPI Transactions.xlsx
│
├── Dashboard/
│   └── UPI Transactions.pbix
│
└── Screenshots/
    └── Dashboard.png
```

## ⚙️ 13. How to Run the Project

Follow these steps to explore the dashboard:

1. Clone or download this GitHub repository.
2. Download and install Microsoft Power BI Desktop.
3. Open `UPI Transactions.pbix`.
4. If necessary, update the Excel data source path.
5. Apply changes and refresh the dataset.
6. Explore the interactive dashboard using slicers and filters.

## 🚀 14. Future Enhancements

Potential improvements for future versions include:

- Add advanced transaction failure analysis.
- Implement drill-through pages for detailed transaction investigation.
- Develop customer segmentation.
- Add anomaly detection for unusual transaction patterns.
- Integrate SQL as a data source.
- Publish the dashboard to Power BI Service.
- Implement scheduled data refresh.
- Add advanced time intelligence calculations.

## 📚 15. Learning Outcomes

Through this project, the following practical skills can be demonstrated:

- Understanding real-world-style financial transaction data.
- Performing data preparation using Power Query.
- Developing analytical measures using DAX.
- Designing interactive Power BI dashboards.
- Identifying transaction trends and patterns.
- Translating analytical findings into business recommendations.
- Presenting data in a business-friendly format.

## 👨‍💻 16. Author

**Your Name**

Aspiring Data Analyst | Power BI Developer

Skills: Power BI | SQL | Excel | DAX | Power Query | Data Analytics

## ⭐ 17. Feedback & Contributions

If you find this project useful or interesting, feel free to explore the repository, share your feedback, and suggest improvements.

**Thank you for visiting!**
