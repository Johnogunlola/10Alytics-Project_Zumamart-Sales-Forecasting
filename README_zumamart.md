# ZumaMart Supermarket Sales Forecasting

![Python](https://img.shields.io/badge/python-3.x-blue)
![Models](https://img.shields.io/badge/models-SARIMA%20%7C%20Holt--Winters%20%7C%20Seasonal--Na%C3%AFve%20%7C%20Na%C3%AFve-orange)
![Data](https://img.shields.io/badge/data-monthly%202013--2024-lightgrey)
![Status](https://img.shields.io/badge/status-project%20report-informational)
![License](https://img.shields.io/badge/license-MIT-green)

> Twelve years of monthly supermarket sales (2013–2024), analysed for growth, seasonality, promotions and the 2020 disruption, then forecast with SARIMA. The best model reached a test MAE of 14.16 on a 24-month holdout and produced a 12-month outlook for 2025 to guide stock, staffing and cash planning.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Data Sources](#data-sources)
- [Methodology](#methodology)
- [Evaluation Metrics](#evaluation-metrics)
- [Results](#results)
- [Key Insights](#key-insights)
- [Business Recommendations](#business-recommendations)
- [Conclusion](#conclusion)
- [Getting Started](#getting-started)
- [Repository Structure](#repository-structure)
- [Project Materials](#project-materials)
- [Team](#team)
- [License](#license)
- [Acknowledgements](#acknowledgements)

---

## Project Overview

**Background.** ZumaMart is an Abuja-based supermarket chain, founded in 2009, that grew from 8 stores in 2013 to 22 in the project brief. Planning still leans on prior-year figures and managers' judgement, which causes problems in three areas:

| Area | Problem |
|---|---|
| **Inventory** | Busy periods risk empty shelves, while slow periods tie up cash and spoil fresh goods |
| **Workforce and cash** | Staffing and supplier payments need to follow expected store traffic |
| **Expansion** | Longer-term demand evidence should inform when to open new stores |

**What this project does**

- Cleans and explores 144 months of sales and operating data.
- Answers six business questions on trend, seasonality, promotions, correlations, rainfall and the 2020 anomaly.
- Diagnoses the series with decomposition, an ADF stationarity test and ACF/PACF plots.
- Benchmarks four forecasting methods on a 24-month holdout and selects the best.
- Forecasts monthly sales for 2025 and turns the findings into operating recommendations.

**Who it is for.** ZumaMart management and planners (purchasing, HR, finance, marketing, expansion) and anyone learning time-series forecasting on a realistic retail dataset.

**Tech stack.** Python, pandas, NumPy, Matplotlib, seaborn, statsmodels, scikit-learn, Jupyter.

![Monthly sales 2013–2024](images/sales_trend.png)
*Monthly sales, 2013–2024: a rising baseline with recurring seasonal spikes.*

---

## Objectives

1. Understand the distribution of each variable and check for outliers.
2. Describe how sales changed over the years and which months sell the most.
3. Test whether months with a promotion campaign sell more than months without.
4. Identify which variables move with sales, and whether rainfall matters.
5. Find and describe the unusual movement in 2020.
6. Decompose the series into trend, seasonality and residual.
7. Compare at least four forecasting methods (Naïve, Seasonal-Naïve, Holt-Winters, SARIMA) and score them with MAE.
8. Retrain the best model on all data and forecast the next 12 months.
9. Translate the results into practical recommendations for management.

---

## Data Sources

| Item | Details |
|---|---|
| **File** | `ZumaMart_Monthly_Sales.csv` (supplied with the project brief) |
| **Granularity** | One row per month, dated the first of the month |
| **Period** | January 2013 – December 2024 (12 full years) |
| **Size** | 144 rows × 8 columns |
| **Duplicates** | None |

**Variables**

| Column | Type | Description | Summary |
|---|---|---|---|
| `Date` | datetime | Month of observation (imported as text, converted during cleaning) | 2013-01-01 to 2024-12-01 |
| `Total_Sales` | float | **Target:** monthly sales | Mean 293.85, range 136.07 – 597.27 |
| `Customer_Visits` | float | Store traffic | Mean 54.87, range 36.6 – 85.0 |
| `Avg_Basket_Value` | int | Average spend per basket | Mean 5,228, range 3,589 – 7,473 |
| `Marketing_Spend` | float | Marketing spend | Mean 10.38, range 4.89 – 20.16 (6 missing) |
| `Number_of_Stores` | int | Stores operating | 8 – 22, mean 15.05 |
| `Promo_Campaign` | Yes / No | Whether a campaign ran that month | Campaign months are the minority (roughly one in four) |
| `Rainfall_mm` | float | Monthly rainfall | Mean ≈ 107, right-skewed with many near-zero months (4 missing) |

> The units and currency scale of `Total_Sales` and the other value columns are not stated in the report, so figures are quoted in dataset units.

**Data quality and cleaning**

| Step | Action |
|---|---|
| Date handling | Converted `Date` to datetime for time-series indexing |
| Missing values | `Marketing_Spend` (6, 4.17%) and `Rainfall_mm` (4, 2.78%) filled with their column means. The target had no missing values |
| Validation | All 144 rows complete after imputation, with zero duplicates and no rows removed |
| Outliers | Reviewed visually with histograms and box plots. No formal outlier test was run, and no rows were dropped |

---

## Methodology

### 1. Exploratory data analysis

- Histograms and box plots for every variable.
- Sales over time, and average sales by calendar month.
- Promo vs. no-promo comparison (mean sales and box plot).
- Pearson correlation heatmap (with `Promo_Campaign` encoded as 1 / 0).
- A focused look at the 2020 monthly series.

### 2. Time-series diagnostics

| Diagnostic | Setting / outcome |
|---|---|
| **Additive decomposition** | `seasonal_decompose(..., model="additive", period=12)` into trend, seasonal and residual |
| **ADF test** | Statistic 1.0027, p = 0.9943, so the series is **not stationary** |
| **Differencing** | First difference taken before ACF / PACF |
| **ACF / PACF** (24 lags) | Strong spikes at lags 12 and 24, which supports annual seasonal terms |

### 3. Train / test split

A time-ordered split is used, with no shuffling.

| Partition | Period | Months |
|---|---|---|
| Train | 2013 – 2022 | 120 |
| Test (holdout) | 2023 – 2024 | 24 |

### 4. Models

| Model | Specification |
|---|---|
| **Naïve** | Repeat the last observed training value |
| **Seasonal-Naïve** | Repeat the last training year (same month last year) |
| **Holt-Winters** | Exponential smoothing with additive trend and additive seasonality, period 12 |
| **SARIMA** | (1,1,1) × (1,1,1) with seasonal period 12, fitted with `statsmodels` `SARIMAX` |

All models forecast `Total_Sales` alone.

### 5. Final model

The best model on the holdout (SARIMA) is refitted on **all 144 months** and used to forecast January – December 2025.

---

## Evaluation Metrics

Models are scored with **Mean Absolute Error (MAE)** on the 24-month holdout. Lower is better, and the result is in the same units as sales:

$$
\text{MAE} = \frac{1}{n}\sum_{t=1}^{n}\left|y_t - \hat{y}_t\right|, \qquad n = 24
$$

The two naïve methods act as baselines: a model has to beat them to justify its complexity.

---

## Results

### Model comparison (24-month holdout, 2023–2024)

| Rank | Model | MAE |
|---|---|---|
| 1 | **SARIMA (1,1,1)(1,1,1)₁₂** | **14.157** |
| 2 | Holt-Winters (additive) | 15.530 |
| 3 | Seasonal-Naïve | 44.870 |
| 4 | Naïve | 88.971 |

**SARIMA's error is lower than** Holt-Winters by 8.8%, Seasonal-Naïve by 68.4% and Naïve by 84.1%.

### 2025 sales forecast (SARIMA refit on 2013–2024)

| Month | Forecast | Month | Forecast |
|---|---|---|---|
| Jan 2025 | 396.90 | Jul 2025 | 448.02 |
| Feb 2025 | 415.21 | Aug 2025 | 446.64 |
| Mar 2025 | 437.81 | Sep 2025 | 492.47 |
| Apr 2025 | 516.01 | Oct 2025 | 464.22 |
| May 2025 | 442.81 | Nov 2025 | 500.41 |
| Jun 2025 | 441.46 | **Dec 2025** | **628.76** |

The forecast keeps the seasonal shape. **December is the peak** (628.8), followed by April (516.0), November (500.4) and September (492.5). January is the lowest month (396.9).

> **These are model forecasts, not actual 2025 sales.** They are point forecasts made from data ending December 2024, with no prediction intervals. Compare them with real 2025 actuals before relying on them.

![2025 forecast](images/forecast_2025.png)

---

## Key Insights

1. **Sales grew strongly as the chain expanded.** The baseline rose steadily from 136.07 in January 2013 to a high of 597.27, alongside growth from 8 to 22 stores and rising customer activity.
2. **December is the strongest month.** It has the highest average sales and the largest seasonal swing, consistent with festive shopping.
3. **Other recurring peaks.** April (Easter period) and September (back-to-school) stand out in the average monthly profile, and November is also elevated. Easter moves each year, so plan from the actual calendar.
4. **Promotion months sold more.** Average sales were 343.0 in campaign months against 276.2 without, about **24.2% higher**. This is an unadjusted association: campaigns overlap with peak seasons and with the overall growth trend, so it is not a measured campaign effect.
5. **Sales move with activity, not weather.**

   | Variable | Pearson r with `Total_Sales` |
   |---|---|
   | Avg. basket value | +0.95 |
   | Customer visits | +0.94 |
   | Number of stores | +0.91 |
   | Marketing spend | +0.80 |
   | Promo flag | +0.31 |
   | Rainfall | **−0.07** |

   Rainfall has a negligible relationship with monthly sales. The strongly correlated variables all rise together over time, so their individual contributions cannot be separated from this table alone.
6. **2020 shows a dip, not a collapse.** Sales fell to a trough in May 2020 (about 260) and then recovered through the year to a December high. The pattern is consistent with COVID-19 restrictions and supply disruption, but the analysis does not isolate their effect.
7. **The series is non-stationary with stable annual seasonality.** Decomposition shows a rising trend, a repeating 12-month seasonal cycle and small residuals, with the 2020 movement visible in the residuals.
8. **Models that capture seasonality win.** The two seasonal-aware models (SARIMA, Holt-Winters) cut error by roughly two-thirds or more against the baselines, and SARIMA edges ahead of Holt-Winters.

![Average sales by month](images/monthly_pattern.png)
![Correlation heatmap](images/correlation_heatmap.png)
![Decomposition](images/decomposition.png)

---

## Business Recommendations

**1. Build stock before seasonal peaks.** Agree supplier lead times and stock allocations ahead of Easter (April), back-to-school (September) and Christmas (December). Stagger fresh-food orders to limit waste.

**2. Concentrate marketing around high-impact periods.** Time promotions around likely demand peaks, and measure incremental uplift rather than assuming it.

**3. Use the forecast for monthly operational planning.** Feed SARIMA forecasts into purchasing, staffing, supplier negotiations and cash-flow planning, and schedule extra staff ahead of forecast peaks.

**4. Run a monthly operating cycle.**

| Step | Action |
|---|---|
| **Refresh** | Add the latest actual sales |
| **Reforecast** | Update the next 12 months |
| **Plan** | Set stock and staffing levels |
| **Review** | Compare actuals with forecasts (MAE and signed error) |

**5. Review store-level demand before expansion.** Use longer-term demand evidence to time new store openings.

---

## Conclusion

**Summary.** ZumaMart's sales show strong growth, a stable annual cycle that peaks in December, and a visible disruption in 2020. A seasonal SARIMA model forecast the 2023–2024 holdout with an MAE of 14.16, clearly better than the naïve baselines and slightly better than Holt-Winters, and it gives a usable 12-month outlook for planning.

### Limitations

- **One holdout window.** Results come from a single 24-month test with MAE only. There is no rolling-origin validation and no prediction intervals, and the gap between SARIMA (14.16) and Holt-Winters (15.53) is small and untested for significance.
- **Diagnostics used the full series.** The ADF test, ACF / PACF and decomposition were run on all 144 months, including the test period. The SARIMA orders were set by hand rather than searched. Selection and diagnostics should be done on training data or with rolling validation.
- **Univariate model.** SARIMA uses sales history only. Promotions, store count, visits and rainfall were explored but not used as forecasting inputs.
- **Association, not causation.** Correlations and the promo difference reflect shared growth and peak-season overlap.
- **Simple imputation.** Ten missing values were filled with column means.
- **Aggregate forecast.** Chain-level monthly sales cannot by themselves set product quantities or store-level staffing.
- **Units not stated.** The scale and currency of the sales figures are not given.

### Next steps

- Validate the 2025 forecast against actual 2025 sales and refit on the latest data.
- Add prediction intervals and rolling-origin validation.
- Try SARIMAX with promotion and store-count inputs, and a systematic order search.
- Forecast at store or product-category level.
- Evaluate campaign effects with controlled comparisons.

---

## Getting Started

> Update the commands and file names below to match your repository.

```bash
# Clone the repository
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

Core dependencies: `pandas`, `numpy`, `matplotlib`, `seaborn`, `statsmodels`, `scikit-learn`, `jupyter`.

**Data:** place `ZumaMart_Monthly_Sales.csv` in `data/raw/`.

**Run the notebook:**

```bash
jupyter notebook notebooks/ZumaMart_Monthly_Sales.ipynb
```

**Reproduce the best model (quick start)**

```python
import pandas as pd
from sklearn.metrics import mean_absolute_error
from statsmodels.tsa.statespace.sarimax import SARIMAX

df = pd.read_csv("data/raw/ZumaMart_Monthly_Sales.csv", parse_dates=["Date"])
sales = df.set_index("Date")["Total_Sales"].asfreq("MS")

train, test = sales[:"2022-12-01"], sales["2023-01-01":]

# Evaluate on the 24-month holdout (reported MAE: 14.157)
model = SARIMAX(train, order=(1, 1, 1), seasonal_order=(1, 1, 1, 12)).fit(disp=False)
print("SARIMA MAE:", mean_absolute_error(test, model.forecast(len(test))))

# Refit on all data and forecast 2025
final = SARIMAX(sales, order=(1, 1, 1), seasonal_order=(1, 1, 1, 12)).fit(disp=False)
print(final.forecast(12))
```

---

## Repository Structure

> Suggested layout. Adjust to match your repository.

```
<repo-name>/
├── data/
│   ├── raw/              # ZumaMart_Monthly_Sales.csv
│   └── processed/        # Cleaned dataset (dates parsed, missing values filled)
├── notebooks/
│   └── ZumaMart_Monthly_Sales.ipynb
├── reports/
│   └── ZumaMart_Project_Assignment1.pdf
├── docs/
│   └── ZumaMart_Project_Presentation.pptx
├── images/               # Figures used in this README
├── requirements.txt
├── LICENSE
└── README.md
```

---

## Project Materials

- **Analysis report:** `reports/ZumaMart_Project_Assignment1.pdf` (notebook export with findings and management summary).
- **Presentation:** `docs/ZumaMart_Project_Presentation.pptx` (12 content slides, presented 28 November 2026).

---

## Team

Project presentation by the **10Alytics** team:

- Adeyemi B. M.
- Ajileye O. S.
- Rachel A. O.
- Ogunlola J. O.

**Contact:** open an issue on this repository.

---

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details. Check that you are permitted to publish the ZumaMart dataset before committing it to a public repository.

---

## Acknowledgements

- ZumaMart for the project brief and dataset.
- The pandas, statsmodels, scikit-learn, Matplotlib and seaborn communities.
