# ✈️ Flight Price Prediction Using Machine Learning

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Regression-blue)

## 1. Project Overview

Flight ticket prices vary significantly depending on factors such as airlines, journey dates, flight duration, routes, number of stops, and additional flight services.

This project focuses on developing a machine learning regression model to predict airline ticket prices using historical flight data.

The project covers an end-to-end machine learning workflow, including data quality assessment, data cleaning, exploratory data analysis, feature engineering, model development, hyperparameter tuning, feature importance analysis, and business recommendations.

**Project Name:** Flight Price Prediction  
**Project Code:** PRCP-1025  
**Domain:** Aviation and Travel Analytics  
**Problem Type:** Supervised Machine Learning — Regression  
**Target Variable:** Price  
**Final Model:** Random Forest Regressor  

---

## 2. Business Problem

Airline ticket prices are influenced by multiple factors, making it difficult for customers to estimate reasonable fares and compare different travel options.

Travel platforms can benefit from predictive analytics to provide estimated ticket prices and support informed customer decisions.

### Business Objectives

- Develop a machine learning model to estimate flight ticket prices.
- Identify important factors associated with flight prices.
- Analyze pricing patterns across airlines, destinations, routes, and journey dates.
- Evaluate the impact of flight duration and number of stops on price predictions.
- Compare multiple regression algorithms and select a suitable predictive model.
- Provide actionable business recommendations based on analytical findings.

---

## 3. Dataset Description

The dataset contains historical flight information and corresponding airline ticket prices from 2019.

### Dataset Summary

| Attribute | Description |
|---|---|
| Original Records | 10,683 |
| Original Columns | 11 |
| Final Cleaned Records | 10,459 |
| Target Variable | Price |
| Target Data Type | Numerical |
| Dataset Format | Excel (.xlsx) |
| Data Period | 2019 |
| Final Encoded Features | 160 |

### Dataset Features

| Feature | Description |
|---|---|
| Airline | Name of the airline |
| Date_of_Journey | Scheduled journey date |
| Source | Departure city |
| Destination | Arrival city |
| Route | Flight route, including intermediate airports |
| Dep_Time | Scheduled departure time |
| Arrival_Time | Scheduled arrival time |
| Duration | Total flight journey duration |
| Total_Stops | Number of intermediate stops |
| Additional_Info | Additional information about flight services |
| Price | Flight ticket price in Indian rupees |

---

## 4. Tools and Technologies

| Technology | Purpose |
|---|---|
| Python | Programming and machine learning |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and evaluation |
| OpenPyXL | Reading Excel datasets |
| Jupyter Notebook | Analysis and documentation |
| GitHub | Version control and project portfolio |

---

## 5. Project Workflow

```text
Business Understanding
        ↓
Data Collection and Understanding
        ↓
Data Quality Assessment
        ↓
Data Cleaning
        ↓
Exploratory Data Analysis
        ↓
Feature Engineering
        ↓
Feature Selection and Encoding
        ↓
Train-Test Split and Feature Scaling
        ↓
Baseline Model Development
        ↓
Model Comparison
        ↓
Hyperparameter Tuning
        ↓
Additional Feature Experiments
        ↓
Final Model Optimization
        ↓
Feature Importance Analysis
        ↓
Business Recommendations
```

---

## 6. Data Quality Assessment and Cleaning

A detailed data quality assessment was performed before model development.

### Data Quality Issues Identified

- Duplicate flight records.
- Missing values in flight route and stop information.
- Inconsistent categorical values.
- Inconsistent flight duration formats.
- Potential price outliers.
- Inconsistent destination naming.

### Data Cleaning Operations

- Removed 220 initial duplicate records.
- Removed one record containing missing route and stop information.
- Standardized `Banglore` to `Bangalore`.
- Standardized inconsistent categories in `Additional_Info`.
- Investigated pricing differences between Delhi and New Delhi before combining them into one destination category.
- Removed one invalid 5-minute flight duration record.
- Removed two additional duplicate records identified after destination standardization.
- Validated the cleaned dataset before model development.

### Cleaning Summary

| Cleaning Stage | Number of Records |
|---|---:|
| Original Dataset | 10,683 |
| After Initial Duplicate Removal | 10,463 |
| After Missing Value Removal | 10,462 |
| After Invalid Duration Removal | 10,461 |
| Final Cleaned Dataset | 10,459 |

---

## 7. Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand data distributions, identify patterns, investigate anomalies, and examine relationships between flight characteristics and ticket prices.

### Univariate Analysis

Analyzed individual features, including:

- Flight price distribution.
- Airline distribution.
- Source and destination distribution.
- Flight duration distribution.
- Number of stops.
- Additional flight information.

### Bivariate Analysis

Examined relationships between individual features and flight prices:

- Airline vs. Price.
- Source vs. Price.
- Destination vs. Price.
- Flight Duration vs. Price.
- Total Stops vs. Price.
- Journey Month vs. Price.
- Additional Information vs. Price.

### Multivariate Analysis

Investigated relationships involving multiple features to understand how combinations of flight characteristics are associated with ticket prices.

### Outlier Analysis

The Interquartile Range (IQR) method was used to identify unusually expensive flights.

| Outlier Analysis Metric | Result |
|---|---:|
| Upper Price Boundary | ₹23,025.88 |
| High-Price Outliers | 94 |
| Outlier Percentage | 0.90% |

The high-price observations were retained because expensive flights may represent genuine business-class tickets, premium airline services, or other legitimate pricing conditions.

The reported outlier statistics correspond to the dataset at the EDA stage.

### Key Analytical Observations

- Flight prices vary across airline categories.
- Journey dates contain useful information for price prediction.
- Flight duration and number of stops are relevant predictive features.
- Additional flight services and route information provide useful information for model development.
- High-priced flights require business-context investigation rather than automatic removal.

---

## 8. Feature Engineering

Feature engineering was performed to transform raw flight information into numerical and meaningful features suitable for machine learning.

| Original Feature | Engineered Feature | Purpose |
|---|---|---|
| Date_of_Journey | Journey_Day | Extract day of travel |
| Date_of_Journey | Journey_Month | Capture monthly pricing patterns |
| Dep_Time | Dep_Hour | Extract departure hour |
| Arrival_Time | Arrival_Hour | Extract arrival hour |
| Duration | Duration_Minutes | Convert duration into a consistent numerical unit |
| Total_Stops | Numerical Stops | Represent number of stops numerically |

### Flight Duration Transformation

The original duration column contained values such as:

| Original Duration | Converted Duration |
|---|---:|
| 2h 50m | 170 minutes |
| 7h 25m | 445 minutes |
| 5h | 300 minutes |
| 45m | 45 minutes |

The conversion was performed by extracting hours and minutes and calculating:

```python
Duration_Minutes = Hours * 60 + Minutes
```

A Boolean mask was used to correctly process records containing only minutes.

### Categorical Encoding

One-Hot Encoding was applied to categorical features, including:

- Airline
- Source
- Destination
- Additional_Info
- Route

This converted categorical values into numerical representations without introducing artificial ordinal relationships.

### Feature Expansion

| Feature Configuration | Encoded Features |
|---|---:|
| Initial Feature Set | 25 |
| Including Additional_Info | 33 |
| Including Additional_Info and Route | 160 |

---

## 9. Data Splitting and Feature Scaling

The dataset was divided into training and testing datasets using an 80:20 split.

| Dataset | Percentage | Records |
|---|---:|---:|
| Training Dataset | 80% | 8,367 |
| Testing Dataset | 20% | 2,092 |

A fixed random state of 42 was used for reproducibility.

### Feature Scaling

StandardScaler was applied to numerical features for algorithms sensitive to feature scales.

Scaling statistics were calculated using the training dataset and subsequently applied to the testing dataset.

Tree-based models such as Decision Tree and Random Forest were trained without requiring feature scaling.

---

## 10. Machine Learning Model Development

Six supervised machine learning regression algorithms were implemented and evaluated.

| Algorithm | Description |
|---|---|
| Linear Regression | Models linear relationships between features and price |
| K-Nearest Neighbors | Predicts prices using nearby observations |
| Decision Tree | Learns hierarchical decision rules |
| Random Forest | Combines multiple decision trees |
| Gradient Boosting | Sequentially builds models to reduce prediction errors |
| Support Vector Regression | Learns a regression function within an error tolerance |

### Baseline Model Comparison

| Model | Training R² | Testing R² | MAE (₹) | RMSE (₹) |
|---|---:|---:|---:|---:|
| Linear Regression | 0.604 | 0.637 | 1,966.04 | 2,735.77 |
| KNN Regressor | 0.836 | 0.789 | 1,409.09 | 2,083.14 |
| Decision Tree | 0.970 | 0.707 | 1,415.15 | 2,457.80 |
| **Random Forest** | **0.953** | **0.831** | **1,214.25** | **1,867.69** |
| Gradient Boosting | 0.779 | 0.793 | 1,512.41 | 2,063.72 |
| Support Vector Regression | 0.065 | 0.073 | 3,305.85 | 4,368.31 |

### Why Random Forest Was Selected

Random Forest achieved the highest testing R² and lowest prediction errors among the baseline models.

Additional advantages include:

- Ability to capture nonlinear relationships.
- Ability to model complex feature interactions.
- Reduced variance compared with a single decision tree.
- Ability to handle multiple encoded features.
- Availability of feature importance scores.

---

## 11. Hyperparameter Tuning

Hyperparameter tuning was performed using GridSearchCV to improve Random Forest performance.

### Initial Hyperparameter Tuning

The initial Random Forest model contained 25 encoded features.

The following hyperparameters were evaluated:

```python
param_grid = {
    "n_estimators": [100, 200],
    "max_depth": [10, 15],
    "min_samples_split": [2, 5],
    "min_samples_leaf": [1, 2]
}
```

### Cross-Validation Configuration

- Search Technique: GridSearchCV
- Cross-Validation: 5-fold
- Scoring Metric: Negative Mean Absolute Error
- Random State: 42
- Parallel Processing: n_jobs = -1

### Initial Best Hyperparameters

| Hyperparameter | Best Value |
|---|---:|
| n_estimators | 200 |
| max_depth | 15 |
| min_samples_split | 5 |
| min_samples_leaf | 2 |

Initial hyperparameter tuning improved testing R² from 0.831 to 0.846.

---

## 12. Additional Feature Experiments

Additional experiments were performed to investigate whether previously excluded features could improve prediction performance.

### Experiment 1: Including Additional_Info

The `Additional_Info` feature was included to capture additional flight service information.

- Encoded features increased from 25 to 33.
- Testing R² improved from 0.846 to 0.904.
- MAE decreased from ₹1,183.43 to ₹762.23.

### Experiment 2: Including Route

The `Route` feature was included to capture flight path information and intermediate airports.

- Encoded features increased from 33 to 160.
- Testing R² improved from 0.904 to 0.912.
- MAE decreased from ₹762.23 to ₹714.83.

The initial tuned hyperparameters were reused during these feature experiments.

### Experiment 3: Final Hyperparameter Tuning

Since the feature space increased from 25 to 160 encoded features, the Random Forest model was tuned again using the final feature set.

```python
param_grid_final = {
    "n_estimators": [100, 200],
    "max_depth": [10, 15],
    "min_samples_leaf": [1, 2]
}
```

GridSearchCV with 5-fold cross-validation was performed on the final training dataset.

Final tuning further improved the observed testing performance.

---

## 13. Model Performance Improvement

| Model Configuration | Features | Training R² | Testing R² | MAE (₹) | RMSE (₹) |
|---|---:|---:|---:|---:|---:|
| Baseline Random Forest | 25 | 0.953 | 0.831 | 1,214.25 | 1,867.69 |
| Initially Tuned Random Forest | 25 | 0.906 | 0.846 | 1,183.43 | 1,779.78 |
| With Additional_Info | 33 | 0.940 | 0.904 | 762.23 | 1,405.38 |
| With Additional_Info and Route | 160 | 0.940 | 0.912 | 714.83 | 1,349.83 |
| **Final Tuned Random Forest** | **160** | **0.964** | **0.918** | **691.97** | **1,298.80** |

### Overall Performance Improvements

Compared with the baseline Random Forest:

- Testing R² improved from 0.831 to 0.918.
- R² increased by 8.7 percentage points.
- MAE decreased by approximately 43.01%.
- RMSE decreased by approximately 30.46%.

These results demonstrate the observed benefits of feature engineering, feature selection, and hyperparameter tuning.

---

## 14. Final Model Evaluation

### Final Selected Model

**Random Forest Regressor with Additional_Info and Route, tuned using all 160 encoded features.**

| Evaluation Metric | Final Result |
|---|---:|
| Training R² | 0.964 |
| Testing R² | 0.918 |
| Mean Absolute Error | ₹691.97 |
| Root Mean Squared Error | ₹1,298.80 |
| Training–Testing R² Gap | 0.046 |

### Evaluation Metrics Interpretation

**R² Score:** The model explained approximately 91.8% of flight price variation in the test dataset.

**Mean Absolute Error (MAE):** Predicted flight prices differed from actual prices by approximately ₹691.97 on average in absolute terms.

**Root Mean Squared Error (RMSE):** The model achieved an RMSE of ₹1,298.80, which gives greater importance to
