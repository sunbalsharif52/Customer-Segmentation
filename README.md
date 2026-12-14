# Customer Segmentation — Retail Customer Analytics and Business Intelligence

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Customer Analytics](https://img.shields.io/badge/Customer%20Analytics-0078D4?style=for-the-badge)
![Customer Segmentation](https://img.shields.io/badge/Customer%20Segmentation-6A5ACD?style=for-the-badge)
![Data Science](https://img.shields.io/badge/Data%20Science-F7931E?style=for-the-badge)
![Retail Analytics](https://img.shields.io/badge/Retail%20Analytics-228B22?style=for-the-badge)
![Business Intelligence](https://img.shields.io/badge/Business%20Intelligence-008080?style=for-the-badge)

## Project Overview

This project explores customer segmentation using historical online retail transaction data to investigate customer purchasing behavior, spending patterns, and commercial value.

Using the Online Retail II dataset from the UCI Machine Learning Repository, the project focuses on transforming transactional information into customer-level analytical insights that can support customer relationship management, targeted marketing, retention strategies, and business decision-making.

The project connects data analytics, consumer economics, customer behavior analysis, and business intelligence within an e-commerce analytical framework.

## Business Problem

Online retailers serve customers with different purchasing frequencies, spending levels, preferences, and engagement patterns.

Treating all customers as a single homogeneous group may limit the effectiveness of marketing campaigns and customer retention strategies.

Customer segmentation provides a structured analytical approach for identifying groups of customers with similar purchasing characteristics, enabling businesses to develop more targeted commercial strategies.

## Project Objectives

- Analyze historical retail transaction data.
- Investigate customer purchasing behavior.
- Explore customer spending and purchasing frequency.
- Identify meaningful customer characteristics for segmentation.
- Examine differences in customer engagement and commercial value.
- Develop customer-focused analytical insights.
- Support targeted marketing and customer retention strategies.
- Demonstrate the application of data analytics to e-commerce and consumer behavior.

## Dataset Description

This project uses the Online Retail II dataset provided by the UCI Machine Learning Repository.

The dataset contains historical transactions from a UK-based online retailer specializing primarily in giftware, with both retail and wholesale customers.

| Dataset Characteristic | Details |
|---|---|
| Dataset Name | Online Retail II |
| Original Source | UCI Machine Learning Repository |
| Original Dataset Records | 1,067,371 |
| Number of Variables | 8 |
| Period | December 2009 – December 2011 |
| File Format | Microsoft Excel (.xlsx) |
| File Size | Approximately 43.5 MB |
| Business Domain | E-commerce and Online Retail |
| Currency | British Pound (GBP) |

### Dataset Download

Due to its large file size, the original dataset is not included directly in this GitHub repository.

The dataset is publicly available from its original source.

**Official Dataset Page:** [UCI Online Retail II Dataset](https://archive.ics.uci.edu/dataset/502/online%2Bretail%2Bii)

**Direct Download:** [Download Online Retail II Dataset (43.5 MB)](https://archive.ics.uci.edu/static/public/502/online+retail+ii.zip)

### Dataset Setup Instructions

1. Download the dataset using the link above.
2. Extract the downloaded ZIP archive.
3. Locate the `online_retail_II.xlsx` file.
4. Place the file inside the project directory, or the directory specified in the analytical source code.
5. Execute the analysis using the local dataset.

### Dataset Worksheets

The original Excel workbook contains two worksheets:

| Worksheet | Description |
|---|---|
| Year 2009-2010 | Retail transactions from the first reporting period |
| Year 2010-2011 | Retail transactions from the second reporting period |

### Dataset Variables

| Variable | Description |
|---|---|
| `Invoice` | Unique invoice identifier |
| `StockCode` | Product identification code |
| `Description` | Product name or description |
| `Quantity` | Number of units recorded in a transaction line |
| `InvoiceDate` | Transaction date and time |
| `Price` | Product unit price in British Pounds |
| `Customer ID` | Unique customer identifier |
| `Country` | Country associated with the customer |

Invoice identifiers beginning with the letter C indicate cancelled transactions.

The original dataset contains missing values and requires appropriate data preparation before customer-level analysis.

## Business Questions

The customer segmentation framework addresses questions such as:

- Which customers contribute the most to sales revenue?
- Which customers purchase most frequently?
- Which customers have purchased recently?
- How do purchasing patterns differ across customer groups?
- Which customers may require retention-focused marketing?
- How can customer segmentation support personalized marketing?
- How can historical purchasing behavior inform commercial decision-making?

## Tools and Technologies

| Technology | Application |
|---|---|
| Python | Analytical programming and customer data processing |
| Exploratory Data Analysis | Customer purchasing pattern investigation |
| Statistical Analysis | Quantitative customer behavior assessment |
| Customer Segmentation | Customer grouping and profiling |
| Data Visualization | Communication of analytical insights |
| Business Intelligence | Customer-focused business reporting |
| Git and GitHub | Version control and project documentation |

## Customer Segmentation Framework

Customer segmentation involves dividing customers into meaningful groups based on shared characteristics or purchasing behavior.

A widely used framework in retail analytics is Recency, Frequency, and Monetary Value (RFM) analysis.

### Recency (R)

Measures the number of days since a customer's most recent purchase.

**Business interpretation:** Customers who purchased recently may demonstrate stronger current engagement.

### Frequency (F)

Measures the number of distinct purchases made by a customer during the observation period.

**Business interpretation:** Customers who purchase frequently may demonstrate stronger repeat purchasing behavior.

### Monetary Value (M)

Measures the total purchase value associated with a customer during the observation period.

**Business interpretation:** Customers with higher monetary values may contribute more substantially to recorded sales revenue.

### RFM Metrics

| Metric | Calculation |
|---|---|
| Recency | Reference date minus most recent purchase date |
| Frequency | Number of distinct eligible purchase invoices |
| Monetary Value | Sum of eligible transaction values |

Transaction-line value is calculated as:

$$
Transaction\ Value = Quantity \times Unit\ Price
$$

RFM provides a foundation for understanding customer behavior and developing commercially meaningful customer groups.

## Analytical Workflow

```mermaid
flowchart TD
    A[Online Retail II Dataset] --> B[Data Understanding]
    B --> C[Data Quality Assessment]
    C --> D[Data Preparation]
    D --> E[Exploratory Data Analysis]
    E --> F[Customer-Level Aggregation]
    F --> G[Customer Behavior Metrics]
    G --> H[Customer Segmentation]
    H --> I[Customer Profiling]
    I --> J[Business Insights]
    J --> K[Marketing and Retention Strategies]
```

## Analytical Methodology

### 1. Data Understanding

Examine the transaction dataset to understand its structure, available variables, reporting periods, and suitability for customer analytics.

### 2. Data Preparation

Relevant data preparation considerations include:

- Identifying missing customer identifiers.
- Investigating duplicate transaction records.
- Reviewing cancelled invoices and returned products.
- Assessing unusual quantity and price values.
- Standardizing transaction dates.
- Preparing transaction-level financial calculations.

Returns and cancellations should be handled consistently with the intended analytical objectives.

### 3. Exploratory Data Analysis

Explore transaction distributions, purchasing patterns, revenue contributions, customer activity, and available geographical information.

### 4. Customer-Level Analysis

Aggregate eligible transaction records by customer identifier to develop a customer-level analytical dataset.

Customer-level characteristics may include purchase recency, transaction frequency, and total spending.

### 5. Customer Segmentation

Group customers according to relevant purchasing characteristics to develop interpretable customer profiles.

### 6. Customer Profiling

Compare customer groups using commercial and behavioral indicators to understand differences in spending, purchasing activity, and engagement.

### 7. Business Interpretation

Translate customer segmentation outputs into potential applications for marketing, customer relationship management, and retention planning.

## Customer Segment Interpretation

The following table illustrates common customer profiles and their potential business applications.

| Customer Segment | Typical Characteristics | Potential Business Strategy |
|---|---|---|
| Champions | Recent, frequent, high-spending customers | Exclusive rewards and loyalty programs |
| Loyal Customers | Consistent repeat purchasing behavior | Personalized offers and retention programs |
| High-Value Customers | Substantial recorded customer spending | Premium services and targeted engagement |
| New Customers | Recently acquired customers | Welcome campaigns and onboarding |
| Potential Loyalists | Customers showing repeat purchase potential | Personalized recommendations |
| At-Risk Customers | Previously active customers with declining engagement | Targeted re-engagement campaigns |
| Inactive Customers | Customers with extended periods of inactivity | Win-back campaigns and further investigation |

These profiles represent a general customer segmentation framework. Actual segment definitions and assignments depend on the implemented analytical methodology.

## Business Applications

| Domain | Potential Application |
|---|---|
| Customer Analytics | Understanding customer purchasing behavior |
| Retail Analytics | Investigating customer contributions to retail performance |
| Marketing Analytics | Developing targeted marketing campaigns |
| Customer Relationship Management | Improving customer engagement strategies |
| Customer Retention | Identifying customers requiring further engagement |
| E-commerce Analytics | Examining online retail purchasing patterns |
| Consumer Economics | Investigating consumer behavior and spending decisions |
| Business Intelligence | Developing customer-focused analytical reports |
| Revenue Management | Evaluating customer revenue contributions |

## Economic and Business Perspective

Customer segmentation connects several important economic and commercial concepts.

### Consumer Behavior

Historical purchasing patterns provide opportunities to examine consumer preferences, spending characteristics, and repeat purchasing activity.

### Market Segmentation

Customer grouping supports the identification of commercially distinct customer populations, enabling businesses to consider more targeted marketing approaches.

### Revenue Concentration

Customer-level financial analysis can help identify whether a relatively small group of customers contributes a substantial proportion of total revenue.

### Customer Retention

Understanding changes in customer purchasing activity can support the development of retention and re-engagement strategies.

## Business Recommendations

The analytical framework can support further investigation into the following areas:

- Develop targeted marketing strategies for different customer segments.
- Establish loyalty programs for repeat and high-value customers.
- Investigate declining customer purchasing activity.
- Design personalized customer engagement campaigns.
- Monitor customer spending and purchasing frequency over time.
- Develop customer acquisition and retention performance indicators.
- Investigate opportunities for cross-selling and product recommendations.
- Combine customer segmentation with profitability analysis.

These recommendations represent potential applications of customer analytics rather than independently validated commercial outcomes.

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/sunbalsharif52/Customer-Segmentation.git
```

### 2. Navigate to the Project Directory

```bash
cd Customer-Segmentation
```

### 3. Download the Dataset

Download the original dataset from the following link:

[Download Online Retail II Dataset](https://archive.ics.uci.edu/static/public/502/online+retail+ii.zip)

Extract the ZIP archive and place `online_retail_II.xlsx` in the location required by the analytical source code.

### 4. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

For macOS or Linux:

```bash
source .venv/bin/activate
```

### 5. Install Python Libraries

Common Python libraries for Excel-based customer analytics include:

```bash
python -m pip install pandas numpy matplotlib seaborn openpyxl scikit-learn notebook ipykernel
```

Install any additional dependencies required by the analytical source files.

### 6. Execute the Analysis

Open the analytical source files using Jupyter Notebook or Visual Studio Code.

Ensure that the downloaded dataset is available at the correct file path before executing the analysis.

Run the analytical workflow sequentially to reproduce the available results.

## Project Limitations

- The dataset represents historical transactions from a specific online retailer.
- Historical purchasing behavior may not reflect current customer preferences.
- Missing customer identifiers may limit customer-level analysis.
- Returns and cancellations can influence monetary calculations.
- Recorded revenue does not necessarily represent customer profitability.
- Customer segments may change over time.
- Descriptive customer behavior does not establish causal relationships.
- Customer retention strategies require further commercial validation.
- The dataset does not necessarily represent the broader retail market.

## Future Enhancements

- Compare RFM-based customer segmentation with K-Means clustering.
- Investigate optimal cluster selection using the Elbow Method and Silhouette Score.
- Apply feature scaling and advanced customer-level feature engineering.
- Compare hierarchical clustering and alternative segmentation algorithms.
- Develop customer lifetime value models.
- Implement customer cohort and retention analysis.
- Investigate customer churn prediction.
- Develop customer profitability analysis.
- Introduce market basket analysis.
- Develop an interactive Power BI or Streamlit customer analytics dashboard.
- Integrate SQL-based retail data management.
- Automate customer segmentation and reporting.
- Validate customer profiles using more recent retail datasets.

## Skills Demonstrated

- Python Programming
- Customer Analytics
- Customer Segmentation
- Exploratory Data Analysis
- Data Preparation
- Statistical Analysis
- Retail Analytics
- Consumer Behavior Analysis
- E-commerce Analytics
- Business Intelligence
- Data Visualization
- Customer Relationship Management
- Economic Research
- Analytical Reporting
- Business Problem Solving

## Dataset Citation and Acknowledgement

Chen, D. (2019). Online Retail II [Dataset]. UCI Machine Learning Repository.

**Original Source:** [Online Retail II Dataset](https://archive.ics.uci.edu/dataset/502/online%2Bretail%2Bii)

The original dataset is maintained by the UCI Machine Learning Repository and is used in this project for educational and analytical purposes.

The dataset is distributed separately through its original public source.

## Author

**Sunbal Sharif**

Economics | Data Analytics | Econometrics | Machine Learning | Business Intelligence

Focused on applying economic reasoning, statistical methods, machine learning, and business intelligence technologies to real-world commercial, financial, and socioeconomic challenges.

**GitHub:** [sunbalsharif52](https://github.com/sunbalsharif52)

---

*Transforming retail transaction data into meaningful customer insights through data analytics, consumer economics, and business intelligence.*
