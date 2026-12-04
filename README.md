# Telecommunications Customer Churn Analysis
### Executive Business Intelligence & Customer Retention Case Study

**Project Focus:** Business Intelligence | Customer Analytics | Exploratory Data Analysis | Predictive Modeling

**Tools:** SAS Viya | SAS Model Studio | Statistical Analysis | Data Visualization | GitHub Pages

---

## Executive Summary

Customer retention is a critical business priority in the telecommunications industry. Acquiring new customers is not enough; organizations must understand the factors associated with customer attrition to identify opportunities to strengthen customer relationships and improve retention.

This project analyzes **7,043 telecommunications customer records** to identify patterns associated with customer churn, evaluate relationships between customer characteristics and retention, and compare predictive modeling approaches.

The analysis revealed substantial differences in churn across contract types, payment methods, internet services, and optional customer support offerings.

The objective was to translate customer data into actionable business intelligence that can help organizations better understand retention risks, prioritize customer engagement, and make data-informed decisions.

## Interactive Dashboard

**[View the Telecommunications Customer Churn Dashboard](https://wjackreece.github.io/telco-customer-churn-dashboard/)**

Explore the interactive dashboard to examine customer segments, churn patterns, analytical findings, and business implications.

## Key Business Findings

The exploratory analysis identified several customer characteristics associated with elevated churn.

| Customer Segment | Churn Rate |
|---|---:|
| Month-to-month contracts | 42.71% |
| Two-year contracts | 2.83% |
| Electronic check payments | 45.29% |
| Automatic credit card payments | 15.24% |
| Fiber optic internet | 41.89% |
| DSL internet | 18.96% |
| Without technical support | 41.64% |
| With technical support | 15.17% |
| Without online security | 41.77% |
| With online security | 14.61% |

### What the Findings Mean

Three business themes emerged:

1. **Contract Commitment:** Customers with month-to-month agreements exhibited substantially higher churn than customers with longer-term contracts.
2. **Payment Experience:** Electronic check customers demonstrated higher churn than customers using automatic credit card payments.
3. **Service Engagement:** Customers without technical support or online security exhibited substantially higher churn than customers subscribed to these services.

These patterns identify areas for further investigation and potential customer-retention initiatives. Individual churn rates overlap across customer characteristics and should not be interpreted as independent causes.

## Analytical Approach

The project followed a structured analytics process:

**1. Problem Framing & Data Preparation**
- Defined the customer-retention business problem.
- Reviewed 7,043 customer records and 21 variables.
- Assessed data quality, missing values, variable distributions, and data structure.

**2. Exploratory Data Analysis**
- Examined customer demographics, account characteristics, and service subscriptions.
- Compared churn across customer segments.
- Identified patterns and differences in customer retention.

**3. Statistical Analysis**
- Evaluated categorical relationships using Chi-square testing.
- Used Cramér's V to assess association strength.
- Investigated whether observed churn patterns warranted further analysis.

**4. Predictive Modeling**
- Compared Logistic Regression, Decision Trees, Random Forest, and Gradient Boosting.
- Evaluated model performance using Area Under the ROC Curve (AUC).
- Compared model results to assess their ability to distinguish between customers who churn and those who remain.

## Business Applications

The findings suggest several opportunities for telecommunications organizations:

- **Retention Strategy:** Investigate targeted engagement opportunities among month-to-month customers.
- **Payment Experience:** Evaluate payment preferences, potential friction, and opportunities to encourage automatic payment adoption.
- **Service Adoption:** Explore whether improved awareness and adoption of technical support and online security services could strengthen customer relationships.
- **Customer Segmentation:** Use customer characteristics and predictive insights to inform retention prioritization.
- **Performance Measurement:** Establish measurable retention initiatives and evaluate their outcomes through a structured 90-day pilot.

These are proposed business applications, not proven causal interventions. Their effectiveness would require further testing and measurement.

## Technology & Tools

| Technology | Application |
|---|---|
| SAS Viya | Data exploration and statistical analysis |
| SAS Model Studio | Predictive modeling and model comparison |
| SQL / Data Analysis Concepts | Structured data investigation |
| Statistical Methods | Chi-square testing and Cramér's V |
| Data Visualization | Communicating analytical findings |
| GitHub Pages | Interactive project presentation |

## Project Outcomes

This project demonstrates the application of analytics across the business decision-making process:

- Translating a business problem into an analytical approach.
- Evaluating data quality and identifying meaningful customer patterns.
- Applying statistical methods to investigate relationships.
- Comparing predictive modeling approaches.
- Communicating analytical findings through visualizations.
- Converting data-driven observations into practical business recommendations.

**The central takeaway:** Customer churn is not evenly distributed across the customer base. Understanding where retention challenges are concentrated gives organizations a stronger foundation for targeted investigation, customer engagement, and informed decision-making.

---

### Project Information

**Project Type:** University Applied Analytics Case Study  
**Coursework:** Problem Framing, Exploratory Data Analysis & Predictive Modeling  
**Dataset:** Telecommunications Customer Churn (7,043 records)  
**Analytical Platform:** SAS Viya  
**Presentation:** Interactive GitHub Pages Dashboard

*This project was developed for academic and portfolio demonstration purposes. Findings reflect the supplied dataset and should not be interpreted as causal conclusions or guarantees of future customer behavior.*
