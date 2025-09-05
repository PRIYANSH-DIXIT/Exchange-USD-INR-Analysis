# USD-INR Exchange Rate Analysis and Forecasting

A comprehensive time series analysis and forecasting project for USD to INR exchange rates using statistical and machine learning models.

## 📋 Project Overview

This project analyzes historical USD to INR exchange rate data from January 2000 to December 2023 and implements various forecasting models to predict future exchange rates. The analysis includes both traditional statistical methods (ARIMA, SARIMA) and modern machine learning approaches (RNN, LSTM).

## 🎯 Objectives

1. **Exploratory Data Analysis (EDA)**: Understanding patterns and characteristics in USD-INR exchange rate data
2. **Statistical Modeling**: Implementing traditional time series forecasting methods
3. **Machine Learning**: Applying deep learning techniques for improved prediction accuracy
4. **Model Comparison**: Evaluating and comparing different forecasting approaches
5. **Performance Analysis**: Using metrics like RMSE, MAE, and MAPE to assess model performance

## 📊 Dataset

- **Source**: ForEx Rates dataset (2000-2023)
- **Date Range**: January 3, 2000 to December 29, 2023
- **Total Records**: 6,357 data instances
- **Focus**: USD to INR exchange rate analysis
- **Data Processing**: Missing values handled through interpolation and resampling

## 🛠️ Technologies Used

- **Python 3.x**
- **Libraries**:
  - `pandas` - Data manipulation and analysis
  - `numpy` - Numerical computing
  - `matplotlib` & `seaborn` - Data visualization
  - `statsmodels` - Statistical modeling (ARIMA, SARIMA)
  - `pmdarima` - Automated ARIMA modeling
  - `scikit-learn` - Machine learning metrics and preprocessing
  - `tensorflow/keras` - Deep learning models (RNN, LSTM)
  - `prophet` - Facebook's time series forecasting tool

## 🔍 Models Implemented

### 1. Statistical Models
- **AutoRegressive (AR)** - Using selected lags [1, 2, 6, 7, 12]
- **ARIMA** - Traditional Box-Jenkins methodology
- **Auto ARIMA** - Automated model selection (Best: ARIMA(0,1,2))
- **SARIMA** - Seasonal ARIMA with seasonal decomposition

### 2. Machine Learning Models
- **Facebook Prophet** - With optimized hyperparameters
- **Simple RNN** - Recurrent Neural Network with 50 units
- **LSTM** - Long Short-Term Memory with 2-layer architecture

### 3. Deep Learning Architecture
- **RNN Model**: 50 neurons, ReLU activation, 180-day sequence length
- **LSTM Model**: 2-layer LSTM (50 units each) with early stopping and model checkpointing

## 📈 Key Features

- **Data Preprocessing**: 
  - Date formatting and indexing
  - Missing value imputation using linear interpolation
  - Data resampling for consistent time series
  - Stationarity testing using Augmented Dickey-Fuller test

- **Feature Engineering**:
  - Differencing for stationarity
  - Seasonal decomposition analysis
  - ACF/PACF analysis for model parameter selection

- **Model Evaluation**:
  - Multiple performance metrics (RMSE, MAE, MAPE, MASE)
  - Train-test split (90%-10%)
  - Confidence intervals for predictions


## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn
pip install statsmodels pmdarima scikit-learn
pip install tensorflow prophet
```

### Running the Analysis
1. Clone this repository
2. Ensure the dataset 'ForEx Rates 2000.csv' is in the project directory
3. Open the Jupyter notebook: `Exchange_rate_USD_INR_analysis.ipynb`
4. Run all cells to reproduce the analysis

### File Structure
```
USD INR PROJECT/
├── Exchange_rate_USD_INR_analysis.ipynb  # Main analysis notebook
├── ForEx Rates 2000.csv                  # Dataset (not included)
├── README.md                             # Project documentation
└── best_lstm_model.keras                 # Saved LSTM model
```

## 📝 Key Insights

1. **Stationarity**: Original USD-INR series is non-stationary (p-value: 0.981868)
2. **Differencing**: First difference makes the series stationary
3. **Seasonality**: Evidence of seasonal patterns in exchange rate movements
4. **Model Performance**: LSTM models showed superior performance for long-term forecasting
5. **Optimal Parameters**: Auto ARIMA identified (0,1,2) as the best statistical model

## 🔮 Future Enhancements

- [ ] Integration of external economic indicators
- [ ] Real-time data feed implementation
- [ ] Web dashboard for interactive forecasting
- [ ] Ensemble methods combining multiple models
- [ ] Cryptocurrency exchange rate analysis
- [ ] News sentiment analysis integration

## 📧 Contact

**Priyansh Dixit**
- Email: [priyanshdixit27@gmail.com](mailto:priyanshdixit27@gmail.com)


## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Data source: ForEx historical data
- Statistical methods: Box-Jenkins methodology
- Deep learning frameworks: TensorFlow/Keras
- Time series libraries: statsmodels, pmdarima, prophet

---

*This project demonstrates the application of various time series forecasting techniques for financial data analysis and provides insights into USD-INR exchange rate patterns and predictions.*
