# Ecommerce Sales Revenue Prediction

## Project Overview

This project predicts **ecommerce sales revenue** using Machine Learning. The model is trained on an ecommerce sales dataset to estimate the revenue generated from customer orders.

## Dataset

The dataset contains 5,000 ecommerce sales records with the following features:

* Order ID
* Order Date
* Customer ID
* Product Category
* Region
* Quantity
* Unit Price
* Discount
* Payment Method
* Delivery Days
* Customer Rating
* Revenue (Target)

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Joblib

## Machine Learning Model

* Random Forest Regressor

## Workflow

1. Load the dataset
2. Clean the data
3. Handle missing values
4. Convert categorical data
5. Create new features
6. Split the dataset
7. Train the model
8. Evaluate the model
9. Predict revenue
10. Save the trained model

## Model Performance

| Metric   | Value  |
| -------- | ------ |
| R² Score | 0.9986 |
| MAE      | 20.73  |
| RMSE     | 31.20  |

## Project Structure

```text
Ecommerce-Sales-Prediction/
│
├── dataset/
│   └── ecommerce_sales_analytics_5000.csv
├── notebook/
│   └── Ecommerce_Sales_Prediction.ipynb
├── model/
│   └── ecommerce_sales_model.pkl
├── README.md
├── requirements.txt
└── processed_ecommerce_sales.csv
```

## Installation

```bash
pip install pandas numpy matplotlib scikit-learn joblib
```

## Run the Project



Open the notebook and run all cells.

## Future Improvements

* Hyperparameter tuning
* XGBoost implementation
* Streamlit web application
* Flask API deployment
