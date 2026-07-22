# 🏡 House Price Prediction using Machine Learning

## 📌 Project Overview

House price prediction is an important real-world regression problem in real estate analytics. This project develops an end-to-end Machine Learning pipeline to accurately predict residential house prices using the Ames Housing dataset.

The workflow includes data preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, and comparison of multiple regression algorithms to identify the best-performing model.

---

## 📂 Dataset

- Dataset: House Prices - Advanced Regression Techniques
- Source: Kaggle
- Records: 1,460
- Features: 81

Target Variable:
- SalePrice

---

## 🚀 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Joblib

---

## 📊 Exploratory Data Analysis

The project includes:

- Missing Value Analysis
- Correlation Heatmap
- Sale Price Distribution
- Outlier Detection
- Neighborhood Analysis
- Feature Correlation
- Data Visualization

---

## ⚙️ Data Preprocessing

- Missing Value Treatment
- Median Imputation
- Mode Imputation
- One-Hot Encoding
- Feature Scaling
- Feature Engineering

Created Features:

- TotalBathrooms
- TotalPorchSF
- HouseAge

---

## 🤖 Machine Learning Models

The following regression algorithms were implemented:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- XGBoost Regressor

---

## 📈 Model Performance

| Model | R² Score |
|-------|-----------|
| XGBoost | **0.9167** |
| Random Forest | **0.8949** |
| Decision Tree | **0.7748** |
| Linear Regression | **0.6430** |

🏆 Best Model: **XGBoost Regressor**

---

## 📷 Visualizations

- Sale Price Distribution
- Correlation Heatmap
- Actual vs Predicted Prices
- Residual Plot
- Feature Importance
- Model Comparison

---

## 💡 Business Insights

- Overall Quality significantly influences house prices.
- Larger living areas generally command higher prices.
- Garage capacity positively impacts market value.
- Newly constructed houses tend to sell at higher prices.
- XGBoost provided the most accurate predictions.

---

## 📌 Future Improvements

- Hyperparameter Optimization using Optuna
- Model Deployment using Streamlit
- Real-Time Price Prediction Web Application
- Feature Selection Techniques
- SHAP Explainability

---

## 📂 Project Workflow

Dataset → Data Cleaning → EDA → Feature Engineering → Model Training → Model Evaluation → Model Comparison → Model Saving

---

## ⭐ Conclusion

This project demonstrates an end-to-end Machine Learning regression pipeline for predicting house prices. Among all evaluated models, XGBoost achieved the highest prediction accuracy with an R² score of approximately **0.92**, making it the best-performing algorithm for this dataset.

---

## 👩‍💻 Author

**Aditi Patil**

GitHub: https://github.com/Aditii800

LinkedIn: *(Add your LinkedIn profile here)*
