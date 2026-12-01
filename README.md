# used-cars-price-prediction-regression
Used Car Price Prediction using Python, Pandas, Exploratory Data Analysis, Feature Engineering, and Regression Models (Linear, Ridge &amp; Lasso).

# Used Car Price Prediction – Regression Analysis

## Project Overview

This project focuses on predicting used car prices using Machine Learning regression techniques. The objective is to analyze used car listings, identify important pricing factors, perform data preprocessing and feature engineering, and develop regression models to estimate vehicle prices.

The project uses Python and its data science libraries to perform exploratory data analysis, data cleaning, feature engineering, outlier treatment, model development, and performance evaluation.

## Objectives

- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA).
- Handle missing values and inconsistent data.
- Extract useful information from vehicle attributes.
- Perform feature engineering and categorical encoding.
- Detect and treat outliers using the IQR method.
- Build and compare regression models.
- Evaluate model performance using regression metrics.
- Interpret model coefficients.

## Technologies & Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Category Encoders
- Jupyter Notebook

## Dataset Description

The dataset contains used car listings with attributes such as:

- Brand
- Model
- Model Year
- Mileage
- Fuel Type
- Engine
- Transmission
- Exterior Colour
- Interior Colour
- Accident History
- Clean Title
- Price

After preprocessing, the notebook contains 4,003 records.

## Project Workflow

### 1. Data Cleaning
- Converted mileage and price columns into numeric formats.
- Handled missing and inconsistent values.
- Standardized accident history.
- Cleaned transmission categories.
- Extracted horsepower information from engine descriptions.

### 2. Exploratory Data Analysis
- Analyzed vehicle prices and mileage distributions.
- Explored fuel type and price relationships.
- Compared Hybrid and Plug-In Hybrid categories.
- Investigated vehicle age and pricing patterns.

### 3. Feature Engineering
Created additional features:
- Car Age
- Mileage Per Year
- Log Price
- Log Mileage
- Brand Target Encoding
- Model Target Encoding
- Interior Colour Encoding
- Exterior Colour Encoding

### 4. Outlier Detection and Treatment

Used boxplots, scatterplots and the Interquartile Range (IQR) method to identify and cap extreme values in price and mileage.

- 244 price values were capped.
- 69 mileage values were capped.

### 5. Model Building

Developed and compared the following regression algorithms:

- Linear Regression
- Ridge Regression (L2 Regularization)
- Lasso Regression (L1 Regularization)

The target variable was transformed using the natural logarithm to reduce skewness.

### 6. Model Evaluation

Evaluated model performance using:

- R² Score
- Adjusted R²
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- 5-Fold Cross-Validation

### 7. Model Interpretation

Analyzed Ridge Regression coefficients to understand the relative influence of different features on predicted vehicle prices.

## Model Performance

| Model | R² Score | Adjusted R² |
|---|---:|---:|
| Linear Regression | 0.7276 | 0.7249 |
| Ridge Regression | 0.7276 | 0.7249 |
| Lasso Regression | 0.7251 | 0.7223 |

**Ridge Regression – 5-Fold Cross-Validation**

Mean CV R² Score: 0.7596

The baseline Linear Regression model achieved an MAE of $14,578.65 and an RMSE of $83,390.55 on the test set.

## Key Learnings

- Importance of data cleaning and preprocessing.
- Feature engineering for improving predictive performance.
- Handling categorical variables using target encoding.
- Understanding the impact of outliers on regression models.
- Comparing Linear, Ridge and Lasso regression.
- Evaluating models using cross-validation.
- Interpreting regression coefficients.

## Future Improvements

- Build a fully fitted end-to-end Scikit-learn preprocessing and modeling pipeline.
- Prevent data leakage by fitting encoders and imputers only on training data.
- Perform hyperparameter tuning using GridSearchCV.
- Experiment with Random Forest and Gradient Boosting regression.
- Improve prediction accuracy through feature selection and model optimization.
- Save the final trained model for deployment.

## Author

**Binita Biswas**

GitHub: [binita1997biswas](https://github.com/binita1997biswas)


