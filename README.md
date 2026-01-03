# 📊 Customer Churn Analysis – Exploratory Data Analysis (EDA)

## 📌 Project Overview
Customer churn is a critical problem for subscription-based businesses, as retaining existing customers is more cost-effective than acquiring new ones.  
This project focuses on performing **Exploratory Data Analysis (EDA)** on the **Telco Customer Churn dataset** to identify patterns, trends, and factors influencing customer churn.

---

## 🎯 Objective
- Understand customer demographics, service usage, and billing behavior  
- Identify key factors contributing to customer churn  
- Perform data cleaning and prepare the dataset for further analysis or modeling  
- Generate actionable business insights using visualizations  

---

## 📂 Dataset Information
- **Dataset:** Telco Customer Churn (IBM Sample Dataset)  
- **Source:** Kaggle  
- **Rows:** ~7,000  
- **Columns:** 21  
- **Target Variable:** `Churn` (Yes / No)

---

## 🛠️ Tools & Technologies Used
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Jupyter Notebook  

---

## 🧠 Project Workflow

### 🔹 Phase 1: Data Understanding
- Loaded and explored the dataset using Pandas  
- Checked dataset shape, structure, and data types  
- Reviewed summary statistics  
- Identified missing values and inconsistencies  

### 🔹 Phase 2: Data Cleaning & Manipulation
- Handled missing values appropriately  
- Converted incorrect data types (e.g., `TotalCharges`)  
- Standardized categorical variables  
- Verified dataset consistency and readiness  

---

## 📊 Exploratory Data Analysis

### ✅ Univariate Analysis
- Churn distribution  
- Customer demographics (gender, senior citizen status)  
- Contract types and payment methods  
- Tenure, monthly charges, and total charges distributions  

### ✅ Bivariate Analysis
- Churn vs Contract Type  
- Churn vs Internet Service  
- Churn vs Tenure  
- Churn vs Monthly Charges  

### ✅ Multivariate Analysis
- Combined effect of Contract Type & Internet Service on churn  
- Churn behavior across Senior Citizen groups and contract types  

---

## 🔍 Key Insights
- Month-to-month contract customers show significantly higher churn  
- Customers with low tenure are more likely to churn  
- Higher monthly charges are associated with increased churn  
- Fiber optic users exhibit higher churn compared to other services  
- Senior citizens on short-term contracts represent a high-risk churn segment  

---

## 🚧 Challenges Faced
- `TotalCharges` column stored as object due to blank values  
- Handling missing values without data loss  
- Choosing appropriate imputation strategies  

---

## 🔮 Future Scope
- Build a churn prediction model using machine learning  
- Perform feature engineering  
- Create interactive dashboards using Power BI / Tableau  
- Develop targeted customer retention strategies  

---

## 📁 Project Structure
