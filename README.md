# CodeAlpha_CarPricePrediction

## Overview
This project predicts the selling price of used cars using machine learning regression models. It was completed as part of the CodeAlpha Data Science Internship (Task 3).

## Dataset
The CarDekho used-car dataset (299 samples after removing duplicates) with features such as present price, kilometres driven, fuel type, selling type, transmission, number of previous owners and car age.

## Workflow
1. Data loading and exploration
2. Data cleaning (removing duplicates)
3. Feature engineering (car age from year) and one-hot encoding of categorical columns
4. Data visualization (price distribution, correlation heatmap, scatter plots)
5. Train/test split (80/20) and feature scaling
6. Training and comparing three models: Linear Regression, Random Forest, Gradient Boosting
7. Evaluation using MAE, RMSE and R2 score
8. Feature importance and predicting the price of a new car

## Tools and Libraries
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

## How to Run
1. Clone this repository:
   ```
   git clone https://github.com/Altaf-Alii/CodeAlpha_CarPricePrediction.git
   ```
2. Install the required libraries:
   ```
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
3. Open `car_price_prediction.ipynb` in VS Code or Jupyter Notebook and run all cells.

## Results
The best model was Linear Regression with an R2 score of  0.7527 and a mean absolute error of 1.4725 lakhs lakhs on the test set.

## Author
Altaf Ali