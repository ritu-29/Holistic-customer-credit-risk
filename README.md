# 📊 Customer Credit Risk Data Analysis & Preprocessing

## 📌 Project Overview

This project focuses on **end-to-end data preprocessing and analysis** for customer credit risk. The goal is to transform raw, unstructured financial data into a clean, structured dataset ready for machine learning models.

It demonstrates a **holistic data preparation pipeline**, including data cleaning, missing value handling, outlier treatment, feature engineering, and data transformation.

---

## 🎯 Project Objectives

* Understand customer financial behavior
* Handle missing and inconsistent data
* Detect and treat outliers
* Perform exploratory data analysis (EDA)
* Apply feature engineering techniques
* Prepare high-quality data for machine learning

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* SciPy
* SQLite
* JSON

---

## 📂 Dataset Information

The dataset contains customer loan and credit-related details:

| Column Name       | Description            |
| ----------------- | ---------------------- |
| customer_id       | Unique customer ID     |
| age               | Customer age           |
| gender            | Gender of customer     |
| annual_income     | Annual income          |
| loan_amount       | Loan amount            |
| credit_score      | Credit score           |
| repayment_history | Repayment history      |
| employment_type   | Employment type        |
| education_level   | Education level        |
| transaction_count | Number of transactions |
| spending_ratio    | Spending ratio         |

---

## 🔄 Project Workflow

### 1️⃣ Data Loading

* Loaded dataset using Pandas
* Integrated data from **CSV, JSON, SQLite, and simulated API**

---

### 2️⃣ Data Understanding

* Used `.info()`, `.describe()`, `.head()`
* Checked data types, distributions, and missing values

---

### 3️⃣ Data Quality Analysis

* Identified missing values, duplicates, and inconsistencies
* Generated a complete data quality report

---

### 4️⃣ Missing Value Handling

Applied multiple techniques:

* Mean Imputation
* Mode Imputation
* Random Sampling Imputation
* KNN Imputer
* MICE (Iterative Imputer)

---

### 5️⃣ Outlier Detection & Treatment

* Z-Score Method
* IQR Method
* Clipping (1%–99%)
* Winsorization

---

### 6️⃣ Feature Engineering

Created meaningful features:

* Debt-to-Income Ratio
* Average Monthly Transactions
* Spending-to-Income Ratio
* Missing Indicator Features

---

### 7️⃣ Date Feature Extraction

* Year, Month, Day
* Weekday
* Customer Tenure

---

### 8️⃣ Encoding Techniques

* Ordinal Encoding (education level)
* Label Encoding (gender)
* One-Hot Encoding (region, loan purpose)

---

### 9️⃣ Binning & Discretization

* Equal Width Binning
* Quantile Binning
* KMeans Clustering
* KBinsDiscretizer

---

### 🔟 Feature Transformation

* Log Transformation
* Square Root Transformation
* Reciprocal Transformation
* Yeo-Johnson
* Box-Cox

---

### 1️⃣1️⃣ Feature Scaling

* StandardScaler
* MinMaxScaler
* MaxAbsScaler
* RobustScaler

---

### 1️⃣2️⃣ Pipeline Implementation

* Built preprocessing pipelines using:

  * Pipeline
  * ColumnTransformer

---

### 1️⃣3️⃣ Final Dataset Preparation

* Removed unnecessary columns
* Converted all features to numeric
* Applied scaling
* Prepared final dataset for machine learning

---

## 📈 Key Learnings

* Advanced data preprocessing techniques
* Handling missing values using multiple strategies
* Outlier detection and treatment
* Feature engineering and transformation
* Data integration from multiple sources
* Building scalable ML pipelines

---

## ▶️ How to Run the Project

### Step 1: Install Dependencies

```bash
pip install pandas numpy scikit-learn scipy
```

### Step 2: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 3: Run all cells sequentially

## ✅ Conclusion

This project demonstrates a **complete data preprocessing pipeline** for customer credit risk analysis. It highlights how raw data can be transformed into a clean and structured dataset suitable for machine learning and business insights.

---

## 🚀 Future Improvements

* Build machine learning models (Logistic Regression, Random Forest)
* Model evaluation (ROC-AUC, Accuracy)
* Dashboard creation using Power BI

---

## ⭐ Author

**Ritu Poonjani**
Aspiring Data Analyst
