# Pharmaceutical Sales Forecasting in Sri Lanka

How do pharmaceutical sales vary across products, weekdays, and promotions, and how accurately can a supplier forecast sales value or units sold? These 22 Python notebooks accompany my MBA in Information Technology (Business Analytics) at the University of Moratuwa. My thesis was *Descriptive and Predictive Analytics of Pharmaceutical Sales – A Study on a Sri Lankan Pharmaceutical Supplier*.

## Forecasting for inventory planning

A supplier planning stock needs a forecast in units. Sales revenue alone can be misleading because a price change can move revenue even when customers buy the same quantity. This motivates the progression from invoice-value regression to forecasting weekly units sold.

The rolling ARIMA experiment updates the forecast as new sales observations arrive. The CNN experiment uses a sequence of recent weekly sales to predict the next week. Read the two weekly quantity notebooks together to see how a statistical model and a neural network approach the same planning question.

## Three notebooks to start with

1. [Promotions and weekly sales](./09.Time_Series-Pro1-Aluminum%20Hydroxide-%20Promotion%20-%20Weekly%20Sales.ipynb) explores how weekly sales for aluminum hydroxide vary with promotions.
2. [Rolling forecasts of weekly units](./19.%20Time_Series-Pro1-Aluminum%20Hydroxide-Weekly-QTY-%20Rolling%20Forecast.ipynb) studies demand for the same product using ARIMA-family time-series models.
3. [A convolutional neural network for weekly units](./22.%20CNN-Pro1-Aluminum%20Hydroxide-Weekly-QTY-Forecast.ipynb) explores the same forecasting question with a one-dimensional CNN.

## Guide to the analysis

| Notebooks | Research focus |
|---|---|
| 01–02 | Inspect invoice data and select the period for analysis. |
| 03–09 | Explore weekday sales patterns, population and income, products purchased together, and promotions. |
| 10–12 | Investigate product sales with XGBoost, random forest, and linear regression. |
| 13–16 | Forecast daily gross sales value across products and for Losatrust 50 mg, including a rolling forecast. |
| 17–21 | Examine aluminum hydroxide at daily, weekly, and monthly frequencies. Notebook 21 explores converting a sales-value forecast into a quantity forecast. |
| 22 | Model weekly aluminum hydroxide sales quantities with a CNN. |

## Reading and reproducing the notebooks

The notebooks contain the original SQL queries, Python analysis, and saved outputs. Running them end to end requires access to the source SQL Server database. Notebook 06 also reads external CSV data.

Forecast errors have different units across the experiments: a daily error in gross sales value and a weekly error in units sold answer different questions. Compare models on the same product, target, forecast horizon, and test dates.
