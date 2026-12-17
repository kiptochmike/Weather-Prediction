# 🌦️ Weather Prediction Using Machine Learning and Deep Learning

## 📌 Project Overview

This project focuses on forecasting daily maximum temperatures using historical weather data from Seattle, Washington. It applies data science, statistical analysis, machine learning and deep learning techniques to identify weather patterns and predict the following day's maximum temperature.

The project evaluates multiple forecasting algorithms to determine which approach provides the most accurate predictions.

## 🎯 Objectives

- Explore and understand historical weather patterns.
- Perform data cleaning, preprocessing and exploratory data analysis.
- Analyse temperature trends, seasonality and autocorrelation.
- Develop forecasting models using historical temperature observations.
- Compare machine learning and deep learning approaches.
- Evaluate model performance using appropriate regression metrics.

## 📊 Dataset

**Dataset:** Seattle Weather Dataset

- Total observations: 1,461 daily records.
- Features: Date, precipitation, maximum temperature, minimum temperature, wind and weather condition.
- Target variable: Next-day maximum temperature (`temp_max`).
- Historical input window: Previous 30 days.
- Training and testing split: 80% training and 20% testing.

## 🛠️ Technologies and Libraries

- **Programming Language:** Python
- **Development Environment:** Jupyter Notebook
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Statistical Analysis:** Statsmodels
- **Machine Learning:** Scikit-learn
- **Gradient Boosting:** XGBoost
- **Deep Learning:** TensorFlow / Keras

## 🔬 Project Workflow

1. Data collection and loading.
2. Data inspection and understanding.
3. Data preprocessing and cleaning.
4. Exploratory Data Analysis (EDA).
5. Time-series decomposition.
6. Autocorrelation analysis.
7. Stationarity testing using the Augmented Dickey-Fuller test.
8. Forecasting data preparation using a 30-day sliding window.
9. Baseline forecasting.
10. Machine learning model development.
11. Deep learning model development using LSTM.
12. Model evaluation and comparison.
13. Residual analysis and interpretation.
14. Conclusions and recommendations.

## 🤖 Models Implemented

- Persistence Baseline
- Linear Regression
- Ridge Regression
- Random Forest Regressor
- Long Short-Term Memory (LSTM)
- XGBoost Regressor

## 📈 Model Performance Comparison

The models were evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE) and R² score.

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Persistence Baseline | 2.3610 | 3.0728 | 0.8293 |
| Linear Regression | **2.2634** | 2.8631 | 0.8518 |
| Ridge Regression | 2.2842 | **2.8536** | **0.8528** |
| Random Forest | 2.4709 | 3.1362 | 0.8222 |
| LSTM | 2.4510 | 3.0133 | 0.8358 |
| XGBoost | 2.4704 | 3.1394 | 0.8218 |

*Lower MAE and RMSE indicate better performance, while higher R² indicates better explanatory performance.*

## 🏆 Key Findings

- Linear Regression achieved the lowest MAE of approximately 2.26°C.
- Ridge Regression achieved the lowest RMSE of approximately 2.85°C and the highest R² of approximately 0.853.
- Both linear models outperformed the persistence baseline across all three evaluation metrics.
- LSTM, Random Forest and XGBoost did not outperform the linear models.
- More complex models did not necessarily produce better forecasting results.

## 📉 Visualizations

The project includes:

- Weather condition distribution.
- Daily and monthly temperature trends.
- Temperature distributions.
- Correlation heatmaps.
- Time-series decomposition.
- Autocorrelation plots.
- Actual versus predicted temperatures.
- Model performance comparisons.
- Residual analysis.

## ⚠️ Limitations

- The dataset contains a relatively small number of observations.
- Forecasting primarily relies on historical maximum temperatures.
- The dataset represents Seattle's weather conditions and may not generalize to other geographical locations.
- Sudden weather changes and extreme temperature events remain challenging to predict.

## 🚀 Future Improvements

- Incorporate additional meteorological variables such as humidity and atmospheric pressure.
- Explore larger historical weather datasets.
- Apply time-series cross-validation and systematic hyperparameter optimization.
- Investigate multivariate forecasting and hybrid models.
- Develop a web-based weather forecasting application.
- Explore applications in agricultural forecasting and climate monitoring.

## 👨‍💻 Author

**Mike Kiptoch Chesang**

Data Science | Machine Learning | Artificial Intelligence

- GitHub: [@kiptochmike](https://github.com/kiptochmike)

---

⭐ If you find this project interesting, consider giving the repository a star!

**Project Focus:** Time-Series Forecasting | Machine Learning | Deep Learning | Weather Prediction
