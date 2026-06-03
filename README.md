# Task 3: Linear Regression

## Objective
Implement Simple and Multiple Linear Regression to predict house prices.

## Dataset
Housing Price Prediction Dataset

## Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn

## Steps Performed
1. Loaded the dataset.
2. Checked for missing values.
3. Converted categorical features into numerical values.
4. Applied Simple Linear Regression using Area as the feature.
5. Evaluated the model using MAE, MSE, and R² Score.
6. Visualized the regression line.
7. Applied Multiple Linear Regression using all features.
8. Compared model performance.

## Results

### Simple Linear Regression
- MAE = 1,474,748.13
- MSE = 3,675,286,604,768.19
- R² = 0.273

### Multiple Linear Regression
- MAE = 970,043.40
- MSE = 1,754,318,687,330.66
- R² = 0.653

## Conclusion
Multiple Linear Regression performed better than Simple Linear Regression. The R² score improved from 0.273 to 0.653, indicating that multiple housing features contribute significantly to house price prediction.