# **Telecom Customer Churn Analysis**

## **Project Overview**


Customer churn is a critical business problem for subscription-based companies, especially in the telecommunications industry. This project focuses on analyzing customer behaviour and building a predictive model to identify customers who are likely to churn. Using a real-world telecom dataset, the project applies data cleaning, exploratory data analysis (EDA), and a Logistic Regression Model to understand churn drivers and provide actionable business recommendations.

## **Dataset**

Source:
https://lnkd.in/erDSyNV7


### **Description**

The dataset contains 7,043 rows and 21 original columns covering demographic, account, and service-related information. After one-hot encoding categorical variables, the feature set expanded to 27 columns for modelling.

### **Variables**
The dataset contains customer-level information from a telecommunications company, including:
- Customer demographics (e.g., gender, senior citizen status)

- Subscription details (contract type, internet service, phone service)

- Service usage patterns (streaming services, online security, tech support)

- Billing information (monthly charges, total charges)

- Churn status (Yes/No)
Each row represents a unique customer and the target variable is Churn, indicating whether a customer left the company.


## Problem Statement


**What is Churn?** Churn in this context refers to customers who discontinue their subscription with the telecom company. It is represented by Yes/No in this context which was later turned into 0/1 for modelling.

Reducing Churn is important because:

- Acquiring new customers is more expensive than retaining existing ones

- Churn directly impacts revenue and long-term profitability

- Early identification of at-risk customers enables proactive retention strategies

The goal of this analysis is to: 

- Understand patterns associated with churn

- Build a model that can predict customer churn

- Translate model results into practical business actions

# **Methodology**

## **Data Cleaning and Preparation**

The following steps were performed to prepare the dataset for analysis:
- Removed irrelevant identifiers (e.g., customer ID)

- Converted categorical Yes/No variables into numeric binary values

- Fixed data types (e.g., converted TotalCharges to numeric)

- Handled missing or inconsistent values(e.g., Total charges has 11 empty values)

- Encoded categorical variables using one-hot encoding

- Created a binary target variable (Churn) for modelling

These steps ensured the data was clean, consistent and suitable for machine learning.


## Exploratory Data Analysis (EDA)

EDA was conducted to understand how customer characteristics relate to churn. Key observation includes:

- Customers with shorter tenure within the first 12 months tend to churn
- Month to month contracts shows higher churn rates compared to yearly contracts
- Higher montly charges are associated with churn risks
- Fiber optic internet service is more associated with churn than other internet services
- Customers using electronic check payment methods churn more frequently, suggesting potential convenience or trust issues
- Customers without Device Protection show higher churn compared to those with the service enabled


## Feature Engineering


	Feature engineering focused on transforming raw variables into model-ready features:
- Binary encoding for Yes/No service indicators

- One-hot encoding for multi-category variables (e.g., contract type, payment method)

- Retained tenure and charges as continuous numerical variables

These features were selected based on both domain understanding and EDA findings.


## Churn Modelling
A Logistic Regression model was trained to predict customer churn

### Model Setup

- Data split into training and testing sets (80/20)
- Logistic Regression used as a baseline classification model due to its interpretability
- Model trained on engineered features


## Model Evaluation
The model was evaluated using the following metrics:


### Confusion Matrix
The confusion matrix shows that the model predicts non churn customers more accurately than churn customers. Some churners were missed which represents potential revenue loss.

### Classification Report
The classification report shows that the model performs better at identifying non-churn customers than churn customers. While precision for churn is relatively strong, recall for churn is lower, indicating that the model misses some customers who eventually churn. This behaviour is typical of baseline logistic regression models and reflects a conservative prediction
In a business context, improving recall for churn would be prioritised in future work to reduce missed churn cases, potentially through threshold adjustment or alternative models.


## ROC-AUC

The ROC-AUC score of 0.84 indicates that the model performs better than random guessing and has responsible ability to distinguish between churn and non churn customers.


## Postdictive Analysis
 A comparison between predicted churn and actual churn was performed to understand model behaviour:

- The model performs well for customers with clear churn risk patterns (e.g., short tenure, high montly charges)

- Misclassifications occur mainly among customers with mixed or borderline characteristics

This analysis highlights areas where model performance could be improved in future iterations.


## Business Recommendations
Based on the analysis and model results, the following actions are recommended:

- Prioritise retention efforts for customers with short tenure

- Target month-to-month contract customers with incentives to switch to longer-term plans

- Bundle or promote value-added services such as OnlineSecurity and TechSupport

- Electronic check subscribers should be encouraged to switch bank transfer or credit card (automatic)

- Use churn probability scores to proactively engage high-risk customers
- Research should be made on Fiber Optic internet service to detect if it is too expensive or unreliable for customers

## Limitations and future work
- Logistic Regression assumes linear relationships and may miss complex interactions

- Recall for churn could be improved through threshold tuning or class weighting

- Future work could explore advanced models such as Random Forest or XGBoost

- A dashboard (Power BI or Tableau) could enhance stakeholder communication