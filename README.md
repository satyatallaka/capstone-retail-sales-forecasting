# Retail sales forecasting - Final report

**Author:** [satyatallaka](https://github.com/satyatallaka)

## Executive summary

I compared three ways to forecast daily sales for five products at one store.
The Random Forest had the lowest average error on the final 30-day test:
**10.7 units per product-day**, compared with **23.7** for a simple weekly
baseline. That is about a **54.8% reduction in average absolute error** on this
test period, not a prediction-accuracy percentage.

The result makes the model worth testing in a small restocking pilot. It does
not yet show that the store would save money or avoid stockouts. Inventory and
supplier information would be needed before turning a sales forecast into an
order quantity.

**[Read the executed notebook](notebooks/retail_sales_forecasting.ipynb).**

## Rationale

Ordering too much can leave a store with excess stock, while ordering too little
can mean missed sales. A daily forecast could help a planner see when demand is
likely to rise or fall instead of assuming every day looks the same. I kept the
scope to one store and five products so the forecasts and errors could be
examined individually.

## Research Question

Can past daily sales predict the next 30 days of demand for a small group of
products at one store well enough to guide restocking?

The measured outcome is **units sold per product per day**. Sales are only a
proxy for demand: the file cannot show what customers would have bought when
an item was out of stock.

## Data Sources

I used the training data from the Kaggle
[Store Item Demand Forecasting Challenge](https://www.kaggle.com/competitions/demand-forecasting-kernels-only/data).
It has 913,000 rows covering 10 stores and 50 items from January 1, 2013 through
December 31, 2017. Its four fields are date, store, item, and units sold.

This source provides consistent daily histories for the question. It does not
include inventory, stockouts, prices, promotions, or holiday indicators. I did
not invent those inputs or join unrelated data to fill the gaps.

The local input came from a
[public mirror of the competition data](https://github.com/erkansirin78/datasets/tree/master/Store_Item_Demand_Forecasting).
The raw file is not redistributed. The official Kaggle download and local
setup are described below.

![Daily sales trend across all stores](reports/figures/total_sales_trend.png)

The repeated yearly pattern and the weekday differences below give the sales
history useful structure for forecasting. They do not identify what caused
those patterns.

## Methodology

### Data preparation

I checked missing values, negative sales, duplicate store-item-date keys, and
the daily grid. The supplied file had no missing cells, duplicate keys, negative
values, or missing combinations, so no imputation was needed. The 1.5-IQR rule
flagged 11,967 high-sales rows. I retained them because there was no evidence
they were errors; deleting real peaks could distort a forecast.

I selected **Store 1** and its five highest-selling products using only data
before the final test period: items **15, 28, 18, 13, and 38**. The final
30 dates, **December 2-31, 2017**, were kept separate for testing.

Inputs include sales from 1, 7, 14, and 28 days earlier, previous 7- and 28-day
averages, weekday and yearly-cycle features, a time index, and product identity.
The first 28 dates cannot supply all the history features and were dropped
from model fitting. Product identity was one-hot encoded rather than treated
as a quantity. Scaling and encoding were fitted inside each training fold.

### Models and evaluation

This is **supervised regression**, since the models learn from observed sales
to predict a number of units. I used:

- **Seasonal-naive baseline:** repeat the last observed seven-day sales pattern.
- **Ridge regression:** a regularized linear model for an interpretable comparison.
- **Random Forest:** a model that can capture nonlinear sales and calendar patterns.

I used lag-based regression rather than the ARIMA/SARIMA methods considered
early in the project so the same product and calendar inputs could be compared
across linear and nonlinear models.

Grid search compared Ridge penalties of 0.1, 1, 10, and 100. The forest grid used
100 trees, depths of 8 or unrestricted, and minimum leaf sizes of 2 or 5.
Three expanding-window validation folds each covered 30 dates. Entire dates
were kept together so products from one date could not cross fold boundaries.
The model was selected by its average validation error before viewing the test.

**Mean absolute error (MAE) is the main metric.** It measures the average size of
a daily miss for one product, in units, which is easy to relate to stock planning.
Lower is better. RMSE is also reported because it gives more weight to large
misses. Neither metric measures profit or the different costs of overstocking
and understocking.

The validation folds allow actual sales from earlier validation days as inputs
to later days. The final test is stricter: each model forecasts all 30 days
recursively, feeding its own predictions into later days rather than using
actual test sales. These are different forecast settings, so their error
numbers are not directly interchangeable.

## Results

The Random Forest was selected by validation MAE: **8.656**, compared with
**9.018** for Ridge. Its chosen settings were 100 trees, unrestricted depth,
and at least two records per leaf. Ridge selected a penalty of 100.

On the 150 held-out product-days, the results were:

| Model | MAE (units per product-day) | RMSE (units per product-day) |
| --- | ---: | ---: |
| Seasonal-naive baseline | 23.687 | 28.440 |
| Ridge regression | 16.528 | 18.874 |
| Random Forest | 10.697 | 13.520 |

**The forest reduced average absolute error by about 54.8% versus the weekly
baseline.** Its 10.7-unit MAE is an average, not a maximum error or a forecast
interval. Item 28 had the largest forest error, about 15.1 units per day, so
I would pay particular attention to that product in a pilot.

The forest gave its highest training-based importance to sales seven days
earlier, followed by sales fourteen days earlier. That is consistent with the
weekly pattern in the charts. These importance scores are not causal effects;
correlated history features can share importance.

**Weekends were busier in the selected development data.** Average Sunday sales
were 91.97 units per product, compared with 61.27 on Monday. That is a reason
to avoid a flat daily planning assumption, not evidence that the weekday itself
causes the difference.

![Weekday and selected-item patterns](reports/figures/weekday_and_item_patterns.png)

![Actual sales and 30-day holdout forecasts](reports/figures/holdout_forecasts.png)

A paired resampling check compared each day's average forest error with the
baseline's. The mean difference was about **-12.99 units per product-day**,
with an approximate date-resampling range of **-15.95 to -10.14**. That supports
the direction of the observed improvement in this month. It is not a formal
significance claim: only 30 dates were available, and serial dependence can
make the range too narrow. It is not a prediction interval for future sales.

After evaluation, I refitted the selected model on all observed dates. Its
forecast for **January 1-30, 2018** totals about **9,762 units** across the five
products, or about 325 units per day in total. Individual product totals range
from about 1,893 to 2,008 units. These are historical point forecasts after the
dataset ends, not current forecasts for a live store or recommended order amounts.

![Forecast for the 30 days after the data ends](reports/figures/future_30_day_forecast.png)

## Next steps

1. **Test more periods before deployment.** Compare full 30-day forecasts across
   different seasons and tune on that same recursive horizon.
2. **Add the information needed for ordering.** Bring in stock on hand, stockout
   history, supplier lead times, promotions, and the costs of excess or missed stock.
3. **Run a small monitored pilot.** Refresh forecasts as sales arrive and track
   errors by product, including repeated over- or underprediction.

The current result covers one store, five selected products, and one 30-day test.
It does not establish performance for other stores or seasons. Without inventory
and stockout records, recorded sales can understate actual demand.

## Outline of project

- [Executed analysis notebook](notebooks/retail_sales_forecasting.ipynb): data checks,
  EDA, baseline, model tuning, interpretation, evaluation, and the final forecast.
- [Figures](reports/figures/): the four charts used in this report.
- [Requirements](requirements.txt): analysis and notebook-execution dependencies.

### Run locally

The final notebook was executed with Python 3.14.7, NumPy 2.5.5, pandas 3.1.2,
and scikit-learn 1.7.2. Create an isolated environment outside the repository:

```bash
python3.14 -m venv "$HOME/.venvs/retail-sales-capstone"
source "$HOME/.venvs/retail-sales-capstone/bin/activate"
python -m pip install -r requirements.txt
```

Download the official `train.csv` from the Kaggle data page after accepting its
terms. Create a `data` directory in the repository and save it as `data/train.csv`.
The raw data stays excluded from Git.

Run all cells in a notebook editor using this environment, or run the following
from the repository root on macOS/Linux. The private, absolute IPC path lets the
execution client and notebook kernel use different working directories.

```bash
OMP_NUM_THREADS=2 OPENBLAS_NUM_THREADS=2 MKL_NUM_THREADS=2 python - <<'PY'
import tempfile
from pathlib import Path
import nbformat
from nbclient import NotebookClient
from traitlets.config import Config

path = Path("notebooks/retail_sales_forecasting.ipynb")
notebook = nbformat.read(path, as_version=4)
with tempfile.TemporaryDirectory(prefix="retail-kernel-", dir="/tmp") as runtime:
    config = Config()
    config.KernelManager.transport = "ipc"
    config.KernelManager.ip = str(Path(runtime) / "kernel")
    client = NotebookClient(
        notebook, kernel_name="python3", timeout=900, config=config,
        resources={"metadata": {"path": str(path.parent.resolve())}},
    )
    try:
        client.execute()
    finally:
        nbformat.write(notebook, path)
PY
```

This refreshes the notebook and figures and writes the generated forecast table
to the ignored `reports/future_30_day_forecast.csv`. The random seed is 42.

## Contact and Further Information

Project questions can be raised in the
[GitHub repository](https://github.com/satyatallaka/capstone-retail-sales-forecasting).
The notebook contains the technical details behind this report.
