# 🎬 Movie Ratings Prediction & "Greenlight" Tool

## Project Overview
This project explores global movie data spanning multiple decades to identify the key factors that drive audience ratings. The primary business objective is to build a robust predictive machine learning model that acts as a "Greenlight" Tool, empowering studio executives and content strategists to make data-driven decisions on which movie concepts to fund and produce.

## Dataset & Setup
To run the notebook locally, please download the dataset from Kaggle and place it in the main directory:
🔗 **[IMDB Movies Dataset (Kaggle)](https://www.kaggle.com/datasets/raedaddala/imdb-movies-from-1960-to-2023)**

The original dataset consists of over 6,600 movies containing features such as:
* **Production Attributes:** Budget, Duration, MPA Ratings, Release Date
* **Creative Talent:** Directors, Writers, Stars
* **Performance Metrics:** IMDb Ratings, Audience Votes, Gross Revenue (Worldwide & US/Canada)

## Methodology & Feature Engineering
To predict movie success, the project follows an end-to-end data science pipeline:
1. **Data Cleaning & Processing:** Handled missing values (e.g., imputing durations with medians, replacing missing MPA ratings with 'Unrated'), converted string values (votes, duration) into workable numerics, and exploded genre strings for granular analysis.
2. **Feature Engineering:** Created highly predictive engineered features including:
   * **Star Power & Director Power:** Quantified the historical impact of the creative team on past audience ratings to capture the "draw" of specific actors and directors.
   * **Release Seasonality:** Engineered features based on release dates to capture seasonal viewing trends.
3. **Exploratory Data Analysis (EDA):** Analyzed Rating distribution over time, Genre impact, Talent distributions, and Budget vs. Rating correlations.
4. **Machine Learning Models:** Evaluated both classification and regression algorithms, including:
   * K-Means Clustering
   * Decision Tree (with hyperparameter tuning and pruning)
   * Random Forest Regression
   * XGBoost Gradient Boosting
   * Support Vector Regression (SVR)
   * Regularized Linear Models (Ridge & Lasso)

## The "Greenlight" Tool
The final model was deployed into a practical, scenario-based "Greenlight" function. This tool allows executives to input proposed movie attributes and receive a predicted IMDb rating. 

## 💻 Tech Stack
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy, AST, Regex
* **Machine Learning:** Scikit-Learn, XGBoost
* **Visualization:** Matplotlib, Seaborn