# Data

## Raw data
`raw/wfp_food_prices_nga.csv`: WFP Food Prices for Nigeria (World Food Programme price database).

- Source: The food-price data were obtained from the World Food Programme (WFP) Nigeria - Food Prices dataset, published through the Humanitarian Data Exchange (HDX). The dataset contains retail food-price observations across Nigerian markets and is updated on a largely monthly basis.
- Downloaded: 23 November 2026. The file contains records from January 2002 to November 2026; the notebooks use data up to October 2026 (November 2026 is only partly reported).
- Contributor: WFP - World Food Programme. Upstream sources listed on the HDX page: FEWSNET via FAO: GIEWS, FPMA, Nigeria, SIMA - Niger, WFP.
- File: the HDX resource "Nigeria - Food Prices" (CSV, about 10.6 MB), `wfp_food_prices_nga.csv`. The HDX page shows the time period as 15 January 2002 to 15 November 2026 and an expected update frequency of every month.
- Checksum (SHA-256) of the file used: `63895c66a8362e138705df2fce98534d9ec63dcb8e23603a29180b3e3496c3af` . Anyone can compare it with their own copy to confirm they have the same version.
- Version note: the HDX page shows the dataset as modified on 29 November 2026, after this file was downloaded on 23 November 2026. The results in this repository use the 23 November download.
- Licence: Creative Commons Attribution for Intergovernmental Organisations (CC BY-IGO), https://docs.humdata.org/about/data-licenses . It allows sharing and adapting the data with credit to the source and a statement of any changes. The raw file is included here under those terms.
- Citation: World Food Programme. Nigeria - Food Prices. Humanitarian Data Exchange. https://data.humdata.org/dataset/wfp-food-prices-for-nigeria (accessed 23 November 2026).
- Note: an earlier, incomplete copy of this data (a Hugging Face mirror, 54,883 records to November 2025) was used during exploration. All results in this repository use the file above.

## Processed data (created by the notebooks)
| File | Created by | Used by |
|---|---|---|
| `processed/clean_monthly_prices.csv` | Notebook 2 | Notebooks 3, 4, 5 |
| `processed/seasonal_pct.csv` | Notebook 3 | Notebook 5 |
| `processed/forecasts_all_models.csv` | Notebook 4 | Notebook 5 |
| `processed/model_accuracy_results.csv` | Notebook 4 | Notebook 5 |
| `processed/significance_tests.csv` | Notebook 4 | report |
| `processed/outlook_forecasts.csv` | Notebook 4 | Notebook 5 |

## Attribution and changes
Raw data: World Food Programme, via the Humanitarian Data Exchange (CC BY-IGO). The files in `processed/` are derived from it: prices are filtered to retail records for Borno and Yobe, converted to NGN per kg, aggregated to monthly medians, and gaps of 1 to 2 months are interpolated. The analysis and any errors are the author's own; WFP and HDX do not endorse this project.
