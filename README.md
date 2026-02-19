# Walmart Sales Forecasting using ARIMA

## Objective
The objective of this project is to forecast weekly retail sales using historical sales data. Accurate forecasting helps businesses optimize inventory, staffing, and operational planning.

## Dataset
Walmart Weekly Sales Dataset  
- 421,570 records  
- Aggregated to 143 weekly observations  

## Steps Performed
- Data Aggregation (Total weekly sales)
- Time Series Visualization
- Seasonal Decomposition
- Stationarity Testing (ADF Test)
- ARIMA(1,0,1) Model Implementation
- Forecast Evaluation (MAE & RMSE)

## Model Performance

- MAE: ~1.49 million
- RMSE: ~1.94 million
- Approximate forecast error: 3–4%

## Key Insights
- Strong yearly seasonal spikes observed (holiday periods).
- Time series is stationary (no differencing required).
- ARIMA model captures baseline trend but not strong seasonal spikes.

## Limitations
- Model does not explicitly capture yearly seasonality.
- SARIMA could improve seasonal forecasting.

## Business Impact
The model provides baseline sales forecasts that can assist in inventory and operational planning decisions.
