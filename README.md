# Concrete Compressive Strength Prediction

## Project Overview

This project aims to predict the compressive strength of concrete using various material components as input features. The goal is to develop a predictive model that can accurately estimate concrete strength, which is a crucial factor in civil engineering and construction.

## Data Description

The dataset `Concrete_Data.csv` contains several features related to concrete mixtures and their corresponding compressive strength. The features include:
- `cement`
- `slag`
- `ash`
- `water`
- `superplastic`
- `coarseagg` (coarse aggregate)
- `fineagg` (fine aggregate)
- `age` (of concrete in days)
- `strength` (compressive strength, the target variable)

## Methodology

1.  **Exploratory Data Analysis (EDA):** Initial analysis involved inspecting data types, checking for missing values, reviewing descriptive statistics, visualizing feature distributions (histograms and pair plots), and understanding feature correlations through a heatmap.

2.  **Feature Selection:** To mitigate multicollinearity, Variance Inflation Factor (VIF) scores were calculated. Features with high VIF values, specifically `slag`, `ash`, `coarseagg`, and `fineagg`, were removed. The remaining features for prediction were `cement`, `water`, `superplastic`, and `age`.

3.  **Data Preprocessing:**
    *   The data was split into training and testing sets (80% training, 20% testing).
    *   Numerical features were scaled using `StandardScaler` to normalize their ranges.

4.  **Model Training and Evaluation (Linear Regression):**
    *   A `LinearRegression` model was trained on the scaled training data.
    *   Predictions were made on the scaled test data.
    *   The model's performance was evaluated using R-squared, Mean Squared Error (MSE), and Root Mean Squared Error (RMSE). The R-squared on the test data was approximately 0.507, with an MSE of 141.09 and an RMSE of 11.88.
    *   A scatter plot comparing actual vs. predicted strengths was generated to visualize the model's fit.

5.  **Model Comparison (Cross-Validation):** The performance of `LinearRegression` was compared against more robust ensemble methods using 5-fold cross-validation on the training data:
    *   `LinearRegression`: Average cross-validation R-squared ~0.479
    *   `RandomForestRegressor`: Average cross-validation R-squared ~0.834
    *   `XGBRegressor`: Average cross-validation R-squared ~0.864

## Conclusion

The `XGBRegressor` model demonstrated the highest predictive power among the evaluated models, with an average cross-validation R-squared of approximately 0.864. This indicates that an XGBoost-based approach is more suitable for accurately predicting concrete compressive strength given the selected features. The project also included a demonstration of predicting concrete strength for new, unseen data points using the trained linear model.
