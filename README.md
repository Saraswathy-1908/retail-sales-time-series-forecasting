\# Retail Sales Forecasting Using Time Series Analysis in R



\## Project Overview



This project demonstrates an end-to-end time series forecasting workflow using R. Historical furniture retail sales transactions are transformed into monthly sales totals and analysed using statistical forecasting techniques. A seasonal ARIMA model is developed to forecast the next 12 months of retail sales.



The project showcases practical R programming skills, including data preprocessing, exploratory data analysis, statistical testing, time series modelling, residual diagnostics, and interactive visualisation.



\---



\## Dataset



\*\*Source:\*\* Kaggle – Store Sales Forecasting Dataset



https://www.kaggle.com/datasets/tanayatipre/store-sales-forecasting-dataset



The dataset contains historical furniture retail sales transactions from January 2014 to December 2017. Individual transactions are aggregated into monthly total sales before building the forecasting model.



\---



\## Project Objectives



\- Import and clean retail sales data

\- Perform exploratory data analysis (EDA)

\- Aggregate transaction-level sales into monthly totals

\- Build a monthly time series

\- Test for stationarity using the Augmented Dickey-Fuller (ADF) test

\- Analyse autocorrelation using ACF and PACF

\- Develop a Seasonal ARIMA forecasting model

\- Evaluate model performance using residual diagnostics

\- Forecast monthly sales for the next 12 months

\- Present results using interactive visualisations



\---



\## Technologies Used



\- R

\- R Markdown

\- readr

\- dplyr

\- lubridate

\- ggplot2

\- plotly

\- forecast

\- tseries



\---



\## Project Workflow



```

Import Dataset -> Data Cleaning -> Exploratory Data Analysis -> Monthly Sales Aggregation -> Time Series Creation -> Stationarity Testing -> ACF \& PACF Analysis -> Seasonal ARIMA Model -> Residual Diagnostics -> 12-Month Sales Forecast

```



\---



\## Key Features



Data preprocessing and cleaning



&#x20; Monthly sales aggregation



&#x20; Interactive sales visualisations using Plotly



&#x20; Stationarity testing



&#x20; Seasonal ARIMA modelling



&#x20; Residual diagnostics



&#x20; 12-month sales forecasting



&#x20; Prediction intervals (80% and 95%)



\---



\## Skills Demonstrated



\- Data Import

\- Data Cleaning

\- Data Wrangling

\- Date Manipulation

\- Exploratory Data Analysis

\- Interactive Data Visualisation

\- Time Series Analysis

\- Statistical Testing

\- Forecasting

\- Model Evaluation

\- R Programming



\---



\## Repository Structure



```

Retail-Sales-Forecasting-R/

│

├── data/

│    stores\_sales\_forecasting.csv

│

├── R/

│    retails-sales-forecasting.Rmd

│

├── report/

│    retails-sales-forecasting.html

│

├── README.md

│

├── LICENSE

│

└── .gitignore

```



\---



\## Results



The project successfully develops a Seasonal ARIMA model to forecast monthly furniture sales. Model diagnostics indicate that the selected model adequately captures the historical behaviour of the time series. Forecasts are produced for the next 12 months along with 80% and 95% prediction intervals to quantify forecast uncertainty.



\---



\## Future Improvements



\- Compare ARIMA with Prophet

\- Build an LSTM forecasting model

\- Deploy an interactive forecasting dashboard using Shiny

\- Evaluate additional forecasting accuracy metrics



\---



\## Author



\*\*Saraswathy B S\*\*



Master of Data Science



RMIT University



LinkedIn: \*https://www.linkedin.com/in/saraswathy-b-s/\*



GitHub: \*https://github.com/Saraswathy-1908/retail-sales-time-series-forecasting\*

