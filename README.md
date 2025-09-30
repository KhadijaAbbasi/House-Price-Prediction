# House-Price-Prediction

    This project predicts house prices using linear regression on the Housing.csv dataset. The dataset includes 545 samples with features like area, bedrooms, bathrooms, stories, and categorical variables (mainroad, guestroom, basement, hotwaterheating, airconditioning, parking, prefarea, furnishingstatus). The target is the house price.

# Dataset

Source: from kaggle
Details: 545 rows with columns:
Numerical: price (target), area, bedrooms, bathrooms, stories, parking
Categorical: mainroad, guestroom, basement, hotwaterheating, airconditioning, prefarea (yes/no), furnishingstatus (furnished, semi-furnished, unfurnished)

# Preprocessing:

Checked for nulls and data types.
Visualized distributions and correlations (boxplots, histograms, pairplots, heatmap).
Encoded categorical features: yes/no to 1/0, furnishingstatus to ordinal (0-2).

# Model and Methods

Model: LinearRegression
Evaluation Metrics: Mean Absolute Error (MAE), Mean Squared Error (MSE), Root Mean Squared Error (RMSE)

# Results

MAE: ~897,129
MSE: ~1.54e12
RMSE: ~1,239,430

Linear regression coefficients and predictions analyzed.
