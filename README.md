# Machine Learning Regression Analysis | Used Car Price Prediction

## Executive Summary

Can key car attributes accurately predict used car listing prices?

This project develops and compares machine learning regression models to estimate used car listing prices using historical car listing data. The project evaluates whether attributes such as brand, model year, mileage, accident history, and clean title status can accurately predict listing prices and support inventory valuation and pricing decisions.

An optimized Random Forest Regression model outperformed a Linear Regression baseline, achieving a test R² of **0.629**, demonstrating that nonlinear machine learning techniques better capture the complex relationships that influence used car prices.

---

# Business Problem

Pricing used cars consistently can be difficult because listing prices vary based on multiple factors including mileage, age, brand, accident history, and title status.

Businesses that rely only on manual pricing may create inconsistencies between similar listings, potentially reducing profitability or making cars less competitive in the marketplace.

This project answers the question:

> **Can selected car attributes predict listing price in order to support inventory valuation and pricing decisions?**

---

# Dataset

This project used a structured dataset containing **4,009 used car listings** with **12 variables** provided for academic analysis.

The original dataset included information such as:

- Brand
- Model
- Model Year
- Mileage
- Fuel Type
- Engine
- Transmission
- Exterior Color
- Interior Color
- Accident History
- Clean Title Status
- Listing Price

For modeling, the following predictors were selected:

- Brand
- Model Year
- Mileage
- Accident History
- Clean Title Status

**Target Variable**

- Listing Price

---

# Methodology

The project followed a complete supervised machine learning workflow.

### Data Preparation

- Loaded and inspected the dataset using pandas
- Selected variables aligned with the research question
- Converted mileage from text to numeric values
- Renamed variables for readability
- Removed missing accident history records
- Replaced missing clean title values with "Not confirmed"
- Reviewed outliers using the IQR method
- Removed extreme listing prices above the 99th percentile
- One-hot encoded brand using `get_dummies()`
- Split the data into:
  - 70% Training
  - 15% Validation
  - 15% Testing

---

# Analysis

The project used multiple statistical and machine learning techniques.

### Statistical Analysis

- Ordinary Least Squares (OLS) Regression
  - Evaluated statistical significance of predictors
  - Determined which variables significantly influenced listing price

### Machine Learning Models

- Linear Regression (baseline)
- Random Forest Regression
- Hyperparameter tuning using GridSearchCV with 5-fold cross-validation

Models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

---

# Tools & Skills

### Programming

- Python
- Jupyter Notebook

### Libraries

- pandas
- NumPy
- Matplotlib
- scikit-learn

### Machine Learning

- Linear Regression
- Random Forest Regression
- OLS Regression
- GridSearchCV
- Cross Validation
- Feature Importance Analysis
- Regression Model Evaluation

### Data Analysis

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Visualization
- Feature Engineering
- Outlier Detection
- One-Hot Encoding

---

# Results

The optimized Random Forest model produced the strongest predictive performance.

| Metric | Final Model |
|---------|------------:|
| Test R² | **0.629** |
| MAE | **$13,584.79** |
| RMSE | **$22,470.49** |

### Model Performance

The scatter plot below compares the Random Forest model's predicted prices with the actual listing prices from the test dataset. Points closer to the dashed reference line indicate more accurate predictions.

![Actual vs Predicted](images/actual_vs_predicted_zoomed.png)

---

### Feature Importance

Feature importance identifies which variables contributed most to the Random Forest model's predictions. Mileage was the strongest predictor, followed by model year and brand.

![Feature Importance](images/feature_importance.png)

### Key Findings

- Random Forest outperformed Linear Regression.
- Mileage was the strongest predictor of listing price.
- Model year and brand also contributed substantially to predictions.
- OLS regression showed that year, mileage, and accident history were statistically significant predictors of listing price.
- The final model explained approximately **63% of the variation** in listing prices.

---

# Business Recommendations

The optimized Random Forest model can be used as a decision-support tool when estimating listing prices.

Businesses should:

- Use the model to assist inventory valuation.
- Pay particular attention to mileage, model year, and brand when pricing cars.
- Combine model predictions with professional judgment and current market conditions.
- Continue expanding available data to improve prediction accuracy.

---

# Limitations & Future Improvements

### Limitations

- Only selected car attributes were included in the model.
- Factors such as location, vehicle condition, service history, trim level, optional features, and local market demand were unavailable.
- The model explains approximately 63% of price variation, indicating additional factors influence pricing.

### Future Improvements

- Incorporate additional variables from the dataset.
- Include external market data.
- Compare Random Forest with Gradient Boosting and XGBoost.
- Expand hyperparameter tuning.
- Deploy the final model as an interactive web application.

---

# Repository Contents

```
used-car-price-prediction/
│
├── used_car_price_prediction.ipynb
├── used_car_data.xlsx
├── README.md
├── images/
└── requirements.txt
```

---

# About This Project

This project was completed as part of a graduate-level Data Analytics capstone and is presented here as a portfolio project demonstrating the complete machine learning workflow, from business problem definition through data preparation, model development, evaluation, and business recommendations.
