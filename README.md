# 🚖 Uber Trip Data Analytics & Fare Prediction

> An end-to-end Data Analytics and Machine Learning project analyzing NYC Yellow Taxi Trip Records using Python, SQL, Power BI, and Scikit-learn.

---

## 📖 Project Overview

This project analyzes the **NYC Yellow Taxi January 2026 Trip Records** dataset to uncover operational, financial, and customer behavior insights. The project follows the complete data analytics lifecycle—from raw data preprocessing to predictive modeling—and demonstrates how data-driven decisions can improve transportation services.

The analysis includes data cleaning, exploratory data analysis (EDA), feature engineering, SQL-based business analysis, Power BI dashboard development, and machine learning models for taxi fare prediction.

---

## 🎯 Project Objectives

- Clean and preprocess raw taxi trip data.
- Assess and improve overall data quality.
- Perform comprehensive Exploratory Data Analysis (EDA).
- Engineer meaningful features for deeper analysis.
- Answer business questions using SQL.
- Build an interactive Power BI dashboard.
- Develop and evaluate regression models to predict taxi fare amounts.
- Generate actionable business recommendations.

---

## 🛠️ Technologies Used

| Category | Tools & Libraries |
|----------|------------------|
| Programming | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Database | SQLite, SQL |
| Machine Learning | Scikit-learn |
| Dashboard | Power BI |
| Development | VS Code, Jupyter Notebook |

---

## 📂 Dataset

**Dataset:** NYC Yellow Taxi Trip Records (January 2026)

The dataset contains millions of taxi trips and includes information such as:

- Pickup & Drop-off Date/Time
- Passenger Count
- Trip Distance
- Fare Amount
- Tip Amount
- Total Amount
- Payment Type
- Pickup & Drop-off Locations
- Taxes & Surcharges

---

# 🔄 Project Workflow

```text
Raw Dataset
      │
      ▼
Data Cleaning
      │
      ▼
Data Quality Assessment
      │
      ▼
Exploratory Data Analysis
      │
      ▼
Feature Engineering
      │
      ▼
SQL Business Analysis
      │
      ▼
Power BI Dashboard
      │
      ▼
Machine Learning
      │
      ▼
Model Evaluation
      │
      ▼
Business Recommendations
```

---

# 🧹 Data Cleaning

The dataset was thoroughly cleaned before analysis.

### Tasks Performed

- Handled missing values
- Checked and removed duplicate records
- Removed invalid fare and total amount values
- Removed invalid passenger counts
- Removed incorrect pickup/drop-off timestamps
- Conducted data quality assessment
- Performed outlier detection using the IQR method

---

# 📊 Exploratory Data Analysis (EDA)

Several types of analyses were performed to understand taxi demand and customer behavior.

### Univariate Analysis

- Trip Distance Distribution
- Fare Amount Distribution
- Trip Duration Distribution
- Passenger Count Distribution
- Payment Type Distribution
- Time of Day Analysis
- Distance Category Analysis

### Bivariate Analysis

- Trip Distance vs Fare Amount
- Trip Duration vs Fare Amount
- Fare Distribution by Payment Type
- Fare Distribution by Distance Category
- Tip Analysis by Payment Method
- Bubble Chart Analysis

### Multivariate Analysis

- Pair Plot
- Correlation Analysis
- 3D Scatter Plot
- Hexbin Plot

### Time-Based Analysis

- Hourly Trip Demand
- Revenue by Hour
- Average Fare by Hour
- Weekday Analysis
- Average Speed Analysis
- Trip Duration Trends

---

# ⚙️ Feature Engineering

The following features were created to improve analysis and machine learning performance:

- Trip Duration
- Pickup Hour
- Pickup Day
- Pickup Weekday
- Pickup Month
- Weekend Indicator
- Time of Day
- Tip Percentage
- Fare per Mile
- Distance Category
- Average Speed

---

# 🗄️ SQL Analysis

SQL was used to answer business-oriented questions ranging from basic aggregations to advanced analytical queries.

### SQL Concepts Used

- SELECT
- WHERE
- GROUP BY
- HAVING
- ORDER BY
- CASE Statements
- Subqueries
- Common Table Expressions (CTEs)
- Window Functions
- ROW_NUMBER()
- RANK()
- DENSE_RANK()
- LAG()
- LEAD()
- Running Totals
- Moving Averages

---

# 📈 Power BI Dashboard

An interactive dashboard was developed to visualize business performance.

### Dashboard Highlights

- Revenue Overview
- Trip Volume
- Peak Demand Hours
- Fare Analysis
- Payment Method Analysis
- Time-Based Trends
- KPI Cards
- Interactive Filters & Slicers

---

# 🤖 Machine Learning

Machine learning models were developed to predict taxi fare amounts.

### Target Variable

- Fare Amount

### Features Used

- Trip Distance
- Passenger Count
- Trip Duration
- Pickup Time Features
- Payment Type
- Distance Category
- Engineered Features

### Models Implemented

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

### Evaluation Metrics

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

The models were compared to evaluate predictive performance and identify the most suitable regression algorithm for fare prediction.

---

# 💡 Key Business Insights

- Most taxi rides are short-distance urban trips.
- Peak demand occurs during specific hours of the day.
- Longer trips generate significantly higher fares.
- Payment methods influence customer tipping behavior.
- Revenue varies across pickup locations.
- Traffic conditions impact trip duration and average travel speed.
- Time-based demand analysis can support better fleet allocation and driver scheduling.

---

# 📁 Repository Structure

```
Uber-Trip-Data-Analytics/
│
├── data/
│   ├── yellow_tripdata_2026-01.csv
│   └── yellow_tripdata_2026_cleaned.csv
│
├── notebooks/
│   ├── 01_Data_Cleaning.ipynb
│   ├── 02_EDA.ipynb
│   ├── 03_SQL_Analysis.ipynb
│   └── 04_Machine_Learning.ipynb
│
├── dashboard/
│   └── Uber_Dashboard.pbix
│
├── images/
│
├── README.md
└── requirements.txt
```

---

# 🚀 Skills Demonstrated

- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- SQL for Business Analytics
- Data Visualization
- Dashboard Development
- Power BI
- Machine Learning
- Regression Modeling
- Model Evaluation
- Business Insight Generation
- End-to-End Data Analytics Workflow

---

# 🔮 Future Improvements

- Train models using multiple months of taxi data.
- Perform hyperparameter tuning.
- Implement Gradient Boosting and XGBoost.
- Integrate weather and traffic datasets.
- Deploy the prediction model using Streamlit or Flask.
- Automate dashboard updates using scheduled data pipelines.

---

# 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Cleaning and validating large-scale datasets
- Performing end-to-end exploratory data analysis
- Writing SQL queries for business reporting
- Designing interactive dashboards in Power BI
- Engineering features for predictive modeling
- Building and evaluating regression models
- Converting analytical findings into actionable business insights

---

## 📸 Dashboard Preview

![Dashboard](images/dashboard.png)

## 📈 Sample Visualization

![Hexbin Plot](images/hexbin.png)

## 🤖 Machine Learning Results

![Model Comparison](images/model_comparison.png)
## 📥 Dataset Source

This project uses the **NYC Yellow Taxi Trip Records (January 2026)** dataset provided by the **NYC Taxi & Limousine Commission (TLC)**.

**Official Dataset Repository:**
https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

**Direct Download (January 2026):**
https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2026-01.parquet

> **Note:** The original dataset is provided in **Parquet** format. For this project, it was converted to CSV using Pandas before performing data cleaning, exploratory data analysis, SQL analysis, dashboard creation, and machine learning.
## 📂 Data

The repository contains:

- **yellow_tripdata_2026-01.csv** – Dataset converted from the official Parquet file.
- **yellow_tripdata_2026_cleaned.csv** – Cleaned dataset after preprocessing and feature engineering.
