# Apartment Prices in Saint Petersburg and the Leningrad Region

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458?logo=pandas&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-regression-4B8BBE)
![SciPy](https://img.shields.io/badge/SciPy-hypothesis%20testing-8CAAE6?logo=scipy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

What makes one apartment more expensive than another? This project analyses **23,699 apartment listings** in Saint Petersburg and the surrounding Leningrad region (Nov 2014 - May 2019) to find the factors an automated valuation system should use. It covers careful data cleaning, exploratory analysis, two hypothesis tests and a regression that puts a percentage on each factor.

**Key findings**

- **Saint Petersburg is about 50% more expensive per m²** than the rest of the region: median **104k vs 70k RUB/m²** (Welch t-test and Mann-Whitney, p < 0.001).
- **Inside the city, each km from the centre lowers the price per m² by about 2.1%**, all else equal. Prices stay high (about 110-130k RUB/m²) within 8 km, then fall to around 90k beyond 20 km.
- **Quality premiums, all else equal:** ceilings of 2.7 m or more **+8%**, buildings with 10+ floors **+10%** (vs up to 5 floors), first floor **-7%**.
- **Total price depends on size; price per m² depends on location and quality.** Area has a 0.74 correlation with price but almost none (0.04) with price per m².
- **Cleaning changed the main conclusion.** The first version filled missing distances with one median (13 km), which placed 5,205 listings from other towns "13 km from the centre" and produced a false 60% price drop within 5 km.

![Price by distance to the centre](images/spb_price_by_distance.png)

---

## Table of Contents

- [Dataset](#dataset)
- [Data Cleaning](#data-cleaning)
- [Method](#method)
- [Results](#results)
- [Project Structure](#project-structure)
- [How to Run](#how-to-run)
- [Limitations and Next Steps](#limitations-and-next-steps)
- [Author](#author)

---

## Dataset

`data/real_estate_data.csv` (tab-separated) - 23,699 listings, 22 columns. The dataset was provided by the course instructor.

| Column | Description |
|---|---|
| `last_price` | Price when the listing was removed, roubles |
| `total_area`, `living_area`, `kitchen_area` | Areas, m² |
| `rooms`, `ceiling_height`, `floor`, `floors_total` | Layout and building |
| `studio`, `open_plan`, `is_apartment`, `balcony` | Flags and number of balconies |
| `locality_name` | Town or settlement (Russian; the notebook translates the main ones) |
| `cityCenters_nearest`, `airports_nearest`, `parks_*`, `ponds_*` | Distances filled automatically from the map, m |
| `first_day_exposition`, `days_exposition` | Publication date and days until removal |

## Data Cleaning

The key step was to ask **why** values are missing before filling them.

| Issue | First version | This version |
|---|---|---|
| `days_exposition` missing (13%) - flats still for sale at export | Rows dropped | Kept and flagged as active |
| `cityCenters_nearest` missing - 0.4% in the city, **68% in other towns** | Filled with one median (13 km) | Left missing; distance analysed for Saint Petersburg only |
| `ceiling_height` missing (39%) | Filled with one median (2.65 m) | Left missing; ceiling analysed on reported values |
| Ceiling heights of 20-32 m | Removed by the filter | Divided by 10 (typos for 2.0-3.2 m) |
| Town names written differently (`посёлок Мурино`, `Мурино`) | Not handled | Unified: 364 names become 305 |
| Locality or floors missing (134 rows) | Dropped | Dropped |

The typical market segment is kept with the limits from the brief (area 10-200 m², price 1-50 million RUB, ceiling 2.2-3.5 m). Result: **22,845 listings (96.4%)**, against 20,394 in the first version.

## Method

1. **Exploratory analysis** of time, location, size and building features, using medians and Spearman correlation because prices are skewed.
2. **Hypothesis tests:** open-plan share by building height (Z-test plus Fisher's exact test, since there are only 67 open-plan flats), and price per m² in Saint Petersburg vs other localities (Welch's t-test plus Mann-Whitney U, since variances differ and the data are skewed).
3. **Valuation regression** for Saint Petersburg (15,134 listings): `log(price per m²) ~ distance + log(area) + rooms + floor type + ceiling category + building height + year + month`, with robust (HC3) standard errors. On the log scale each coefficient reads as a % effect.
4. **Outlier analysis** with the IQR rule on price per m².

## Results

### Location

![Top localities](images/top_localities.png)

Pushkin (100k) and Kudrovo (96k) come close to city prices; Vyborg (58k), Vsevolozhsk (66k) and Gatchina (68k) are the cheapest of the ten largest markets.

### What drives the price

| Spearman correlation with | Total price | Price per m² |
|---|---|---|
| Total area | **0.74** | 0.04 |
| Kitchen area | 0.56 | 0.33 |
| Rooms | 0.52 | -0.13 |
| Ceiling height | 0.51 | 0.36 |
| Distance to centre | -0.44 | **-0.43** |

### Valuation model (Saint Petersburg, all other factors held fixed)

| Factor | Effect on price per m² |
|---|---|
| Each km further from the centre | **-2.1%** |
| First floor (vs middle floors) | **-7.4%** |
| Top floor | -1.8% |
| Ceiling 2.7 m or higher (vs 2.5-2.7 m) | **+8.0%** |
| Building with 10+ floors (vs up to 5) | **+10.1%** |
| Building with 6-9 floors (vs up to 5) | +7.8% |
| Area +10% (same number of rooms) | +2.3% |
| Listed in August-December (vs January) | +2.4% to +3.4% |

R² = 0.34: location and basic features explain about a third of the variation. Full table: `results/hedonic_model_spb.csv`.

### Hypothesis tests

| Hypothesis | Result |
|---|---|
| Open-plan flats are more common in buildings with 10+ floors than in buildings with up to 5 | **Confirmed** (Fisher p = 1.2e-09): 0.54% vs 0.05%. Statistically real, but open plan is rare (0.3% of listings), so it matters little for valuation |
| Price per m² is higher in Saint Petersburg | **Confirmed** (Welch and Mann-Whitney p < 0.001): median 104k vs 70k RUB/m², about +50% |

![Saint Petersburg vs other localities](images/spb_vs_other.png)

### Time and season

The number of listings grows from 132 in 2014 to over 8,000 a year in 2017-2018, so it reflects the growth of the listing platform more than the market, and the busiest month changes every year. The median price per m² fell slightly in 2016 and rose about 13% to early 2019. Listings published in August-December are priced about 3% higher than in January, a small effect that may partly reflect the price rise within each year.

![Seasonality](images/seasonality.png)

### Unusually expensive listings

The IQR rule gives a normal range of 22k-169k RUB/m². **788 listings (3.4%) are above it.** They are 99% in Saint Petersburg, mostly within 7 km of the centre, larger (median 83 m² vs 52 m²) and have higher ceilings (3.0 m vs 2.65 m): the premium segment of the historic centre. A few are clear errors or duplicates (for example two identical listings of a 33 m² flat at 848k RUB/m²).

### What changed from the first version

- The distance conclusion (a fall from 119k to 40-50k RUB/m² within 5 km) came from the median fill and is replaced by the real Saint Petersburg profile.
- The Saint Petersburg premium is about 50%, not 30%; the top-locality list and outlier counts in the text now match the code output.
- The claim that price per m² falls as area grows is not supported (correlation 0.04).
- Welch's t-test and Mann-Whitney replace the plain t-test, Fisher's exact test checks the open-plan result, and the valuation percentages the brief asked for are now estimated.

## Project Structure

```
├── data/
│   └── real_estate_data.csv               # raw listings (tab-separated)
├── images/                                # charts used in this README
├── results/                               # tables produced by the notebook
├── leningrad_apartment_prices.ipynb       # full analysis
├── requirements.txt
└── README.md
```

## How to Run

```bash
git clone https://github.com/trieusonovich/Price-analysis-of-apartment-sales-in-the-Leningrad-region.git
cd Price-analysis-of-apartment-sales-in-the-Leningrad-region
pip install -r requirements.txt
jupyter notebook leningrad_apartment_prices.ipynb
```

The notebook uses relative paths and runs from top to bottom in under a minute.

## Limitations and Next Steps

- **Listing prices, not sale prices.** `last_price` is the price when the listing was removed, which may differ from the final deal.
- **Missing quality data.** Renovation, building age and exact neighbourhood are not in the data; they likely explain much of the remaining variation (R² 0.34).
- **Possible duplicate listings** (the same flat posted more than once) were not removed; a check on price, area, floor and address would help.
- **Administrative areas.** Pushkin, Pargolovo and some other places are formally districts of Saint Petersburg but are listed as separate localities.
- **Next step:** a predictive model (gradient boosting) with a proper train/test split, to compare its accuracy with this interpretable regression.

## Tech Stack

Python, pandas, NumPy, SciPy, statsmodels, Matplotlib, seaborn, Jupyter

## Author

**Nguyen Dinh Trieu** - Economics (Analytical Economics and Econometrics) - [trieu31072004@gmail.com](mailto:trieu31072004@gmail.com)
