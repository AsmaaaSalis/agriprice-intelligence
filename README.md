# AgriPrice Intelligence

Can public price data help farmers in north-eastern Nigeria decide when to sell?

This project uses WFP retail price data for millet, rice (local) and groundnuts in Borno and Yobe states (January 2016 to October 2026) to answer two questions: do prices follow a reliable seasonal pattern, and can they be forecast 1 to 3 months ahead better than simply repeating the latest price?

## Main findings
- **Seasonality:** prices are usually highest in August (median +10% above trend for groundnuts, +7% millet, +5% rice) and lowest from October to December. The low held in every year for groundnuts and millet; the August peak held in 6 or 7 of 9 years. The pattern is consistent with FEWS NET's seasonal calendar for northern Nigeria (lean season July to September, main harvest October to December) (FEWS NET Nigeria Food Security Outlook, February 2026: https://fews.net/west-africa/nigeria/food-security-outlook/february-2026; seasonal calendar for a typical year: June 2024 outlook, https://fews.net/west-africa/nigeria/food-security-outlook/june-2024).
- **Forecasting:** naive (the latest price) was the most accurate model overall (average error 6.9%, 11.5%, 15.1% at 1, 2, 3 months). Since mid-2023 a seasonally adjusted naive forecast was best at 2 and 3 months (MASE 0.88 and 0.89), but no model was significantly better than naive (Diebold-Mariano p between 0.085 and 0.93). SARIMA was significantly worse at 1 month.
- **Scope:** Borno and Yobe hold 84% of WFP's retail records and, with Adamawa, are the only states reporting since mid-2023, so the project covers the north-east, not Nigeria.
- **Uncertainty:** forecast ranges are the 10th to 90th percentile of past errors. On 2025 data the real price landed inside such ranges 66% to 73% of the time (target 80%), so they are a rough guide.

## Data source
The food-price data were obtained from the World Food Programme (WFP) Nigeria - Food Prices dataset, published through the Humanitarian Data Exchange (HDX). The dataset contains retail food-price observations across Nigerian markets and is updated on a largely monthly basis.

Data source: World Food Programme. Nigeria - Food Prices. Humanitarian Data Exchange. https://data.humdata.org/dataset/wfp-food-prices-for-nigeria

Licence: Creative Commons Attribution for Intergovernmental Organisations (CC BY-IGO). Downloaded 23 November 2026. The processed data in this repository is derived from the WFP data (filtered, converted to NGN per kg, aggregated to monthly medians); WFP and HDX do not endorse this project. See `data/README.md`.

## Repository structure
```
notebooks/   five notebooks, run in order
data/raw/    WFP source file (see data/README.md for source and version)
data/processed/   files created by the notebooks
requirements.txt
```

## How to run
Run in Google Colab (or Jupyter with the packages in `requirements.txt`). Upload the inputs listed for each notebook to the session's working folder.

| # | Notebook | Input | Output | Time |
|---|---|---|---|---|
| 1 | `01_data_audit` | `wfp_food_prices_nga.csv` | scope decision | 1 min |
| 2 | `02_data_preparation` | `wfp_food_prices_nga.csv` | `clean_monthly_prices.csv` | 1 min |
| 3 | `03_exploratory_analysis` | `clean_monthly_prices.csv` | `seasonal_pct.csv` | 1 min |
| 4 | `04_forecasting` | `clean_monthly_prices.csv` | forecasts, accuracy, tests, outlook | about 10 min (SARIMA) |
| 5 | `05_market_intelligence` | outputs of 3 and 4 | charts and tables | 1 min |

Random seeds are fixed for XGBoost (`random_state=0`); SARIMA results can differ in the last decimal between library versions.

## Method summary
Retail prices only; prices converted to NGN per kg; no records removed (none more than 3x from its state-crop-month median); monthly median across markets, at least 3 markets per month; gaps of 1 to 2 months interpolated and flagged, longer gaps left missing; interpolated months are never scored. Models are refit at every month using only past data (rolling origin, first origin January 2020) and scored with MAE, RMSE, MAPE, MASE and a Diebold-Mariano test.

## Roadmap
- **Deployable app (suggested by the mentor):** a simple web app (for example Streamlit, deployed on Streamlit Community Cloud or Hugging Face Spaces) that reads `data/processed/` and shows the seasonal price calendar, the Borno vs Yobe comparison, and the three-month outlook with its error ranges and a plain-language caution that forecasts are not guaranteed.
- **Data refresh:** rerun Notebooks 2 to 5 when HDX publishes a new version of the dataset (monthly), and record the new download date and checksum.
- **Better data and testing:** weekly and farm-gate prices, fuel and exchange-rate drivers, and testing with farmers and traders.

## Limitations
About 700 monthly observations; the 2022 data hole (June 2022 to January 2023) falls just before the 2023 price shock; SARIMA settings and XGBoost were not tuned; coverage is limited to two states and three crops; retail market prices are not farm-gate prices.
