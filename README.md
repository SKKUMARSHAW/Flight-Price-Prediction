# Flight Price Prediction Using Machine Learning

## Project Overview

This project aims to predict airline ticket prices using historical flight data and machine learning regression algorithms.

## Business Objective

- Estimate flight ticket prices.
- Help customers compare different flight options.
- Identify important factors associated with flight prices.
- Support data-driven decision-making for travel platforms.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Data Understanding
2. Data Quality Assessment
3. Data Cleaning
4. Exploratory Data Analysis
5. Feature Engineering
6. Feature Selection and Encoding
7. Train-Test Split and Feature Scaling
8. Model Training and Evaluation
9. Hyperparameter Tuning
10. Feature Importance Analysis
11. Business Recommendations

## Machine Learning Models

- Linear Regression
- K-Nearest Neighbors Regressor
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor
- Support Vector Regressor

## Feature Engineering

- Converted flight duration into total minutes.
- Extracted journey day and month.
- Extracted departure and arrival hours.
- Converted total stops into numerical values.
- Applied One-Hot Encoding to categorical features.
- Evaluated the contribution of Route and Additional_Info.

## Model Performance Improvement

| Model Configuration | Testing R² |
|---|---:|
| Initial Random Forest | 0.831 |
| Tuned Random Forest | 0.846 |
| With Additional_Info | 0.904 |
| With Route and Additional_Info | 0.912 |
| Final Hyperparameter Tuning | 0.918 |

## Final Selected Model

Random Forest Regressor with 160 encoded features, optimized using GridSearchCV with 5-fold cross-validation.

| Evaluation Metric | Result |
|---|---:|
| Training R² | 0.964 |
| Testing R² | 0.918 |
| MAE | ₹691.97 |
| RMSE | ₹1,298.80 |

## Key Findings

- Flight duration was the most important predictive feature, with an importance score of 45.25%.
- Journey day, airline categories and additional flight information contributed to predictions.
- Including Route and Additional_Info improved model performance.
- Final hyperparameter tuning further reduced prediction errors.

## Business Recommendations

- Provide estimated flight prices to support fare comparisons.
- Display flight duration, airlines, routes and stopovers clearly.
- Enable customers to compare fares across different journey dates.

## Project Limitations

- The dataset contains historical flight data from 2019.
- Real-time demand, seat availability and booking lead time were not fully available.
- Multiple feature experiments used the same test dataset.
- Independent validation using recent flight data is required before deployment.

## Conclusion

The final tuned Random Forest Regressor explained approximately 91.8% of flight price variation in the test dataset, demonstrating promising performance on historical flight data.

## Author

**Subham Kumar Shaw**
