# Rainfall Time Series Forecasting

## Project Overview

This project focuses on analysing historical rainfall data and developing statistical and machine learning models to forecast monthly rainfall patterns.

The project uses historical rainfall observations from Changi Climate Station, Singapore, to forecast:

1. Monthly total rainfall.
2. Monthly highest daily rainfall.

Multiple forecasting techniques are implemented and evaluated to identify suitable models for each forecasting target.

## Objectives

- Analyse historical rainfall patterns and trends.
- Perform data cleaning and preprocessing.
- Explore monthly and seasonal rainfall patterns.
- Develop statistical and machine learning forecasting models.
- Compare forecasting models using appropriate evaluation metrics.
- Evaluate selected models against a Seasonal Naive baseline.
- Generate 12-month rainfall forecasts.
- Interpret the forecasting results and identify project limitations.

## Dataset Information

The project uses three rainfall datasets:

- `rainfall-monthly-total.csv`
- `rainfall-monthly-highest-daily-total.csv`
- `rainfall-monthly-number-of-rain-days.csv`

**Dataset details:**

| Attribute | Description |
|---|---|
| Location | Changi Climate Station, Singapore |
| Historical period | January 1982 – June 2020 |
| Number of observations | 462 per dataset |
| Forecast period | July 2020 – June 2021 |
| Data frequency | Monthly |

The primary forecasting targets are monthly total rainfall and monthly highest daily rainfall.

## Technologies and Libraries

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn
- SciPy

## Forecasting Models

Four forecasting approaches were evaluated:

1. **Seasonal Naive:** Used as a baseline model by repeating the previous year's seasonal values.
2. **Holt-Winters:** Applied exponential smoothing to capture level, trend, and seasonal patterns.
3. **SARIMA:** Used to model seasonal and non-seasonal patterns in rainfall time-series data.
4. **Random Forest:** Applied machine learning with engineered time-based and lag features.

## Model Evaluation

The models were evaluated using:

- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted values.
- **RMSE (Root Mean Squared Error):** Measures prediction error while giving greater weight to larger errors.
- **sMAPE (Symmetric Mean Absolute Percentage Error):** Measures relative forecasting error.
- **Walk-forward Cross-Validation:** Evaluates model performance across multiple chronological validation periods.

A chronological holdout dataset was also used for final model evaluation.

## Model Selection and Results

The selected models and their evaluation results are shown below.

| Forecasting Target | Selected Model | Holdout MAE | RMSE | sMAPE (%) | CV Mean MAE |
|---|---|---:|---:|---:|---:|
| Monthly Total Rainfall | SARIMA | 76.00 | 88.29 | 58.99 | 74.17 |
| Monthly Highest Daily Rainfall | Random Forest | 17.38 | 21.93 | 47.63 | 16.88 |

### Baseline Comparison

The selected models were compared against the Seasonal Naive baseline.

| Forecasting Target | Model | Holdout Improvement | CV Improvement |
|---|---|---:|---:|
| Monthly Total Rainfall | SARIMA | 6.81% | 9.73% |
| Monthly Highest Daily Rainfall | Random Forest | -0.05% | 11.93% |

A positive improvement indicates lower MAE than the baseline. A negative improvement indicates slightly higher MAE than the baseline.

## Forecast Results

The selected models generated forecasts for July 2020 to June 2021.

| Forecasting Target | Highest Forecast | Forecast Month |
|---|---:|---|
| Monthly Total Rainfall | 323.9 mm | December 2020 |
| Monthly Highest Daily Rainfall | 79.02 mm | December 2020 |

These are historical model-generated forecasts based on data available up to June 2020, not current weather predictions.

## Project Workflow

1. Data loading and inspection.
2. Data cleaning and preprocessing.
3. Exploratory Data Analysis (EDA).
4. Time-series visualization and seasonal analysis.
5. Feature engineering for machine learning.
6. Chronological train-test splitting.
7. Forecasting model development.
8. Walk-forward cross-validation.
9. Model comparison and selection.
10. Seasonal Naive baseline comparison.
11. Final model evaluation.
12. Twelve-month forecasting.
13. Forecast visualization and business interpretation.
14. Conclusion and limitations.

## Project Structure

```text
Rainfall-Time-Series-Forecasting/
│
├── Rainfall_Time_Series_Forecasting.ipynb
│
├── rainfall-monthly-total.csv
├── rainfall-monthly-highest-daily-total.csv
├── rainfall-monthly-number-of-rain-days.csv
│
├── README.md
└── requirements.txt
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the project directory

```bash
cd Rainfall-Time-Series-Forecasting
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Rainfall_Time_Series_Forecasting.ipynb` and execute the notebook cells in order.

## Key Findings

- Rainfall observations show seasonal patterns that can be analysed using time-series techniques.
- SARIMA was selected for monthly total rainfall forecasting.
- Random Forest was selected for monthly highest daily rainfall forecasting.
- SARIMA outperformed the Seasonal Naive baseline on both holdout and cross-validation evaluations for monthly total rainfall.
- Random Forest improved cross-validation MAE over the baseline for monthly highest daily rainfall, but did not improve holdout MAE.
- Forecast accuracy is moderate, so the predictions should be interpreted with caution.

## Limitations

- The historical dataset ends in June 2020.
- The analysis is limited to Changi Climate Station, Singapore.
- Forecast accuracy is moderate.
- Monthly forecasts cannot identify the exact dates of extreme rainfall events.
- Forecast outputs are estimates and should not be used as official weather warnings.

## Conclusion

This project demonstrates the application of statistical time-series forecasting and machine learning techniques to historical rainfall data. It includes data preprocessing, exploratory analysis, feature engineering, model development, chronological validation, baseline comparison, and forecasting.

The project provides practical experience in developing and evaluating forecasting models while understanding their performance, limitations, and potential applications.
