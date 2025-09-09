# Time Series Forecasting of Household Energy Use

This project applies advanced **time series forecasting techniques** to predict household energy consumption based on weather-related variables. It is part of a course assignment for *Mining Big Data*, focused on practical implementation of forecasting models, data pre-processing, and model performance evaluation.

## 📌 Objective

To explore, construct, and evaluate predictive models that estimate future energy usage using weather condition features, with a focus on reproducible, scalable and interpretable forecasting workflows.

---

## 📂 Project Structure

- `energy_forecast_assignment2.ipynb`: Core Jupyter Notebook with complete analysis, modeling and discussion.
- `energydata_complete.csv`: Dataset containing historical appliance energy use and environmental data.

---

## 🔍 Methodology Overview

This notebook demonstrates a structured approach to time series forecasting:

### 1. **Data Exploration & Visualization**
- Initial inspection of variables, timestamps, and trends
- Time series decomposition and seasonal pattern detection
- Correlation analysis between weather features and energy consumption

### 2. **Data Preprocessing**
- **Resampling** to uniform time intervals
- **Imputation** of missing values (where appropriate)
- **Scaling** of variables using Min-Max and Standard Scaler
- **Feature selection** based on correlation and domain relevance

> Any preprocessing technique not applied is explicitly justified with reasoning.

### 3. **Model Construction**
At least **two forecasting models** were built and evaluated:
- `ARIMA` (AutoRegressive Integrated Moving Average)
- `LSTM` (Long Short-Term Memory Neural Network)

These models were selected based on:
- The presence of seasonality and trend in the data
- The need for interpretability vs performance trade-offs
- Suitability to handle univariate vs multivariate time series

### 4. **Model Evaluation & Comparison**
- Models trained on chronological split (no leakage)
- Evaluation metrics:
  - Mean Absolute Error (MAE)
  - Root Mean Squared Error (RMSE)
- Visual comparison of prediction vs actual across time
- Selection of the best-performing model with justification

---

## 📈 Key Findings

- Weather factors like temperature and humidity significantly impact energy use.
- While `ARIMA` captures trend-based dynamics well, `LSTM` outperforms in modeling nonlinear and seasonal dependencies.
- Final selection: **[LSTM]**, based on its consistent lower prediction error and robustness to input variation.

---

## 📚 References

This implementation partially adapts and extends the modeling approach from:

> Candanedo, LM, Feldheim, V & Deramaix, D (2017). *Data driven prediction models of energy use of appliances in a low-energy house*. *Energy and Buildings*, 140, 81–97.

All external code used from the above paper or public repositories is explicitly cited and commented in the notebook.

---

## 💬 Reflection

Completing this project deepened my practical understanding of:
- Time series data handling and integrity
- Model selection trade-offs (statistical vs deep learning)
- The importance of preprocessing and evaluation design in time-sensitive data
- Communicating technical insights clearly using visual and statistical outputs

---

## 👤 Author

**Ziqi Song**  
Master of Computing and Innovation  
University of Adelaide  
GitHub: [FayeSong-0223](https://github.com/FayeSong-0223)

---

