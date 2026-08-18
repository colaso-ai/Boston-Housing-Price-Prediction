# Boston-Housing-Price-Prediction

## 📌 Project Overview

Boston Housing Price Prediction is a Machine Learning project developed using Python and Scikit-learn. The project aims to predict the median value of houses based on various housing and socio-economic features.

The project includes data exploration, data analysis, visualization, feature correlation, data preprocessing, model training, cross-validation, and model evaluation.

---

## 🎯 Project Objective

The main objective of this project is to build a Machine Learning regression model that can predict house prices using different housing-related features.

---

## 📊 Dataset

The dataset contains information about housing characteristics and their corresponding median house values.

### Important Features

- `CRIM` – Per capita crime rate
- `ZN` – Proportion of residential land
- `INDUS` – Proportion of non-retail business areas
- `CHAS` – Charles River dummy variable
- `NOX` – Nitric oxide concentration
- `RM` – Average number of rooms per dwelling
- `AGE` – Proportion of owner-occupied units built before 1940
- `DIS` – Distance to employment centers
- `RAD` – Accessibility to radial highways
- `TAX` – Property tax rate
- `PTRATIO` – Pupil-teacher ratio
- `B` – Demographic-related feature
- `LSTAT` – Percentage of lower-status population
- `MEDV` – Median value of owner-occupied homes

---

## 🔍 Exploratory Data Analysis

The project performs Exploratory Data Analysis (EDA) to understand the dataset and relationships between different features.

### EDA Steps

- Dataset inspection
- Checking data types
- Statistical analysis
- Feature analysis
- Correlation analysis
- Scatter matrix visualization
- Relationship analysis between features and house prices

---

## 📈 Correlation Analysis

Correlation analysis is used to understand which features have a strong relationship with house prices.

Some important observations include:

- `RM` has a strong positive relationship with `MEDV`.
- `LSTAT` has a strong negative relationship with `MEDV`.
- Other features such as `PTRATIO`, `INDUS`, and `TAX` also show relationships with house prices.

---

## 🤖 Machine Learning Models

The project explores different regression algorithms:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor

These models are trained using the processed housing dataset.

---

## ⚙️ Data Preprocessing

The project includes a preprocessing pipeline to prepare the data before training the Machine Learning model.

The preprocessing workflow includes:

- Separating features and target variable
- Handling numerical features
- Transforming the data
- Preparing training and testing data
- Applying the preprocessing pipeline to the dataset

---

## 📏 Model Evaluation

The models are evaluated using:

### RMSE – Root Mean Squared Error

RMSE measures the average difference between the predicted house prices and the actual house prices.

The project also uses **10-fold Cross-Validation** to evaluate model performance.

### Cross-Validation Result

- Mean RMSE: approximately **5.03**
- Standard Deviation: approximately **1.06**

### Final Test Result

- Final Test RMSE: approximately **4.14**

---

## 💾 Model Saving

The trained Machine Learning model is saved using Joblib.

```text
colaso.joblib
