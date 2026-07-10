# 📊 Telecom Customer Churn Analysis

A data-driven exploratory analysis identifying the key drivers of customer churn in a telecom business, uncovering high-risk customer segments, and translating findings into actionable retention strategies.

---

## Overview

Customer churn directly impacts revenue, customer lifetime value, and acquisition costs in the telecommunications industry. This project analyzes **7,043 customer records across 33 features** to identify why customers leave, which segments are most at risk, and what the business can do about it.

## Key Business Questions

- How significant is customer churn, and what is its impact on the business?
- Which customer segments are at the highest risk of churn?
- Which telecom services are most strongly associated with retention vs. churn?
- How do account characteristics (contract, tenure) influence churn behavior?
- How do pricing and payment behavior affect customer attrition?

## Tools Used

`Python` · `Pandas` · `Matplotlib` · `Jupyter Notebook`

---

## Methodology

1. **Data Understanding** — Assessed structure, types, and scope of 7,043 customer records
2. **Data Cleaning** — Corrected data types, handled missing values, removed constant/unusable columns, validated categorical fields
3. **Exploratory Analysis** — Examined churn across demographics, subscribed services, account characteristics, and pricing behavior
4. **Synthesis** — Consolidated findings into a high-risk customer profile and business recommendations

---

## Key Results

**Overall churn rate:** ~26.5% of customers have churned — a significant retention challenge for the business.

The analysis found that churn is driven primarily by **service quality, contract structure, payment behavior, and customer lifecycle stage** — not by demographics such as gender.

### 🌐 Internet Service

![Internet Service Churn](IS.jpeg)

Fiber Optic customers churn at **41.89%**, more than double the rate of DSL customers. This points to potential gaps in service quality, pricing, or customer expectations for the Fiber tier, making it a priority area for service improvement.

### 📄 Contract Type

![Contract Type Churn](CONTRACT.jpeg)

Contract length is the **strongest predictor of retention** in the dataset. Month-to-month customers churn at **42.71%**, while customers on one- and two-year contracts churn far less. Longer commitments clearly correlate with loyalty, making contract migration incentives a high-leverage retention lever.

### 💳 Payment Method

![Payment Method Churn](PM.jpeg)

Customers paying by **Electronic Check churn at the highest rate (45.29%)**, notably higher than customers using automatic payment methods like bank transfer or credit card autopay. Shifting customers toward automatic payments could reduce friction and improve retention.

### 💰 Monthly Charges

![Monthly Charges Churn](MONTH.jpeg)

Customers who churn tend to pay **higher monthly charges** than customers who stay, suggesting price sensitivity plays a meaningful role — especially when it isn't offset by perceived value from support or security services.

### ⏳ Customer Tenure

![Tenure Churn](TM.jpeg)

Churn is heavily concentrated among **new customers**, and drops steadily the longer a customer stays. This makes the early months of the customer lifecycle the most critical window for proactive engagement.

---

## High-Risk Customer Profile

Based on the combined findings, the customers most likely to churn share this profile:

- Subscribed to **Fiber Optic Internet**
- On a **month-to-month contract**
- Paying via **Electronic Check**
- Incurring **higher-than-average monthly charges**
- **Low tenure** (relatively new customers)

Customers who additionally lack Online Security, Tech Support, Online Backup, or Device Protection show consistently higher churn as well — these support/protection services appear to increase customer "stickiness" more than entertainment services like Streaming TV or Streaming Movies do.

## Business Recommendations

- **Encourage contract migration** — offer incentives for month-to-month customers to move to annual plans
- **Improve the Fiber Optic experience** — investigate service quality and pricing concerns driving its high churn rate
- **Promote automatic payment methods** — reduce reliance on Electronic Check
- **Strengthen onboarding** — concentrate retention efforts in a customer's first few months
- **Bundle protective services** — Online Security, Tech Support, and Backup show real retention value and are underutilized
- **Target high-paying customers** with personalized pricing, loyalty rewards, or value-added service bundles

---

## Files in This Repository

| File | Description |
|---|---|
| `telecom_churn_analysis.ipynb` | Full analysis notebook |
| `Telco_customer_churn.xlsx` | Source dataset |
| `IS.jpeg`, `CONTRACT.jpeg`, `PM.jpeg`, `MONTH.jpeg`, `TM.jpeg` | Summary chart images referenced above |

## Dataset

IBM Telco Customer Churn dataset — 7,043 customers, 33 features, sourced from the publicly available IBM sample dataset.

---

*This analysis focuses on exploratory data analysis and business insight generation. A predictive modeling phase (churn classification) is a natural next step for future work.*
