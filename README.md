# Rainfall-Time-Series-Forecasting

## Project Overview

This project uses statistical time-series forecasting and machine learning techniques to analyse historical rainfall data and predict future rainfall patterns.

The project focuses on two forecasting objectives:

1. Predict monthly total rainfall.
2. Predict monthly highest daily rainfall (the maximum daily rainfall recorded within each month).

The dataset is collected from Changi Climate Station, Singapore.

## Business Objectives

- Analyse historical rainfall patterns and trends.
- Identify monthly and yearly rainfall seasonality.
- Compare statistical and machine learning forecasting models.
- Forecast monthly total rainfall for the next 12 months.
- Forecast the monthly maximum daily rainfall statistic.
- Evaluate model performance using appropriate metrics.

## Dataset Information

The project uses three CSV files:

| Dataset | Description |
|---|---|
| rainfall-monthly-total.csv | Monthly total rainfall |
| rainfall-monthly-highest-daily-total.csv | Highest daily rainfall recorded within each month |
| rainfall-monthly-number-of-rain-days.csv | Number of rainy days per month |

**Location:** Changi Climate Station, Singapore  
**Historical period:** January 1982 – June 2020  
**Total observations:** 462 monthly records

## Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn

## Machine Learning and Forecasting Models

Four forecasting approaches were implemented and evaluated:

1. **Seasonal Naive:** Baseline forecasting using previous seasonal observations.
2. **Holt-Winters:** Exponential smoothing with trend and seasonal components.
3. **SARIMA:** Seasonal Autoregressive Integrated Moving Average.
4. **Random Forest:** Machine learning model using lag features, rolling statistics, and calendar features.

## Project Workflow

1. Data loading and understanding.
2. Data cleaning and preprocessing.
3. Exploratory Data Analysis (EDA).
4. Monthly and yearly rainfall trend analysis.
5. Outlier investigation.
6. Seasonal decomposition.
7. Time-series feature engineering.
8. Model development and training.
9. Chronological holdout evaluation.
10. Walk-forward cross-validation.
11. Model comparison and selection.
12. Twelve-month rainfall forecasting.
13. Residual diagnostics.
14. Forecast validation.
15. Business insights and conclusion.

## Model Evaluation

The models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Symmetric Mean Absolute Percentage Error (sMAPE)

### Final Model Results

| Forecasting Target | Selected Model | MAE | RMSE | sMAPE |
|---|---|---:|---:|---:|
| Monthly total rainfall | SARIMA | 76.00 | 88.29 | 58.99% |
| Monthly highest daily rainfall | Random Forest | 17.38 | 21.93 | 47.63% |

### Forecast Results

The selected models generated the following 12-month forecasts:

- **Highest predicted monthly total rainfall:** 323.9 mm (December 2020).
- **Highest predicted monthly maximum daily rainfall:** 79.02 mm (December 2020).

## Project Structure

```text
Rainfall-Time-Series-Forecasting/
│
├── Rainfall_Time_Series_Forecasting.ipynb
├── README.md
├── requirements.txt
│
└── Data/
    ├── rainfall-monthly-total.csv
    ├── rainfall-monthly-highest-daily-total.csv
    └── rainfall-monthly-number-of-rain-days.csv
```

## Installation and Execution

### 1. Install Python

Install Python 3.10 or later.

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 4. Run the project

Open `Rainfall_Time_Series_Forecasting.ipynb` and execute the cells sequentially.

The notebook can also be executed using Google Colab after uploading the dataset.

## Project Outputs

- Rainfall distribution and trend visualisations.
- Monthly seasonality analysis.
- Seasonal decomposition plots.
- Outlier analysis.
- Model comparison results.
- Walk-forward validation results.
- Residual diagnostic plots.
- Twelve-month rainfall forecasts.
- Forecast visualisations.
- Final business insights.

## Limitations

- The dataset ends in June 2020, so the forecast period is July 2020 to June 2021.
- The dataset represents Changi Climate Station, Singapore.
- Monthly maximum daily rainfall represents the highest daily rainfall within each month; the exact future rainfall event date cannot be predicted.
- Forecast values are estimates and should not be treated as official weather warnings.
- Forecast performance depends on historical data patterns and model accuracy.

## Conclusion

This project demonstrates the application of statistical time-series forecasting and machine learning for rainfall analysis.

SARIMA was selected for monthly total rainfall, while Random Forest was selected for monthly highest daily rainfall based on the model evaluation process.

The project provides insights into historical rainfall patterns and demonstrates how forecasting techniques can support preliminary rainfall analysis and planning.
