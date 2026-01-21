# 🏠 House Price Prediction Using Machine Learning

## 📌 Project Overview
This project focuses on predicting house sale prices using machine learning regression techniques.  
The dataset used is from the **Kaggle House Prices – Advanced Regression Techniques** competition.

The objective is to analyze housing features, perform exploratory data analysis (EDA), preprocess data, and build a regression model that predicts house prices accurately.


## 🎯 Problem Statement
Predict the **SalePrice** of residential houses based on various numerical and categorical features such as:
- Lot area
- Overall quality
- Year built
- Number of rooms
- Neighborhood
- Garage and basement features

This is a **supervised regression problem**.


## 📂 Dataset
- Source: Kaggle – *House Prices: Advanced Regression Techniques*
- Files used:
  - `train.csv`
  - `test.csv`

> ⚠️ Note:  
> The Kaggle API is used when running in Google Colab.  
> For GitHub or local execution, ensure the CSV files are present in the project directory.


## 🛠️ Technologies & Libraries Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn


## 🔍 Exploratory Data Analysis (EDA)
Key analysis steps include:
- Understanding data shape and structure
- Identifying missing values
- Analyzing the target variable (`SalePrice`)
- Detecting skewness in the target distribution

### Target Variable Transformation
- `SalePrice` showed positive skew
- Applied **log1p transformation** to normalize the distribution
- This improves model performance and stability


## ⚙️ Data Preprocessing
- Handling missing values
- Separating numerical and categorical features
- Encoding categorical variables
- Feature selection


## 🤖 Model Building
- Machine learning regression model applied
- Target variable trained on log-transformed values
- Model trained using training dataset features


## 📊 Model Evaluation
- Performance evaluated using **RMSE (Root Mean Squared Error)**
- RMSE is suitable as it penalizes large errors and aligns with Kaggle’s evaluation metric


## 📈 Results
- The model successfully learns relationships between housing features and sale prices
- Log transformation significantly improves prediction stability


## 🚧 Limitations
- Limited feature engineering
- No hyperparameter tuning
- Advanced ensemble models not used


## 🔮 Future Improvements
- Implement advanced models (Random Forest, Gradient Boosting, XGBoost)
- Perform hyperparameter tuning
- Add cross-validation
- Improve feature engineering
- Add feature importance analysis

