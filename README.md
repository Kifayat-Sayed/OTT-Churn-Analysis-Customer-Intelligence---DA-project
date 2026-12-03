# 📊 Churn Analysis & Customer Intelligence
## DA - PROJECT
### Turning Subscriber Behaviour into Retention & Revenue Intelligence

<p align="center">
  <strong>SQL · Python · Pandas · NumPy · SQLite · Matplotlib · Seaborn · Business Analytics</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-Customer%20Analytics-2563EB?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Domain-OTT%20%26%20Subscription%20Analytics-7C3AED?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Focus-Churn%20%26%20Retention-059669?style=for-the-badge" />
</p>

---

## 🎯 Project Overview

Customer acquisition is expensive. Customer retention is what makes a subscription business sustainable.

In the highly competitive OTT streaming industry, platforms such as Netflix, Disney+ Hotstar, and Amazon Prime Video face a constant challenge: understanding why subscribers leave, identifying customers who are likely to churn, and preventing avoidable revenue loss.

This project develops an end-to-end **Churn Analysis & Customer Intelligence pipeline** for an OTT subscription platform.

By integrating relational customer, subscription, and support data using SQL and Python, the analysis explores subscriber behaviour, identifies high-risk customer segments, measures revenue leakage, and translates analytical findings into actionable retention strategies.

The objective goes beyond calculating churn rates: it is to understand **who is leaving, why they are leaving, when churn risk becomes significant, and how the business can respond.**

## 📌 Business Problem

The business faces three fundamental questions:

| Business Question | Analytical Objective |
|---|---|
| **WHO is leaving?** | Identify customer segments with elevated churn rates. |
| **WHY are they leaving?** | Investigate subscription preferences, pricing sensitivity, and support-related issues. |
| **WHEN are they leaving?** | Examine customer tenure, cancellation patterns, and monthly churn trends. |

The ultimate goal is to reduce subscriber attrition, protect recurring revenue, and improve customer lifetime value (CLTV).

---

## 📈 Executive Dashboard — Key Findings

The analysis uncovered several important business patterns.

| KPI | Analytical Finding |
|---|---:|
| Overall Churn Rate | **28.6%** |
| Customer Retention Rate | **71.4%** |
| Monthly Contract Churn | **55.6%** |
| Annual Contract Churn | **8.3%** |
| Average Customer Tenure | **1,451 Days** |
| Average Revenue Per User (ARPU) | **₹18.8** |
| Total Revenue | **395** |
| Revenue Lost to Churn | **74** |
| Revenue Loss Percentage | **18%** |
| Estimated CLTV Lost | **2,047** |

### Key Business Discoveries

**1. Contract Structure Is a Major Churn Indicator**

Monthly subscribers recorded a churn rate of 55.6%, compared with just 8.3% for annual subscribers.

This represents approximately **6.7× higher churn** among monthly-contract customers, highlighting the importance of subscription commitment and retention incentives.

**2. Basic Subscription Plan Contributes Significantly to Churn**

The Basic subscription tier accounts for a substantial share of customer departures. However, churn volume alone does not indicate financial impact. Revenue contribution and customer lifetime value must also be considered when prioritising retention efforts.

**3. Geographic Concentration of Churn**

Karnataka emerged as the most affected state, while September 2024 recorded the highest concentration of cancellations.

This creates an opportunity to investigate regional pricing changes, service disruptions, customer complaints, and competitive activity.

**4. Churn Creates Measurable Revenue Leakage**

The analysis quantified approximately 74 in lost revenue and 2,047 in estimated lost customer lifetime value.

The estimated revenue loss represents approximately 18% of total revenue.

**5. Customer Support Is an Important Retention Signal**

Support escalations, complaints, and customer satisfaction indicators provide additional behavioural signals that can help explain cancellation patterns and identify opportunities for service recovery.

---

## 🛠️ Technology Stack

| Technology | Application |
|---|---|
| Python | Analytical workflow and data processing |
| SQL | Relational data extraction and querying |
| SQLite3 | Database connectivity and execution |
| Pandas | Data manipulation and aggregation |
| NumPy | Numerical operations and feature engineering |
| Matplotlib | Analytical visualisations |
| Seaborn | Statistical and behavioural visualisation |

**Core Competencies:** SQL–Python Integration · Data Cleaning · Exploratory Data Analysis · Feature Engineering · Customer Segmentation · KPI Development · Revenue Analytics · Business Intelligence · Data Storytelling

---

## 🗄️ Data Architecture & Extraction

The project uses a relational database named `customer_churn`, containing customer and subscription-related information alongside support interactions.

The analytical workflow connects Python to SQLite, extracts relevant records through SQL queries, and combines the resulting datasets for further analysis.

**Data integration workflow:**

1. Establish a database connection using `sqlite3`.
2. Retrieve relevant records using SQL queries.
3. Import query results into Pandas DataFrames.
4. Integrate customer, subscription, and support information.
5. Validate records and prepare the analytical dataset.

This SQL–Python integration provides a structured foundation for analysing multiple dimensions of customer behaviour.

---

## ⚙️ Analytical Workflow

### 01. Database Connectivity & Data Extraction

- Connected Python to the SQLite relational database.
- Executed SQL queries to retrieve customer and subscription information.
- Imported database records using `pandas.read_sql_query()`.
- Integrated multiple data sources for unified analysis.

### 02. Data Cleaning & Quality Assessment

Performed systematic data preparation to improve data consistency and analytical reliability.

- Inspected dataset dimensions and column structures.
- Standardised column names and data types.
- Identified and handled missing and null values.
- Checked duplicate records and data inconsistencies.
- Selected relevant variables for downstream analysis.
- Conducted data quality checks.

### 03. Feature Engineering

Created additional analytical variables to understand customer lifecycle and subscription behaviour.

- Calculated customer tenure using subscription start and cancellation dates.
- Derived customer churn indicators.
- Calculated customer aging and subscription duration.
- Created revenue-related analytical variables.
- Applied filters and transformations for customer segmentation.
- Prepared behavioural indicators for churn risk analysis.

### 04. Exploratory Data Analysis (EDA)

Conducted multidimensional analysis to identify churn patterns and underlying business drivers.

- Aggregation and descriptive statistics.
- Group-by analysis across customer segments.
- Pivot tables for comparative analysis.
- Churn analysis by subscription tier.
- Geographic churn distribution.
- Monthly and annual contract comparisons.
- Customer tenure and cancellation analysis.
- Support escalation and complaint analysis.

### 05. Customer Intelligence & Risk Segmentation

Developed a composite churn-risk segmentation approach using customer and subscription characteristics.

Customers were grouped into:

- **High Risk:** Customers requiring immediate retention attention.
- **Medium Risk:** Customers requiring proactive monitoring and engagement.
- **Low Risk:** Customers with comparatively lower observed churn risk.

The segmentation combines subscription tenure, plan characteristics, and customer support signals to help prioritise retention interventions.

### 06. Data Visualisation & Business Reporting

Used Matplotlib and Seaborn to communicate analytical findings through visual storytelling.

Key analytical views include:

- Overall churn and retention distribution.
- Churn by subscription plan.
- Churn by contract type.
- State-wise churn distribution.
- Monthly cancellation trends.
- Customer tenure distribution.
- Revenue loss and customer lifetime value.
- Support escalation and churn relationships.

---

## 📐 Business Metrics & KPI Framework

The analysis focuses on translating customer behaviour into measurable business performance indicators.

| KPI | Calculation |
|---|---|
| Churn Rate | Churned Customers / Total Customers × 100 |
| Retention Rate | 100 − Churn Rate |
| Plan-wise Churn | Churn Rate grouped by Subscription Plan |
| State-wise Churn | Churn Rate grouped by Geographic Region |
| ARPU | Subscription Revenue / Active Customers |
| Average Tenure | Average Customer Subscription Duration |
| Revenue at Risk | Sum of Monthly Charges for High-Risk Customers |
| Escalation Rate | Escalated Complaints / Total Complaints × 100 |
| Average Complaints | Total Complaints / Distinct Customers |
| CLTV Lost | Estimated Lifetime Value of Churned Customers |

The KPI framework provides a consistent way to evaluate customer retention, subscription performance, and revenue exposure.

---

## 💡 Business Insights & Strategic Recommendations

Analytical findings are valuable only when they translate into business decisions.

The following recommendations address the key patterns identified in the dataset.

| Identified Pattern | Recommended Business Action |
|---|---|
| High monthly-contract churn | Introduce annual conversion incentives and longer-term subscription benefits. |
| Significant churn among Basic subscribers | Review entry-level pricing, content access, and perceived subscription value. |
| High churn concentration in Karnataka | Investigate regional customer complaints, service quality, and pricing changes. |
| September 2024 cancellation spike | Examine historical product updates, price revisions, and competitive activity. |
| Elevated support escalations | Implement proactive complaint resolution and service recovery workflows. |
| High- and medium-risk customers | Prioritise retention outreach using customer value and churn risk. |

### Proposed Retention Strategy

**1. Contract Migration Strategy**

Encourage monthly subscribers to transition towards annual subscriptions through targeted discounts, loyalty benefits, and exclusive content access.

**2. Value-Based Customer Prioritisation**

Prioritise high-risk customers based on churn likelihood, recurring revenue contribution, and estimated customer lifetime value rather than treating every cancellation as equally costly.

**3. Proactive Customer Engagement**

Reach out to at-risk subscribers through email, SMS, and customer support channels before cancellation occurs.

**4. Regional Churn Investigation**

Investigate Karnataka's elevated churn and September 2024's cancellation spike to identify potential operational or market-related causes.

**5. Support Experience Improvement**

Monitor complaint frequency, escalation patterns, and customer satisfaction to identify service issues that may contribute to subscriber attrition.

---

## 📊 Business Impact

The project demonstrates how structured customer analytics can support subscription business decisions.

- Quantified an overall customer churn rate of **28.6%**.
- Identified a substantial retention gap between monthly and annual subscription contracts.
- Established a measurable view of revenue leakage and estimated CLTV erosion.
- Identified geographic and temporal concentrations of customer cancellations.
- Developed a customer risk segmentation framework for prioritising retention efforts.
- Translated analytical findings into targeted contract-migration, customer engagement, and support improvement strategies.

**Business Objective:** Move from reactive cancellation reporting to proactive, data-driven customer retention.

---

## 🚀 Project Roadmap

| Phase | Deliverable | Status |
|---|---|---|
| 01 | SQL Database Connectivity | Completed |
| 02 | Relational Data Extraction | Completed |
| 03 | Data Cleaning & Quality Checks | Completed |
| 04 | Feature Engineering | Completed |
| 05 | Exploratory Data Analysis | Completed |
| 06 | Churn & Revenue KPI Analysis | Completed |
| 07 | Customer Risk Segmentation | Completed |
| 08 | Data Visualisation | Completed |
| 09 | Executive Insights & Recommendations | Completed |
| 10 | Support Intelligence & Live Data Analysis | In Progress |


---

## ▶️ Getting Started

### Prerequisites

- Python 3.9+
- Jupyter Notebook
- SQLite
- Git


## 🔮 Future Enhancements

The next stage of the project focuses on extending descriptive analytics into predictive and operational customer intelligence.

- Develop machine learning-based churn prediction models.
- Compare Logistic Regression, Random Forest, XGBoost, and other classification algorithms.
- Apply model evaluation using Precision, Recall, F1-score, ROC-AUC, and PR-AUC.
- Incorporate explainability techniques such as SHAP to understand customer-level churn drivers.
- Develop an interactive Power BI or Tableau retention dashboard.
- Build automated customer risk monitoring and retention alerts.
- Integrate customer feedback and support sentiment analysis.

---

## 🎓 Key Learnings

This project strengthened practical skills in:

- Integrating SQL databases with Python-based analytical workflows.
- Performing structured data cleaning and feature engineering.
- Conducting exploratory data analysis on multidimensional customer datasets.
- Developing business-focused customer and revenue KPIs.
- Identifying churn patterns across subscription and geographic segments.
- Converting analytical results into actionable business recommendations.
- Communicating findings through executive-level reporting.

---

## 👨‍💻 Author

**Kifayat Sayed**

AI Engineer · Data Scientist

Interested in building data-driven solutions across customer intelligence, healthcare analytics, financial intelligence, and applied machine learning.

- **LinkedIn:** [linkedin.com/in/kifayat-sayed](https://linkedin.com/in/kifayat-sayed)

---

<p align="center">
  <strong>From Customer Data to Customer Intelligence.</strong>
  <br/>
  <sub>Understanding churn. Protecting revenue. Building better retention strategies.</sub>
</p>
