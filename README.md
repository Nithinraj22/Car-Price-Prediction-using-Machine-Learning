# Car Price Prediction using Machine Learning
## Project Overview

This project focuses on predicting the selling price of used cars using Machine Learning techniques.

The goal is to build a regression model that can accurately estimate car prices based on features such as:

- Present Price

- Kilometers Driven

- Fuel Type

- Seller Type

- Transmission

- Owner Type

- Car Age

This project demonstrates end-to-end ML workflow including:

- Data Cleaning

- Feature Engineering

- Exploratory Data Analysis (EDA)

- Model Building

- Model Evaluation

## Problem Statement

Used car prices vary based on multiple factors.
The objective is to build a regression model that predicts the selling price of a car based on its attributes.

This can help:

- Car dealers set competitive prices

- Customers evaluate fair value

- Businesses automate price estimation

## Tools & Technologies Used

- Python

- Pandas – Data manipulation

- NumPy – Numerical operations

- Matplotlib & Seaborn – Data visualization

- Scikit-learn – Machine learning models

- Jupyter Notebook

## Dataset Description

The dataset contains the following features:

Feature	Description:

Car_Name	 -   Name of the car

Year	     -   Manufacturing year

Present_   -    Price	Current ex-showroom price (in lakhs)

Kms_Driven -	Kilometers driven

Fuel_Type	 -  Petrol/Diesel/CNG

Seller_Type	-   Dealer/Individual

Transmission -	 Manual/Automatic

Owner	       - Number of previous owners

Selling_Price	- Target variable

## Data Preprocessing

- Removed unnecessary columns (e.g., Car_Name)

- Created new feature: Car Age

- Converted categorical variables using encoding

- Checked for missing values

- Split data into train and test sets

## Exploratory Data Analysis (EDA)

- Correlation heatmap

- Price distribution analysis

- Feature importance visualization

- Relationship between Present Price & Selling Price

## Machine Learning Models Used

- Linear Regression

- Random Forest Regressor

- Decision Tree Regressor

## Model Evaluation Metrics

- R² Score

- Mean Absolute Error (MAE)

- Mean Squared Error (MSE)

## Results

- Random Forest performed better compared to Linear Regression.

- Present Price and Car Age were highly influential features.

- Model achieved strong R² score indicating good prediction capability.

## Key Insights

- Car price decreases significantly with age.

- Present price strongly impacts selling price.

- Diesel cars tend to have better resale value.

- Automatic cars generally have higher prices.

## Learning Outcome
1. Data Understanding & Cleaning
2. Exploratory Data Analysis (EDA)
3. Machine Learning Workflow
4. Model Evaluation
5. Business Understanding
6. End-to-End ML Pipeline Experience

" This project strengthened my understanding of regression modeling, feature engineering, and real-world predictive analysis."
