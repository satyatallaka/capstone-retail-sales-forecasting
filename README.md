# Retail sales forecasting

## Problem

Can past daily sales predict the next 30 days of demand for a small group of
products at one store well enough to guide restocking? The project focuses on
Store 1 and five high-selling items. Sales are used as a proxy for demand because
the dataset does not include inventory or stockout records.

## Data

The analysis uses the Kaggle
[Store Item Demand Forecasting Challenge](https://www.kaggle.com/competitions/demand-forecasting-kernels-only/data)
training data. The file contains daily sales for 10 stores and 50 items from
2013-01-01 through 2017-12-31. The raw CSV is not included in this project.

For the local run, `data/train.csv` was obtained from a public mirror of the
competition data. For a reproducible copy, download the official `train.csv`
from Kaggle after accepting its data terms and place it in `data/`.

## Analysis

The Jupyter notebook covers data checks, exploratory analysis, a seasonal-naive
baseline, time-aware cross-validation, tuned regression models, a 30-day
holdout evaluation, and a forecast for the following 30 days.

**[Open the executed notebook](notebooks/retail_sales_forecasting.ipynb).**

## Findings

The analysis uses **Store 1** and the five items with the most sales before the
holdout: items 15, 28, 18, 13, and 38. The final 30 days of the dataset,
December 2-31, 2017, were held out. The model was not allowed to use actual
sales from those 30 days when making its recursive forecast.

The 913,000 rows cover a complete daily grid for 10 stores and 50 items, with no
missing values, duplicate store-item-date keys, or negative sales. The
1.5-IQR rule flagged 11,967 high-sales rows. I retained them because the data
does not show that they are errors, and removing genuine peaks could distort a
forecast.

The Random Forest was selected using expanding-window cross-validation before
the holdout was evaluated. Its tuned settings were 100 trees, no maximum depth,
and a minimum of two records per leaf. Ridge regression used alpha 100.

| Model | Holdout MAE (units/day) | Holdout RMSE (units/day) |
| --- | ---: | ---: |
| Seasonal-naive baseline | 23.687 | 28.440 |
| Ridge regression | 16.528 | 18.874 |
| Random Forest | 10.697 | 13.520 |

The Random Forest reduced the average absolute error by about **54.8%** versus
the seasonal-naive baseline on this holdout. Its cross-validation MAE was 8.656
units/day, compared with 9.018 for Ridge. A date-resampling interval for the
Random Forest's paired daily MAE difference versus the baseline was
approximately -15.95 to -10.14 units/day. This is a descriptive check on only
30 dates, not a formal significance claim; serial dependence may make the
interval too narrow.

For January 1-30, 2018, the model forecasts about 9,762 units across the five
selected items, or about 325 units per day in total. Individual item totals
range from about 1,893 to 2,008 units. The EDA also shows higher average sales
on the weekend in this store and item subset, from 61.27 units per item on
Monday to 91.97 on Sunday.

![Daily sales trend across all stores](reports/figures/total_sales_trend.png)

![Weekday and selected-item patterns](reports/figures/weekday_and_item_patterns.png)

![Actual sales and 30-day holdout forecasts](reports/figures/holdout_forecasts.png)

![Forecast for the 30 days after the data ends](reports/figures/future_30_day_forecast.png)

## Recommendation and limitations

The Random Forest is a useful candidate for a small forecasting pilot because
it beat the simple weekly baseline on this holdout. I would refresh the forecast
as sales arrive and compare it with actual inventory before changing order
quantities.

This dataset has no inventory, stockout, price, promotion, or holiday data.
Recorded sales therefore may understate demand when an item was unavailable.
The result covers one store, five selected items, and one 30-day holdout period;
it does not establish that the model will improve profit or prevent future
stockouts. A pilot should track forecast errors alongside inventory and
supplier lead times.

## Run locally

Create an isolated Python environment outside the project folder, install the
requirements, and execute the notebook from this directory:

```bash
python3.12 -m venv "$HOME/.venvs/retail-sales-capstone"
source "$HOME/.venvs/retail-sales-capstone/bin/activate"
python -m pip install -r requirements.txt
```

Download the official `train.csv` from the Kaggle competition data page after
accepting its terms, then save it as `data/train.csv`. The raw data is excluded
from Git. For this local run, the same competition data was read from a public
mirror because Kaggle API credentials were not configured. The mirror was used
only as an input and is not redistributed.

Execute the notebook:

```bash
jupyter execute notebooks/retail_sales_forecasting.ipynb --inplace --timeout=900
```

The notebook refreshes the results and figures. It writes the future forecast
table to the ignored `reports/future_30_day_forecast.csv` file.

## Sources

- [Kaggle Store Item Demand Forecasting Challenge](https://www.kaggle.com/competitions/demand-forecasting-kernels-only/data)
- Local-only public data mirror: [erkansirin78/datasets](https://github.com/erkansirin78/datasets/tree/master/Store_Item_Demand_Forecasting)
- The project analyzes five products from one store and does not redistribute the source dataset.
