
<div align="center">

# Customer Churn Analysis & Exploration

### Understanding customer attrition through exploratory data analysis

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical_Computing-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical_Visualization-4C72B0)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

</div>

---

## Project Overview

**Why do some customers stay while others leave?**

Customer churn is an important challenge for businesses, especially in the telecommunications industry. Understanding why customers discontinue a service can help businesses improve customer satisfaction and retention.

This project explores customer churn using the IBM Telco Customer Churn dataset. It examines customer behaviour, subscription details, contract types, payment methods and billing patterns to identify factors associated with customer attrition.

The objective is to transform raw customer data into meaningful observations and practical business insights through Exploratory Data Analysis (EDA).

> This project focuses on descriptive analysis. The observed relationships indicate patterns and associations, not proven causes of customer churn.

## Project Snapshot

| Project Detail | Description |
|---|---|
| Project Name | Customer Churn Analysis & Exploration |
| Domain | Telecommunications |
| Analysis Type | Exploratory Data Analysis |
| Dataset | IBM Telco Customer Churn |
| Total Records | 7,043 |
| Total Columns | 21 |
| Target Variable | Churn |
| Overall Churn Rate | 26.54% |
| Visualisations | 12 exported charts |

## Table of Contents

1. [Project Objectives](#project-objectives)
2. [Dataset Description](#dataset-description)
3. [Tools and Technologies](#tools-and-technologies)
4. [Data Preparation](#data-preparation)
5. [Exploratory Data Analysis](#exploratory-data-analysis)
6. [Key Findings](#key-findings)
7. [Business Recommendations](#business-recommendations)
8. [Project Structure](#project-structure)
9. [How to Run the Project](#how-to-run-the-project)
10. [Conclusion](#conclusion)

---

## Project Objectives

The main objectives of this project are:

- Understand the dataset structure, dimensions and feature distributions.
- Perform statistical profiling of numerical and categorical variables.
- Identify missing values, blank entries and duplicate records.
- Analyse the relationship between customer tenure, monthly charges, total charges, contract type and churn.
- Compare churn rates across different customer and service categories.
- Create clear and informative visualisations to communicate findings.
- Translate analytical observations into actionable customer-retention recommendations.

## Dataset Description

This project uses the **IBM Telco Customer Churn dataset**.

**Dataset Source:** [IBM Telco Customer Churn – GitHub](https://github.com/IBM/telco-customer-churn-on-icp4d)

### Dataset Characteristics

| Characteristic | Value |
|---|---:|
| Number of records | 7,043 |
| Number of columns | 21 |
| Numerical columns | 3 initially identified |
| Target variable | Churn |
| Unique customer IDs | 7,043 |
| Churned customers | 1,869 |
| Retained customers | 5,174 |

### Feature Categories

| Category | Features |
|---|---|
| Customer Information | customerID, gender, SeniorCitizen, Partner, Dependents |
| Account Information | tenure, Contract, PaperlessBilling, PaymentMethod |
| Service Information | PhoneService, MultipleLines, InternetService, OnlineSecurity, OnlineBackup, DeviceProtection, TechSupport, StreamingTV, StreamingMovies |
| Billing Information | MonthlyCharges, TotalCharges |
| Target | Churn |

The `Churn` column represents whether a customer has discontinued the service:

- `Yes` – Customer churned.
- `No` – Customer remained with the service.

The customer identifier is retained for reference but is not treated as a behavioural feature.

## Tools and Technologies

| Tool / Library | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Google Colab | Notebook execution environment |
| Jupyter Notebook | Interactive analysis and documentation |

## Data Preparation

Before performing the analysis, the dataset was inspected for data-quality issues.

### Data Quality Checks

- Checked dataset dimensions and data types.
- Examined numerical and categorical distributions.
- Identified missing and blank values.
- Checked for completely duplicated records.
- Verified customer ID uniqueness.
- Validated numerical feature ranges.
- Examined unique categories in the target variable.

### Handling Blank Values

The initial missing-value check reported zero null values. However, further inspection identified **11 blank entries in the `TotalCharges` column**.

These entries were blank strings rather than conventional null values.

On inspecting the affected records:

- All 11 customers had a tenure of 0 months.
- Their `TotalCharges` values were blank.
- Their churn status was `No`.

The blank entries were converted to numeric missing values and subsequently replaced with `0`, based on the zero-tenure records.

### Data Cleaning Results

| Data Quality Check | Result |
|---|---:|
| Original records | 7,043 |
| Original columns | 21 |
| Blank TotalCharges entries | 11 |
| Completely duplicated rows | 0 |
| Duplicate customer IDs | 0 |
| Records after cleaning | 7,043 |
| Missing values after cleaning | 0 |

The original dataset was preserved separately, and cleaning was performed on a working copy.

The `TotalCharges` column was converted from an object data type to `float64` for numerical analysis.

---

## Exploratory Data Analysis

The analysis was performed across numerical and categorical features to understand customer behaviour and identify patterns associated with churn.

### 1. Customer Churn Distribution

![Customer Churn Distribution](images/customer_churn_distribution.png)

The dataset contains 7,043 customers.

| Churn Status | Number of Customers | Percentage |
|---|---:|---:|
| Retained (No) | 5,174 | 73.46% |
| Churned (Yes) | 1,869 | 26.54% |
| Total | 7,043 | 100% |

**Observation:**

Approximately 26.54% of customers discontinued the service, while 73.46% remained.

This provides an overall view of customer attrition in the dataset.

### 2. Distribution of Numerical Features

![Numerical Feature Distributions](images/numerical_feature_distributions.png)

The numerical features examined were:

- Tenure
- Monthly Charges
- Total Charges

| Feature | Mean | Median | Minimum | Maximum |
|---|---:|---:|---:|---:|
| Tenure | 32.37 | 29.00 | 0 | 72 |
| MonthlyCharges | 64.76 | 70.35 | 18.25 | 118.75 |
| TotalCharges | 2,279.73 | 1,394.55 | 0 | 8,684.80 |

**Observations:**

- Customer tenure ranges from 0 to 72 months.
- Monthly charges vary considerably across customers.
- Total charges show a right-skewed distribution, with many customers having relatively low accumulated charges.

### 3. Contract Type and Customer Churn

![Contract Wise Churn Rate](images/contract_wise_churn_rate.png)

Contract type shows a noticeable difference in churn rates.

| Contract Type | Total Customers | Churned Customers | Churn Rate |
|---|---:|---:|---:|
| Month-to-month | 3,875 | 1,655 | 42.71% |
| One year | 1,473 | 166 | 11.27% |
| Two year | 1,695 | 48 | 2.83% |

**Observation:**

Month-to-month customers have the highest churn rate at 42.71%, while two-year contract customers have the lowest at 2.83%.

This suggests that contract type is an important factor to investigate when studying customer retention.

### 4. Customer Tenure by Churn Status

![Tenure by Churn Status](images/tenure_by_churn.png)

The distribution of customer tenure was compared between retained and churned customers.

| Churn Status | Average Tenure | Median Tenure |
|---|---:|---:|
| Retained (No) | 37.57 months | 38 months |
| Churned (Yes) | 17.98 months | 10 months |

**Observation:**

Customers who churned generally had shorter subscription histories than customers who remained.

The difference in median tenure is particularly noticeable:

- Retained customers: 38 months.
- Churned customers: 10 months.

This highlights the importance of understanding customer behaviour during the early stages of the subscription.

### 5. Tenure Distribution: Churned vs Retained Customers

![Tenure Churn Comparison](images/tenure_churn_comparison.png)

The overlapping distributions provide another view of tenure across the two churn categories.

**Observation:**

Churned customers are more concentrated in the lower-tenure range, whereas retained customers are more widely distributed across longer subscription periods.

### 6. Monthly Charges by Churn Status

![Monthly Charges by Churn](images/monthly_charges_by_churn.png)

| Churn Status | Average Monthly Charges | Median Monthly Charges |
|---|---:|---:|
| Retained (No) | 61.27 | 64.43 |
| Churned (Yes) | 74.44 | 79.65 |

**Observation:**

Customers who churned had higher average and median monthly charges compared with retained customers.

This suggests that pricing, service value and customer expectations are worth investigating further.

### 7. Monthly Charges Distribution: Churned vs Retained

![Monthly Charges Churn Comparison](images/monthly_charges_churn_comparison.png)

The distributions show how monthly charges vary across the two customer groups.

**Observation:**

Churned customers are more concentrated in higher monthly-charge ranges, although the distributions overlap.

Monthly charges alone cannot explain customer churn.

### 8. Total Charges by Churn Status

![Total Charges by Churn](images/total_charges_by_churn.png)

| Churn Status | Average Total Charges | Median Total Charges |
|---|---:|---:|
| Retained (No) | 2,549.91 | 1,679.53 |
| Churned (Yes) | 1,531.80 | 703.55 |

**Observation:**

Retained customers have higher average and median total charges.

This pattern should be interpreted alongside customer tenure because customers who stay longer have more time to accumulate charges.

### 9. Total Charges Distribution: Churned vs Retained

![Total Charges Churn Comparison](images/total_charges_churn_comparison.png)

**Observation:**

The total-charge distribution is strongly right-skewed. Retained customers generally show higher accumulated charges, while churned customers are more concentrated at lower total-charge values.

### 10. Correlation Analysis

![Numerical Correlation Heatmap](images/numerical_correlation_heatmap.png)

A Pearson correlation heatmap was generated to examine the linear relationships between numerical features.

| Feature Pair | Correlation |
|---|---:|
| Tenure and TotalCharges | 0.83 |
| MonthlyCharges and TotalCharges | 0.65 |
| Tenure and MonthlyCharges | 0.25 |
| SeniorCitizen and MonthlyCharges | 0.22 |
| SeniorCitizen and TotalCharges | 0.10 |
| SeniorCitizen and Tenure | 0.02 |

**Observations:**

- Tenure and TotalCharges have a strong positive correlation of 0.83.
- MonthlyCharges and TotalCharges have a positive correlation of 0.65.
- Tenure and MonthlyCharges have a relatively weak positive correlation of 0.25.

The strongest relationship is between tenure and total charges, which is consistent with the accumulation of charges over time.

### 11. Churn Across Categorical Features

![Categorical Feature Churn Analysis](images/categorical_feature_churn_analysis.png)

Churn rates were compared across different customer and service categories.

Some important results are:

| Feature | Category | Churn Rate |
|---|---|---:|
| PaymentMethod | Electronic check | 45.29% |
| Contract | Month-to-month | 42.71% |
| InternetService | Fiber optic | 41.89% |
| OnlineSecurity | No | 41.77% |
| SeniorCitizen | 1 | 41.68% |
| TechSupport | No | 41.64% |
| DeviceProtection | No | 39.13% |
| PaperlessBilling | Yes | 33.57% |
| Partner | No | 32.96% |
| Dependents | No | 31.28% |

**Observations:**

- Electronic-check users have the highest churn rate among the payment-method categories.
- Fiber optic customers show a relatively high churn rate.
- Customers without online security and technical support have higher observed churn rates than customers with these services.
- Customers without partners or dependents also show higher churn rates.

These category-level comparisons are descriptive and should not be interpreted as independent causal effects.

### 12. Churn Across Tenure Groups

![Tenure Group Churn Rate](images/tenure_group_churn.png)

Customers were divided into four tenure groups to examine how churn changes with subscription duration.

| Tenure Group | Total Customers | Churned Customers | Churn Rate |
|---|---:|---:|---:|
| 0–12 months | 2,186 | 1,037 | 47.44% |
| 13–24 months | 1,024 | 294 | 28.71% |
| 25–48 months | 1,594 | 325 | 20.39% |
| 49–72 months | 2,239 | 213 | 9.51% |

**Observation:**

The highest churn rate occurs in the first 12 months of the customer relationship.

The churn rate decreases across the longer-tenure groups, indicating that early customer retention deserves particular attention.

---

## Key Findings

The major findings from the analysis are:

1. **Overall churn:** 26.54% of customers in the dataset discontinued the service.
2. **Contract type:** Month-to-month customers have a churn rate of 42.71%, compared with 2.83% for two-year contracts.
3. **Customer tenure:** Churned customers have a median tenure of 10 months, while retained customers have a median tenure of 38 months.
4. **Early customer attrition:** Customers with 0–12 months of tenure have the highest group-level churn rate at 47.44%.
5. **Monthly charges:** Churned customers have higher median monthly charges (79.65) than retained customers (64.43).
6. **Payment method:** Electronic-check users have a churn rate of 45.29%.
7. **Internet service:** Fiber optic customers have a churn rate of 41.89%.
8. **Customer support services:** Customers without online security and technical support show higher observed churn rates.

## Business Recommendations

Based on the observed patterns, the following areas could be explored by a telecommunications business:

### 1. Improve Early Customer Retention

- Strengthen the onboarding experience for new customers.
- Conduct customer check-ins during the first year.
- Identify early signs of dissatisfaction.

### 2. Review Contract Options

- Understand why month-to-month customers leave more frequently.
- Explore suitable benefits for longer-term subscriptions.
- Communicate contract options and benefits clearly.

### 3. Investigate Payment Experience

- Review the payment journey for electronic-check users.
- Identify possible billing difficulties or payment friction.
- Make alternative payment options easy to understand.

### 4. Review Service Quality and Value

- Collect feedback from fiber optic customers.
- Investigate customer satisfaction and service expectations.
- Understand whether pricing aligns with perceived value.

### 5. Improve Awareness of Support Services

- Explain the benefits of online security and technical support.
- Make support services accessible.
- Identify common service-related complaints.

These recommendations are based on descriptive patterns in the dataset. Their effectiveness would need to be evaluated through further analysis and real-world testing.

---

## Project Structure

```text
Customer_churn_analysis/
│
├── README.md
├── requirements.txt
├── Customer_churn_analysis.ipynb
├── Customer_Churn_Visualizations.zip
│
└── images/
    ├── customer_churn_distribution.png
    ├── contract_wise_churn_rate.png
    ├── numerical_feature_distributions.png
    ├── tenure_by_churn.png
    ├── tenure_churn_comparison.png
    ├── monthly_charges_by_churn.png
    ├── monthly_charges_churn_comparison.png
    ├── total_charges_by_churn.png
    ├── total_charges_churn_comparison.png
    ├── numerical_correlation_heatmap.png
    ├── categorical_feature_churn_analysis.png
    └── tenure_group_churn.png
```

## How to Run the Project

### Option 1: Google Colab

1. Open the `Customer_churn_analysis.ipynb` notebook in Google Colab.
2. Download the dataset from the IBM source.
3. Upload `Telco-Customer-Churn.csv` into your Colab session.
4. Ensure the file path matches the path used in the notebook:

   `/content/Telco-Customer-Churn.csv`

5. Execute the notebook cells in order.

### Option 2: Run Locally

**Step 1: Clone the repository**

```bash
git clone https://github.com/Harshiii3110/Customer_churn_analysis.git
```

**Step 2: Navigate to the project folder**

```bash
cd Customer_churn_analysis
```

**Step 3: Install the required libraries**

```bash
pip install -r requirements.txt
```

**Step 4: Download the dataset**

Download `Telco-Customer-Churn.csv` from the IBM dataset source and place it where the notebook expects it. Alternatively, update the `file_path` variable in the notebook.

**Step 5: Open Jupyter Notebook**

```bash
jupyter notebook Customer_churn_analysis.ipynb
```

**Step 6: Run the notebook**

Execute the cells in sequence to reproduce the analysis and visualisations.

---

## Conclusion

This project explores customer churn through statistical profiling, data cleaning and exploratory data analysis.

The analysis highlights several noticeable patterns, particularly the higher churn rates among month-to-month contract customers, electronic-check users and customers in their first year of service.

By examining customer tenure, billing patterns, contract types and subscribed services, the project provides a clearer understanding of customer behaviour and identifies areas where businesses could investigate retention improvements.

The findings provide a foundation for further work, such as statistical hypothesis testing, customer segmentation and predictive churn modelling.

---

<div align="center">

**Customer Churn Analysis & Exploration**

*Turning customer data into meaningful business insights.*

</div>
