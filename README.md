# 🏠 House Price Prediction

## Internship Project – Week 1

### 📌 Project Overview

This project focuses on predicting house prices using Machine Learning techniques. The goal is to build regression models that estimate house prices based on various property features such as area, number of bedrooms, bathrooms, stories, parking facilities, furnishing status, and other amenities.

The project includes data preprocessing, exploratory data analysis, model training, evaluation, visualization, and business insights.

---

## 🎯 Objectives

* Load and explore a real-world housing dataset.
* Clean and preprocess the data.
* Convert categorical variables into numerical format.
* Train and evaluate regression models.
* Compare model performance.
* Visualize important patterns in the dataset.
* Identify the key factors influencing house prices.

---

## 📂 Dataset

**Dataset:** Housing Prices Dataset

Source: Kaggle

https://www.kaggle.com/datasets/yasserh/housing-prices-dataset

The dataset contains **545 records** and **13 features**, including:

* Price (Target Variable)
* Area
* Bedrooms
* Bathrooms
* Stories
* Main Road Access
* Guest Room
* Basement
* Hot Water Heating
* Air Conditioning
* Parking
* Preferred Area
* Furnishing Status

---

## 🛠️ Technologies Used

* Python 3
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 🔄 Project Workflow

### 1. Data Loading & Exploration

* Loaded dataset using Pandas
* Examined dataset structure
* Identified target and feature variables
* Checked missing values and duplicates

### 2. Data Cleaning

* Removed duplicate records
* Encoded categorical variables using One-Hot Encoding
* Prepared dataset for machine learning models

### 3. Model Building

Two regression models were implemented:

#### Linear Regression

A simple and interpretable regression model used as the baseline.

#### Random Forest Regressor

An ensemble learning model based on multiple decision trees.

---

## 📊 Model Performance

| Model                   |       MAE |      RMSE | R² Score |
| ----------------------- | --------: | --------: | -------: |
| Linear Regression       |   970,043 | 1,324,507 |    0.653 |
| Random Forest Regressor | 1,021,546 | 1,400,656 |    0.612 |

### Best Performing Model

✅ Linear Regression

The Linear Regression model achieved the highest R² score and lower error values compared to the Random Forest model.

---

## 📈 Visualizations

The project includes the following visualizations:

1. House Price Distribution Histogram
2. Correlation Heatmap
3. Actual vs Predicted House Price Scatter Plot

All generated charts are available in the `charts/` directory.

---

## 🔍 Key Findings

* House area is one of the strongest predictors of house price.
* Bathrooms, stories, parking availability, and furnishing status significantly influence property value.
* Houses with larger areas and better amenities generally have higher prices.
* Linear Regression outperformed Random Forest for this dataset.

---

## 💡 Business Recommendation

Real estate businesses should prioritize property size, amenities, and furnishing quality when estimating property values. Data-driven pricing strategies can improve valuation accuracy and support better decision-making.

---

## 📁 Project Structure

```text
HousePricePrediction_Sumit/
│
├── Housing.csv
├── analysis.ipynb
├── summary.docx
│
└── charts/
    ├── price_distribution.png
    ├── correlation_heatmap.png
    └── actual_vs_predicted.png
```

---

## 👨‍💻 Author

**Sumit Purnapatre**

Electronics and Computer Engineering (ECE)

Internship Project – Week 1
