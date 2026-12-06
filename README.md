 <div align="center">

# Customer Churn Analysis & Exploration

### Understanding Customer Attrition Through Statistical Analysis and Data Visualization

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical_Computing-013243?logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical_Visualization-4C72B0)
![Google Colab](https://img.shields.io/badge/Google_Colab-Notebook-F9AB00?logo=googlecolab&logoColor=white)
![Project Type](https://img.shields.io/badge/Project_Type-Exploratory_Data_Analysis-purple)
![Visualizations](https://img.shields.io/badge/Visualizations-12-blue)
![Status](https://img.shields.io/badge/Status-Completed-success)

</div>

---

## Project Overview

**Why do some customers stay while others leave?**

Customer churn is a major challenge for businesses, particularly in the telecommunications industry. When customers discontinue a service, businesses may lose recurring revenue and long-term customer relationships.

This project explores customer churn using the **IBM Telco Customer Churn dataset**. It examines customer demographics, subscription details, contract types, payment methods, service usage and billing patterns to identify characteristics associated with customer attrition.

The project follows an **Exploratory Data Analysis (EDA)** approach, transforming raw customer records into meaningful statistical observations, visual insights and practical customer-retention recommendations.

> **Project Scope:** This is a descriptive data analysis project. No predictive machine-learning model is trained. The identified relationships represent statistical associations and do not establish causation.

## Project Snapshot

| Project Detail | Description |
|---|---|
| Project Name | Customer Churn Analysis & Exploration |
| Domain | Telecommunications |
| Project Category | Exploratory Data Analysis |
| Dataset | IBM Telco Customer Churn |
| Original Records | 7,043 |
| Original Features | 21 |
| Target Variable | Churn |
| Retained Customers | 5,174 (73.46%) |
| Churned Customers | 1,869 (26.54%) |
| Exported Visualizations | 12 |
| Model Training | Not applicable |
| Train/Test Split | Not applicable |
| Notebook Environment | Google Colab / Jupyter Notebook |

## Table of Contents

1. [Project Objectives](#project-objectives)
2. [Dataset Description](#dataset-description)
3. [Tools and Technologies](#tools-and-technologies)
4. [Data Preparation and Cleaning](#data-preparation-and-cleaning)
5. [Exploratory Data Analysis](#exploratory-data-analysis)
6. [Key Findings](#key-findings)
7. [Business Recommendations](#business-recommendations)
8. [Project Structure](#project-structure)
9. [How to Run the Project](#how-to-run-the-project)
10. [Conclusion](#conclusion)

---

## Project Objectives

The primary objectives of this project are:

- Understand the dataset structure, dimensions, data types and feature distributions.
- Perform statistical profiling of numerical and categorical variables.
- Identify missing values, blank entries and duplicate records.
- Analyse customer tenure, monthly charges and total charges.
- Investigate the relationship between contract type and customer churn.
- Compare churn rates across customer demographics, payment methods and subscribed services.
- Examine numerical relationships using Pearson correlation analysis.
- Create clear, informative and high-resolution visualizations.
- Translate empirical findings into actionable customer-retention recommendations.

## Dataset Description

This project uses the **IBM Telco Customer Churn dataset**.

**Dataset Source:** [IBM Telco Customer Churn – GitHub](https://github.com/IBM/telco-customer-churn-on-icp4d)

The dataset contains customer information from a telecommunications company, including account details, subscribed services, billing information and churn status.

### Dataset Characteristics

| Characteristic | Value |
|---|---:|
| Total records | 7,043 |
| Original columns | 21 |
| Unique customer IDs | 7,043 |
| Churned customers | 1,869 |
| Retained customers | 5,174 |
| Target variable | Churn |

### Feature Categories

| Category | Features |
|---|---|
| Customer Information | customerID, gender, SeniorCitizen, Partner, Dependents |
| Account Information | tenure, Contract, PaperlessBilling, PaymentMethod |
| Service Information | PhoneService, MultipleLines, InternetService, OnlineSecurity, OnlineBackup, DeviceProtection, TechSupport, StreamingTV, StreamingMovies |
| Billing Information | MonthlyCharges, TotalCharges |
| Target Variable | Churn |

The `Churn` column represents whether a customer discontinued the service:

- `Yes` – Customer churned.
- `No` – Customer remained with the service.

The `customerID` column is retained for identification and validation but is not treated as a behavioural feature.

## Tools and Technologies

| Tool / Library | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation, cleaning and analysis |
| NumPy | Numerical operations and statistical calculations |
| Matplotlib | Chart creation and visualization |
| Seaborn | Statistical plots and relationship analysis |
| Google Colab | Cloud-based notebook execution |
| Jupyter Notebook | Interactive analysis and documentation |

---

## Data Preparation and Cleaning

Before conducting the exploratory analysis, the dataset was inspected to identify data-quality issues.

### Data Quality Assessment

The following checks were performed:

- Dataset dimensions and data types.
- Missing-value counts and percentages.
- Blank entries in numerical columns.
- Completely duplicated records.
- Duplicate customer identifiers.
- Numerical feature ranges and invalid values.
- Unique values in categorical features.

### Handling Blank Values in TotalCharges

The initial missing-value assessment reported zero conventional null values. However, further inspection identified **11 blank entries in the `TotalCharges` column**.

These were blank strings rather than standard null values.

On examining the affected records:

- All 11 customers had a tenure of 0 months.
- Their `TotalCharges` values were blank.
- Their churn status was `No`.

The blank strings were converted into numerical missing values and subsequently replaced with `0`, because the affected customers had zero months of tenure.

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
| TotalCharges data type after conversion | float64 |

The original dataset was preserved separately, and all cleaning operations were performed on a working copy.

No customer records were removed during the cleaning process.

---

## Exploratory Data Analysis

The analysis examines numerical and categorical customer characteristics to identify patterns associated with customer churn.

Each visualization is accompanied by observations and a business interpretation.

### 1. Customer Churn Distribution

![Customer Churn Distribution](images/customer_churn_distribution.png)

The dataset contains 7,043 customers.

| Churn Status | Number of Customers | Percentage |
|---|---:|---:|
| Retained (No) | 5,174 | 73.46% |
| Churned (Yes) | 1,869 | 26.54% |
| **Total** | **7,043** | **100%** |

**Key Observation**

Approximately 26.54% of customers discontinued the service, while 73.46% remained.

**Business Takeaway:** More than one in four customers in this dataset churned. This provides a baseline for evaluating customer-retention performance.

### 2. Distribution of Numerical Features

![Numerical Feature Distributions](images/numerical_feature_distributions.png)

The numerical features examined were:

- Tenure
- MonthlyCharges
- TotalCharges

| Feature | Mean | Median | Minimum | Maximum |
|---|---:|---:|---:|---:|
| Tenure | 32.37 | 29.00 | 0 | 72 |
| MonthlyCharges | 64.76 | 70.35 | 18.25 | 118.75 |
| TotalCharges | 2,279.73 | 1,394.55 | 0 | 8,684.80 |

**Key Observations**

- Customer tenure ranges from 0 to 72 months.
- Monthly charges vary considerably across customers.
- Total charges have a right-skewed distribution, with many customers having relatively low accumulated charges.

**Business Takeaway:** Customers have different subscription durations and billing patterns. Total charges should be interpreted alongside tenure because customers who stay longer have more time to accumulate charges.

### 3. Contract Type and Customer Churn

![Contract Wise Churn Rate](images/contract_wise_churn_rate.png)

| Contract Type | Total Customers | Churned Customers | Churn Rate |
|---|---:|---:|---:|
| Month-to-month | 3,875 | 1,655 | 42.71% |
| One year | 1,473 | 166 | 11.27% |
| Two year | 1,695 | 48 | 2.83% |

**Key Observation**

Month-to-month customers have the highest churn rate at 42.71%, while two-year contract customers have the lowest at 2.83%.

**Business Takeaway:** Contract type is an important characteristic associated with churn. Businesses could investigate the reasons behind higher attrition among month-to-month customers and evaluate suitable long-term retention benefits.

### 4. Customer Tenure by Churn Status

![Tenure by Churn Status](images/tenure_by_churn.png)

| Churn Status | Average Tenure | Median Tenure |
|---|---:|---:|
| Retained (No) | 37.57 months | 38 months |
| Churned (Yes) | 17.98 months | 10 months |

**Key Observations**

- Churned customers have shorter subscription histories on average.
- The median tenure of churned customers is 10 months, compared with 38 months for retained customers.
- Churned customers are more concentrated in the early stages of their subscriptions.

**Business Takeaway:** The early stages of the customer lifecycle deserve particular attention. Improving onboarding and monitoring new customers may help businesses identify potential retention issues.

### 5. Tenure Distribution: Churned vs Retained Customers

![Tenure Churn Comparison](images/tenure_churn_comparison.png)

**Key Observation**

Churned customers are more concentrated in the lower-tenure range, whereas retained customers are more widely distributed across longer subscription periods.

**Business Takeaway:** Customer retention should not be treated as a one-time activity. Businesses should monitor customer satisfaction throughout the subscription lifecycle, especially during the first year.

### 6. Monthly Charges by Churn Status

![Monthly Charges by Churn](images/monthly_charges_by_churn.png)

| Churn Status | Average Monthly Charges | Median Monthly Charges |
|---|---:|---:|
| Retained (No) | 61.27 | 64.43 |
| Churned (Yes) | 74.44 | 79.65 |

**Key Observations**

- Churned customers have higher average monthly charges than retained customers.
- The median monthly charge is 79.65 for churned customers and 64.43 for retained customers.

**Business Takeaway:** Higher monthly billing is associated with customer churn in this dataset. Businesses could review pricing plans, service value and customer expectations to understand possible sources of dissatisfaction.

### 7. Monthly Charges Distribution: Churned vs Retained

![Monthly Charges Churn Comparison](images/monthly_charges_churn_comparison.png)

**Key Observation**

Churned customers are more concentrated in higher monthly-charge ranges, although the two distributions overlap.

**Business Takeaway:** Monthly charges alone cannot explain customer churn. Pricing should be examined alongside contract type, subscribed services and customer tenure.

### 8. Total Charges by Churn Status

![Total Charges by Churn](images/total_charges_by_churn.png)

| Churn Status | Average Total Charges | Median Total Charges |
|---|---:|---:|
| Retained (No) | 2,549.91 | 1,679.53 |
| Churned (Yes) | 1,531.80 | 703.55 |

**Key Observations**

- Retained customers have higher average and median total charges.
- Churned customers have lower accumulated charges.

**Business Takeaway:** Total charges are closely related to the duration of a customer's subscription. They should be interpreted together with tenure rather than treated as an independent explanation for churn.

### 9. Total Charges Distribution: Churned vs Retained

![Total Charges Churn Comparison](images/total_charges_churn_comparison.png)

**Key Observation**

The total-charge distribution is strongly right-skewed. Retained customers generally show higher accumulated charges, while churned customers are more concentrated at lower total-charge values.

**Business Takeaway:** Lower accumulated charges among churned customers are consistent with their shorter subscription histories. Monitoring early customer activity may help businesses identify customers who leave before building a long-term relationship.

### 10. Correlation Analysis

![Numerical Correlation Heatmap](images/numerical_correlation_heatmap.png)

Pearson correlation was used to examine linear relationships among numerical features and the binary churn indicator.

The `ChurnFlag` variable was encoded as:

- `0` – Customer retained.
- `1` – Customer churned.

| Feature Pair | Pearson Correlation |
|---|---:|
| Tenure and TotalCharges | +0.83 |
| MonthlyCharges and TotalCharges | +0.65 |
| Tenure and MonthlyCharges | +0.25 |
| Tenure and ChurnFlag | -0.35 |
| MonthlyCharges and ChurnFlag | +0.19 |
| TotalCharges and ChurnFlag | -0.20 |
| SeniorCitizen and ChurnFlag | +0.15 |
| SeniorCitizen and MonthlyCharges | +0.22 |
| SeniorCitizen and TotalCharges | +0.10 |
| SeniorCitizen and Tenure | +0.02 |

**Key Observations**

- Tenure and TotalCharges have a strong positive correlation of 0.83.
- Tenure and ChurnFlag have a negative correlation of -0.35.
- MonthlyCharges and ChurnFlag have a weak positive correlation of 0.19.
- TotalCharges and ChurnFlag have a weak negative correlation of -0.20.
- SeniorCitizen and ChurnFlag have a weak positive correlation of 0.15.

**Business Takeaway:** Tenure has the strongest numerical association with churn among the features examined. Customers with longer subscription periods tend to have a lower likelihood of churn. Correlation indicates association, not causation. Contract type and other categorical features are examined separately.

### 11. Churn Across Categorical Features

![Categorical Feature Churn Analysis](images/categorical_feature_churn_analysis.png)

Churn rates were compared across customer and service categories.

Some important results are:

| Feature | Category | Churn Rate |
|---|---|---:|
| PaymentMethod | Electronic check | 45.29% |
| Contract | Month-to-month | 42.71% |
| InternetService | Fiber optic | 41.89% |
| OnlineSecurity | No | 41.77% |
| SeniorCitizen | Yes (1) | 41.68% |
| TechSupport | No | 41.64% |
| DeviceProtection | No | 39.13% |
| PaperlessBilling | Yes | 33.57% |
| Partner | No | 32.96% |
| Dependents | No | 31.28% |

**Key Observations**

- Electronic-check users have the highest churn rate among the payment-method categories.
- Fiber optic customers show a relatively high churn rate.
- Customers without online security and technical support have higher observed churn rates than customers with these services.
- Customers without partners or dependents also show higher churn rates.

**Business Takeaway:** Payment experience, service satisfaction and customer support are useful areas for further investigation. These category-level comparisons are descriptive and should not be interpreted as independent causal effects.

### 12. Churn Across Tenure Groups

![Tenure Group Churn Rate](images/tenure_group_churn.png)

Customers were divided into four tenure groups to examine how churn changes with subscription duration.

| Tenure Group | Total Customers | Churned Customers | Churn Rate |
|---|---:|---:|---:|
| 0–12 months | 2,186 | 1,037 | 47.44% |
| 13–24 months | 1,024 | 294 | 28.71% |
| 25–48 months | 1,594 | 325 | 20.39% |
| 49–72 months | 2,239 | 213 | 9.51% |

**Key Observations**

- Customers with 0–12 months of tenure have the highest churn rate at 47.44%.
- The churn rate decreases across the longer-tenure groups.
- Customers with 49–72 months of tenure have the lowest churn rate at 9.51%.

**Business Takeaway:** Nearly half of the customers in the first-year tenure group have churned. Early customer engagement, onboarding and support deserve particular attention.

---

## Key Findings

The major findings from the analysis are:

1. **Overall churn:** 26.54% of customers discontinued the service.
2. **Contract type:** Month-to-month customers have a churn rate of 42.71%, compared with 2.83% for two-year contract customers.
3. **Customer tenure:** Churned customers have a median tenure of 10 months, while retained customers have a median tenure of 38 months.
4. **Early customer attrition:** Customers with 0–12 months of tenure have the highest group-level churn rate at 47.44%.
5. **Monthly charges:** Churned customers have higher median monthly charges (79.65) than retained customers (64.43).
6. **Payment method:** Electronic-check users have a churn rate of 45.29%.
7. **Internet service:** Fiber optic customers have a churn rate of 41.89%.
8. **Support services:** Customers without online security and technical support show churn rates above 41%.
9. **Correlation:** Tenure has a negative correlation of -0.35 with the binary churn indicator.

## Business Recommendations

Based on the observed patterns, the following retention strategies could be explored.

### 1. Improve Early Customer Retention

- Strengthen the onboarding experience for new customers.
- Conduct customer check-ins during the first year.
- Identify early signs of dissatisfaction.
- Provide accessible customer support during the initial subscription period.

### 2. Review Contract Options

- Understand why month-to-month customers leave more frequently.
- Explore suitable benefits for customers considering longer-term subscriptions.
- Communicate contract options and benefits clearly.
- Evaluate loyalty programmes for long-term customers.

### 3. Investigate Payment Experience

- Review the payment journey for electronic-check users.
- Identify possible billing difficulties or payment friction.
- Make alternative payment options easy to understand.
- Investigate whether payment-related issues contribute to dissatisfaction.

### 4. Review Service Quality and Value

- Collect feedback from fiber optic customers.
- Investigate customer satisfaction and service expectations.
- Understand whether pricing aligns with perceived value.
- Review service-related complaints and recurring issues.

### 5. Improve Awareness of Support Services

- Explain the benefits of online security and technical support.
- Make support services accessible.
- Identify common service-related complaints.
- Explore whether customers understand the value of available support features.

> These recommendations are based on descriptive patterns in the dataset. Their effectiveness would need to be evaluated through further analysis and real-world testing.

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
    ├── numerical_feature_distributions.png
    ├── contract_wise_churn_rate.png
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
2. Download the dataset from the [IBM Telco Customer Churn source](https://github.com/IBM/telco-customer-churn-on-icp4d).
3. Upload `Telco-Customer-Churn.csv` into your Colab session.
4. Ensure the dataset path matches the path used in the notebook:

   ```python
   /content/Telco-Customer-Churn.csv
   ```

5. Execute the notebook cells in sequence.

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

Execute the notebook cells in sequence to reproduce the analysis and visualizations.

---

## Conclusion

This project explored customer churn patterns using the IBM Telco Customer Churn dataset, which contains 7,043 customer records and 21 original features.

The analysis covered dataset ingestion, statistical profiling, data-quality assessment, data cleaning, numerical and categorical feature analysis, correlation analysis and high-resolution visualization.

The findings highlight several noticeable patterns, particularly the higher churn rates among month-to-month contract customers, electronic-check users and customers in their first year of service.

By examining customer tenure, billing patterns, contract types and subscribed services, this project provides a clearer understanding of customer behaviour and identifies areas where businesses could investigate retention improvements.

The findings also provide a foundation for further work, such as statistical hypothesis testing, customer segmentation and predictive churn modelling.

---

<div align="center">

### Customer Churn Analysis & Exploration

*Turning customer data into meaningful business insights.*

</div>
