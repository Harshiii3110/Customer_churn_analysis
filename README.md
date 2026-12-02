::: {align="center"}
# Customer Churn Analysis & Exploration

**Understanding customer attrition through exploratory data analysis**

```{=html}
<p>
```
`<img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white" alt="Python">`{=html}
`<img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white" alt="Pandas">`{=html}
`<img src="https://img.shields.io/badge/Seaborn-Visualization-4C72B0" alt="Seaborn">`{=html}
`<img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter">`{=html}
`<img src="https://img.shields.io/badge/Project-Completed-2E8B57" alt="Project completed">`{=html}
```{=html}
</p>
```
:::

------------------------------------------------------------------------

## Project Overview

Why do some customers stay while others leave?

This project explores customer churn in a telecommunications dataset and
looks for patterns across customer tenure, contract type, billing,
payment methods, and subscribed services. The aim is to turn the data
into clear observations and practical ideas that a business could
investigate to improve customer retention.

This is an **exploratory data analysis (EDA)** project. It describes
patterns and associations in the dataset; it does not claim that any one
feature causes a customer to churn.

## At a Glance

  -----------------------------------------------------------------------
        Dataset size         Churn rate     Visualisations Main tools
  ------------------ ------------------ ------------------ --------------
     7,043 customers             26.54% 12 high-resolution Python,
                                                    charts Pandas,
                                                           Matplotlib,
                                                           Seaborn

  -----------------------------------------------------------------------

## Table of Contents

-   [Project Objectives](#project-objectives)
-   [Dataset](#dataset)
-   [Tools and Libraries](#tools-and-libraries)
-   [Data Preparation](#data-preparation)
-   [Analysis and Visualisations](#analysis-and-visualisations)
-   [Key Findings](#key-findings)
-   [Business Recommendations](#business-recommendations)
-   [Repository Structure](#repository-structure)
-   [Run the Project](#run-the-project)
-   [Conclusion](#conclusion)

## Project Objectives

-   Inspect the dataset and understand its structure and distributions.
-   Check for missing values, blank entries, and duplicate records.
-   Explore how tenure, monthly charges, total charges, and contract
    type relate to churn.
-   Compare churn rates across customer and service categories.
-   Present findings through readable charts and explain the business
    relevance of each analysis.

## Dataset

This project uses the **IBM Telco Customer Churn** dataset.

-   **Rows:** 7,043 customer records
-   **Columns:** 21
-   **Target:** `Churn` (`Yes` or `No`)
-   **Information included:** customer demographics, account details,
    subscribed services, contract type, payment method, and billing
    amounts.

**Dataset source:** [IBM Telco Customer Churn
repository](https://github.com/IBM/telco-customer-churn-on-icp4d)

The CSV is not required to be committed to this repository. Download it
from the source above and place it in the location described in [Run the
Project](#run-the-project).

## Tools and Libraries

-   **Python** --- analysis workflow
-   **Pandas** --- data loading, cleaning, grouping, and summaries
-   **NumPy** --- numerical operations
-   **Matplotlib** --- chart creation
-   **Seaborn** --- statistical visualisation
-   **Google Colab / Jupyter Notebook** --- interactive analysis

## Data Preparation

The initial checks identified 11 blank entries in `TotalCharges`. Pandas
did not initially count these blank strings as null values, so the text
values were stripped and the column was converted to numeric.

All 11 affected records had `tenure = 0`. For this analysis, their blank
`TotalCharges` values were replaced with `0`. This is a documented
preparation assumption based on those records.

After preparation:

-   The dataset remained at **7,043 rows and 21 columns**.
-   No customer records were removed.
-   No completely duplicated rows or duplicate customer IDs were found.
-   No missing values remained in the cleaned working dataset.
-   `TotalCharges` was converted to a numeric data type.
-   The original data was retained separately as `df_raw` in the
    notebook.

## Analysis and Visualisations

The notebook works through the following analyses:

1.  Dataset inspection and statistical profiling.
2.  Missing-value, blank-value, and duplicate checks.
3.  Numerical feature distributions for tenure, monthly charges, and
    total charges.
4.  Overall customer churn distribution.
5.  Contract-wise churn rate comparison.
6.  Tenure, monthly charges, and total charges compared by churn status.
7.  Pearson correlation heatmap for numerical features.
8.  Churn-rate comparisons across internet service, payment method,
    online security, technical support, paperless billing, and other
    customer characteristics.
9.  Churn rates across customer tenure groups.

### 1. Overall Customer Churn

![Customer churn distribution](images/customer_churn_distribution.png)

Of the 7,043 customers, **1,869 (26.54%)** churned and **5,174
(73.46%)** stayed.

### 2. Contract Type and Churn

![Contract-wise churn rate](images/contract_wise_churn_rate.png)

  Contract type      Customers   Churned   Churn rate
  ---------------- ----------- --------- ------------
  Month-to-month         3,875     1,655   **42.71%**
  One year               1,473       166       11.27%
  Two year               1,695        48        2.83%

Month-to-month customers had the highest observed churn rate among the
three contract categories.

### 3. Customer Tenure

![Tenure by churn status](images/tenure_by_churn.png)

  Customer group      Median tenure
  ----------------- ---------------
  Retained (`No`)         38 months
  Churned (`Yes`)         10 months

Customers who churned generally had shorter subscription histories in
this dataset.

### 4. Monthly Charges

![Monthly charges by churn status](images/monthly_charges_by_churn.png)

  Customer group      Median monthly charges
  ----------------- ------------------------
  Retained (`No`)                      64.43
  Churned (`Yes`)                      79.65

Churned customers had higher median monthly charges. The distributions
overlap, so monthly charges alone do not explain churn.

### 5. Total Charges

![Total charges by churn status](images/total_charges_by_churn.png)

  Customer group      Median total charges
  ----------------- ----------------------
  Retained (`No`)                 1,679.53
  Churned (`Yes`)                   703.55

Retained customers had higher median accumulated charges, which should
be interpreted alongside their longer tenure.

### 6. Numerical Feature Correlations

![Numerical correlation
heatmap](images/numerical_correlation_heatmap.png)

  Feature pair                            Pearson correlation
  ------------------------------------- ---------------------
  Tenure and `TotalCharges`                          **0.83**
  `MonthlyCharges` and `TotalCharges`                **0.65**
  Tenure and `MonthlyCharges`                            0.25

The strongest positive linear relationship in this heatmap is between
tenure and total charges. The heatmap covers numerical features; it does
not calculate correlation with the categorical `Churn` target.

### 7. Categorical Features

![Categorical feature churn
analysis](images/categorical_feature_churn_analysis.png)

Some of the higher category-level churn rates were:

  Customer category            Churn rate
  -------------------------- ------------
  Electronic check payment     **45.29%**
  Month-to-month contract      **42.71%**
  Fiber optic internet         **41.89%**
  No online security           **41.77%**
  Senior citizen               **41.68%**
  No technical support         **41.64%**

These are separate category-wise comparisons. They are not independent
effects, and some categories may overlap across the same customers.

### 8. Churn Across Tenure Groups

![Churn rate across tenure groups](images/tenure_group_churn.png)

  Tenure group      Customers   Churned   Churn rate
  --------------- ----------- --------- ------------
  0--12 months          2,186     1,037   **47.44%**
  13--24 months         1,024       294       28.71%
  25--48 months         1,594       325       20.39%
  49--72 months         2,239       213        9.51%

The first 12 months had the highest observed churn rate among the tenure
groups.

### Other Exported Charts

The `images/` folder and `Customer_Churn_Visualizations.zip` also
include:

-   `numerical_feature_distributions.png`
-   `tenure_churn_comparison.png`
-   `monthly_charges_churn_comparison.png`
-   `total_charges_churn_comparison.png`

## Key Findings

-   The overall churn rate in the dataset is **26.54%**.
-   Month-to-month contracts have a much higher observed churn rate
    (**42.71%**) than two-year contracts (**2.83%**).
-   Electronic-check users have the highest churn rate among the payment
    categories (**45.29%**).
-   Fiber optic customers have a churn rate of **41.89%**.
-   Churned customers have a median tenure of **10 months**, compared
    with **38 months** for retained customers.
-   The first 12 months have the highest churn rate across the tenure
    groups (**47.44%**).
-   Churned customers have higher median monthly charges, while retained
    customers have higher median total charges.

## Business Recommendations

The patterns suggest several areas a telecom business could investigate:

1.  **Support new customers:** Strengthen onboarding and check in with
    customers during their first year.
2.  **Understand contract choices:** Explore why month-to-month
    customers leave more often and consider suitable longer-term plan
    benefits.
3.  **Review payment experience:** Investigate billing or payment
    friction among electronic-check users.
4.  **Listen to fiber optic customers:** Review service quality,
    customer feedback, and perceived value.
5.  **Make support services accessible:** Explain the value of technical
    support and online security clearly.
6.  **Review pricing and value:** Understand whether higher monthly
    charges align with customers' expectations and service usage.

These are recommendations for further business investigation, not proven
interventions. The analysis is descriptive and does not establish
causation.

## Repository Structure

``` text
Customer_churn_analysis/
├── README.md
├── requirements.txt
├── Customer_churn_analysis.ipynb
├── Customer_Churn_Visualizations.zip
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

## Run the Project

### Option 1: Google Colab

1.  Download or open `Customer_churn_analysis.ipynb`.
2.  Download the CSV from the [IBM dataset
    repository](https://github.com/IBM/telco-customer-churn-on-icp4d).
3.  Upload the CSV to your Colab session.
4.  Ensure the file is available at `/content/Telco-Customer-Churn.csv`,
    matching the path used in the notebook.
5.  Run the cells in order.

### Option 2: Run Locally

1.  Clone or download this repository.

2.  Install the dependencies:

    ``` bash
    pip install -r requirements.txt
    ```

3.  Download `Telco-Customer-Churn.csv` from the IBM source.

4.  Place the CSV where the notebook expects it, or update `file_path`
    in the data-loading cell.

5.  Open the notebook:

    ``` bash
    jupyter notebook Customer_churn_analysis.ipynb
    ```

6.  Run the notebook cells in order.

## Conclusion

This project uses exploratory data analysis to understand how customer
churn varies across contract types, tenure groups, payment methods,
billing patterns, and subscribed services. The clearest patterns in this
dataset include higher churn among month-to-month customers,
electronic-check users, and customers in their first year.

The analysis provides a descriptive starting point for
customer-retention planning. Further statistical testing and
multivariable analysis would be needed to estimate the independent
contribution of each feature and assess potential interventions.

------------------------------------------------------------------------

*Project: Customer Churn Analysis & Exploration*\
*Notebook: `Customer_churn_analysis.ipynb`*
