
# ⚡ Electricity Consumption Forecasting
### Comparative Analysis of LSTM with Attention, SARIMA and Naive Forecasting

## 📌 Project Overview

This project focuses on electricity consumption forecasting using
time-series analysis and deep learning techniques.

Three forecasting approaches are evaluated:

- **Naive Forecast:** Baseline forecasting approach.
- **SARIMA:** Statistical time-series forecasting model.
- **LSTM with Attention:** Deep learning model designed to
  learn temporal patterns and relationships in electricity data.

The objective is to compare their forecasting performance using
standard error evaluation metrics.

## 🎯 Project Objectives

- Analyse historical hourly electricity consumption.
- Develop a Naive Forecast baseline.
- Implement a SARIMA forecasting model.
- Develop an LSTM model with an Attention mechanism.
- Evaluate and compare forecasting performance.
- Generate a 24-hour electricity consumption forecast.

## 🧠 Models Implemented

### 1. Naive Forecast
Used as a baseline to evaluate whether more advanced forecasting
models provide improvements.

### 2. SARIMA
A statistical time-series forecasting approach used to model
temporal patterns and seasonality.

### 3. LSTM with Attention
A deep learning forecasting approach combining Long Short-Term
Memory networks with an Attention mechanism.

## 📊 Model Evaluation

The models were evaluated using four metrics:

- MAE: Mean Absolute Error
- MSE: Mean Squared Error
- RMSE: Root Mean Squared Error
- MAPE: Mean Absolute Percentage Error

### Final Performance Comparison

| Metric | LSTM + Attention | Naive Forecast | SARIMA |
|:---|---:|---:|---:|
| MAE | **0.363607** | 0.381387 | 0.813162 |
| MSE | **0.255037** | 0.347912 | 1.001831 |
| RMSE | **0.505012** | 0.589841 | 1.000915 |
| MAPE | 51.684534 | **44.075560** | 156.743844 |

Lower values indicate better performance.

### Key Findings

- LSTM with Attention achieved the lowest MAE, MSE and RMSE.
- Naive Forecast achieved the lowest MAPE.
- SARIMA recorded higher errors across all four metrics.
- LSTM with Attention performed best on three of the four
  reported evaluation metrics.

**Evaluation note:** Test observations and forecast horizons
should be verified as identical before treating the comparison
as strictly fair. MAPE can also be sensitive to actual values
close to zero.

## 📈 Visualizations

### SARIMA: Actual vs Predicted

![SARIMA Actual vs Predicted](visualizations/G8_SARIMA_Actual_vs_Predicted.png)

### Final Model Comparison

![Final Model Comparison](visualizations/G9_Final_Model_Comparison.png)

## 📁 Project Structure

```text
Electricity-Consumption-Forecasting/
│
├── README.md
│
├── data/
│   └── hourly_electricity_data.csv
│
├── notebooks/
│   └── Electricity_Consumption_LSTM_Attention.ipynb
│
├── models/
│   ├── electricity_lstm_attention.keras
│   ├── sarima_model.pkl
│   └── scaler.pkl
│
├── results/
│   ├── electricity_24_hour_forecast.csv
│   ├── model_evaluation.csv
│   ├── sarima_evaluation.csv
│   ├── sarima_test_predictions.csv
│   ├── final_model_comparison.csv
│   └── final_model_comparison_summary.txt
│
├── visualizations/
│   ├── G8_SARIMA_Actual_vs_Predicted.png
│   └── G9_Final_Model_Comparison.png
│
└── docs/
    └── project_conclusion.txt
```

## ⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Statsmodels
- TensorFlow / Keras
- Google Colab
- Git and GitHub

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Pranjal06117/Electricity-Consumption-Forecasting.git
```

### 2. Navigate to the project

```bash
cd Electricity-Consumption-Forecasting
```

### 3. Open the notebook

Open:

`notebooks/Electricity_Consumption_LSTM_Attention.ipynb`

You can run it using Google Colab or Jupyter Notebook.

### 4. Model files

Pre-trained model files and evaluation results are
available in the `models/` and `results/` directories.

## 🔮 Forecast Output

The project includes a 24-hour electricity consumption
forecast saved in:

`results/electricity_24_hour_forecast.csv`

## 📝 Conclusion

The experimental results show that LSTM with Attention
achieved the lowest MAE, MSE and RMSE among the three
evaluated approaches.

The Naive Forecast achieved a lower MAPE, demonstrating
that model performance can vary depending on the evaluation
metric.

This project provides a comparative study of statistical,
baseline and deep learning approaches for electricity
consumption forecasting.

## 👨‍💻 Author

**Pranjal Gour**

GitHub: https://github.com/Pranjal06117

---

*Academic Capstone Project — Electricity Consumption Forecasting*
