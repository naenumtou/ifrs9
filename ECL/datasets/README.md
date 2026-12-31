# 📊 The dataset used for ECL Calculation

![csv](https://img.shields.io/badge/Tools-csv-brightgreen)
![SQL](https://img.shields.io/badge/Tools-SQL-brightgreen)
![Parquet](https://img.shields.io/badge/Tools-parquet-brightgreen)

<p align="center">
  <img src="https://github.com/naenumtou/ifrs9/assets/66057952/13162b0c-d253-4fe4-8d44-f275a0733334" alt="ifrs9 data for ECL Calculation" width = "800"/>
</p>

Dataset used for developing ECL Calculation is month-end transaction data as particulart date (As of date). It contained loan proflie of customers. In this repository is not contained all transaction file due to limitation on space. The files are only the sample of observation.

## Datasets
| File name | Description |
| --- | --- |
| ECLLimitData.csv | The sample of transaction data for ECL Calculation with limit management |
| ECLData.csv | The sample of transaction data for ECL Calculation |
| HistoricalMEV.csv | The historical data for ECL Wieghted scenarios calculation |
| ForecastedMEV.csv | The forecasted data for ECL Wieghted scenarios calculation |
| macroData.csv | The raw macroeconomics data for best and worst scenarios (Copy from PD datasets) |
| macroSign.csv | The raw macroeconomics type and intuitive sign (Copy from PD datasets) |
