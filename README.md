# California Housing Price Prediction ML Project

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.3+-orange.svg)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.0+-yellow.svg)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.24+-green.svg)](https://numpy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-3.7+-red.svg)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-0.12+-purple.svg)](https://seaborn.pydata.org/)
[![Status](https://img.shields.io/badge/Status-Complete-brightgreen.svg)]()

## 🏠 Project Overview

This project implements a **comprehensive machine learning system for predicting California housing prices** using advanced regression techniques and extensive exploratory data analysis. The system provides **accurate price predictions** with detailed insights into housing market patterns, featuring data preprocessing, feature engineering, multiple ML algorithms, and model optimization.

### 🎯 Key Objectives

✔ **Advanced Data Preprocessing**: Handle missing values, feature scaling, and categorical encoding  
✔ **Feature Engineering**: Create meaningful features like rooms per household, bedrooms per room  
✔ **Multiple ML Models**: Linear Regression, Random Forest, Gradient Boosting, SVM  
✔ **Model Optimization**: Hyperparameter tuning with GridSearchCV and RandomizedSearchCV  
✔ **Geographic Analysis**: Longitude/latitude impact on housing prices  
✔ **Performance Evaluation**: RMSE, MAE, R², MAPE metrics with comprehensive comparison  
✔ **Clustering Analysis**: K-Means clustering for market segmentation  
✔ **Feature Selection**: Random Forest importance and statistical feature selection  

---

## 🗂️ Project Structure

```
california-housing-prediction/
│
├── 📁 data/
│   └── housing.csv                      # California housing dataset (20,640 records)
│
├── 📁 notebooks/
│   ├── California_Housing_Price_Prediction.ipynb  # Main analysis notebook
│   └── california_housing_price_prediction.py     # Python script version
│
├── README.md                            # Project documentation (this file)
├── requirements.txt                     # Python dependencies
└── LICENSE                              # MIT License
```


## 🔍 Analysis Highlights

### 1. **Dataset Overview**
- **Records**: 20,640 housing districts across California
- **Features**: 10 original features including geographic coordinates, housing characteristics, and demographics
- **Target Variable**: Median house value in USD
- **Missing Data**: 207 missing values in total_bedrooms column handled via median imputation
- **Price Distribution**: Right-skewed distribution with median around $180,000

### 2. **Data Preprocessing & Feature Engineering**
- **Missing Values**: Median imputation for total_bedrooms feature
- **Feature Scaling**: StandardScaler applied to all numerical features
- **Categorical Encoding**: One-hot encoding for ocean_proximity categories
- **New Features Created**:
  - rooms_per_household: Household size indicator
  - bedrooms_per_household: Bedroom density metric
  - population_per_household: Population density per household
  - bedrooms_per_room: Space utilization ratio

### 3. **Model Performance Comparison**

| Algorithm | RMSE ($) | R² Score | MAE ($) | MAPE (%) | Performance Rank |
|-----------|----------|----------|---------|-----------|------------------|
| **Random Forest** | **50,786** | **0.803** | **32,861** | **18.6** | **Best** |
| **Gradient Boosting** | **53,751** | **0.780** | **36,615** | **20.7** | **Second** |
| **Decision Tree** | 72,481 | 0.599 | 44,703 | 24.5 | **Third** |
| Linear Regression | 71,066 | 0.615 | 50,542 | 29.7 | Fourth |
| Ridge Regression | 71,069 | 0.615 | 50,542 | 29.7 | Fifth |
| Lasso Regression | 71,072 | 0.615 | 50,543 | 29.7 | Sixth |

### 4. **Key Performance Insights**
- **Best Model**: Random Forest achieves 80.3% variance explained with lowest prediction errors
- **Ensemble Advantage**: Tree-based ensemble methods (Random Forest, Gradient Boosting) significantly outperform linear models
- **Linear Model Similarity**: Linear, Ridge, and Lasso show nearly identical performance, suggesting minimal multicollinearity impact
- **Error Analysis**: Random Forest reduces RMSE by ~$20,000 compared to linear models
- **Prediction Accuracy**: Best model achieves 18.6% MAPE, meaning average prediction error is under 19%

## 🤝 Contributing

Contributions are welcome! Please feel free to submit issues, fork the repository, and create pull requests for any improvements.

## 📞 Contact

**Ahmed Maher Abd Rabbo**
- 💼 [LinkedIn](https://www.linkedin.com/in/ahmed-maherr/)
- 📊 [Kaggle](https://kaggle.com/ahmedmaherabdrabbo)
- 📧 Email: ahmedbnmaher1@gmail.com
- 💻 [GitHub](https://github.com/AhmedMaherAbdRabbo)


## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.