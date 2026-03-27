# House Price Prediction using Machine Learning

## Overview
A machine learning project that predicts house prices based on features 
like crime rate, number of rooms, location, and more. Built using Linear 
Regression and Random Forest Regressor and compared both models.

## Problem Statement
Buying a house is one of the biggest decisions in life. This project 
uses machine learning to predict house prices accurately based on 
various features, helping buyers and sellers make informed decisions.

## Dataset
- Name: Boston Housing Dataset
- Records: 506 houses
- Features: 13 (crime rate, rooms, age, distance, tax, etc.)
- Target: House price in $1000s (medv column)

## Technologies Used
- Python 3
- Google Colab
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn

## ML Models Used
| Model | RMSE | R2 Score |
|---|---|---|
| Linear Regression | 4.93 | 0.71 |
| Random Forest | 3.12 | 0.89 |

Random Forest performed better with 31% lower RMSE.

## Project Workflow
1. Loaded Boston Housing dataset
2. Explored data — checked missing values, statistics
3. Visualized price distribution and feature correlations
4. Split data into 80% training and 20% testing
5. Trained Linear Regression model
6. Trained Random Forest model
7. Compared both models using RMSE and R2 score
8. Visualized feature importance

## Key Findings
- LSTAT (% lower status population) is the strongest predictor of price
- RM (average number of rooms) positively affects price
- Random Forest outperforms Linear Regression significantly

## How to Run
1. Open `house_price_prediction.ipynb` in Google Colab
2. Run all cells in order (Runtime → Run all)
3. View results, charts, and predictions at the end

## Results
- Best Model: Random Forest Regressor
- R2 Score: 0.89 (model explains 89% of price variation)
- RMSE: 3.12 (average prediction error of $3,120)

## Author
- Name: [Your Name]
- Domain: AI & ML | B.Tech IT 2nd Year
- GitHub: [your github link]
- LinkedIn: [your linkedin link]
