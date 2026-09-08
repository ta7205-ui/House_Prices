# Residential Real Estate Valuation Model

## Executive Summary
I designed a machine learning regression model to predict residential property valuations based on 79 explanatory variables, serving as a quantitative approach to automated real estate underwriting.

*(Originally developed for the Kaggle House Prices: Advanced Regression Techniques competition: To see the competition details, visit https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/overview.)

## Project Design
The goal of this project is to create a model that can predict the sale price of homes based on features such as size, furnishing, and proximity to urban facilities. The data comprises homes in Iowa sourced during the years 2006-2010. I used Random Forest regression with K-fold Cross Validation for increased training capabilities on a small dataset (1460 observations). Some features (pool, fencing, fireplace, etc.) had considerably high rates of missing data, but I included them in the regression due to TensorFlow's Decision Forests' strong capability of supporting missing values. 

The model predicts housing prices with a RMSE of 29,083.9 (~16% margin of error). For context, the median house price in the dataset is $180,000. While trained on historical Iowa housing data, the underlying Random Forest architecture can be generalized and retrained on recent, geographically diverse datasets to support automated valuation models (AVMs) in other target markets.
