# NYC Airfares and Jet Fuel Prices: Airline Pricing and Capacity Decisions

**DATA 400 – Fall 2026** | **Jules, Thao, Rose**

This project studies how changes in jet fuel prices are associated with airfares and seat capacity in U.S. domestic markets departing the New York City area (EWR, JFK, LGA, HPN, ISP, SWF), and whether those associations vary with route distance and market concentration.


## Research question and hypotheses

> How are changes in jet fuel prices associated with airfares and seat capacity in U.S. domestic markets departing the New York City area, and how do these associations vary with route distance and market concentration?

| | Hypothesis | Result |
|---|---|---|
| **H1** | Longer routes show larger fare responses to fuel-price changes | **Suggestive**: +$15.45 per 1,000 mi per $1/gal; conservative p = 0.063; driven by the 2022–2023 fuel spike and reversal |
| **H2** | More concentrated routes show larger fare responses | **Not supported**: fuel × HHI insignificant (conservative p = 0.246 in $, 0.219 in %) |
| **H3** | Airlines adjust seat capacity differently by concentration when fuel moves | **Supported as an association**: −1.31 arc-% points per 1,000 HHI per $1/gal; conservative p = 0.033 |

A result counts as significant only if the **conservative p-value** is below 0.05. That value is the largest of three p-values: two-way clustered (market and quarter), wild cluster bootstrap by quarter, and wild cluster bootstrap by market.


## Getting the data

All sources are public. Download them into a folder named **`Data/`** next to the notebook. The notebook finds each file by **keywords in its file name**, so keep the default names the sites give you.

| # | Source | What to download | File name must contain |
|---|---|---|---|
| 1 | U.S. DOT Consumer Airfare Report, **Table 1a** (All U.S. Airport Pair Markets) | Full table as CSV from [data.transportation.gov](https://data.transportation.gov/Aviation/Consumer-Airfare-Report-Table-1a-All-U-S-Airport-P/tfrh-tu9e) | `Table 1a` |
| 2 | BTS **T-100 Domestic Segment (U.S. Carriers)** | One CSV per year, **2021–2026**, from [TranStats](https://www.transtats.bts.gov/Tables.asp?QO_VQ=EEE). Choose the table, set the year and "All Months", select all fields, then download. | `T100D_SEGMENT_US_CARRIER` |
| 3 | EIA **U.S. Gulf Coast kerosene-type jet fuel spot price**, daily | [EER_EPJK_PF4_RGC_DPGd.xls](https://www.eia.gov/dnav/pet/hist_xls/EER_EPJK_PF4_RGC_DPGd.xls) | `EER_EPJK` |
| 4 | **CPI-U**, all items, not seasonally adjusted (BLS series CUUR0000SA0) | CSV of FRED series [CPIAUCNS](https://fred.stlouisfed.org/series/CPIAUCNS) | `CPIAUCNS` |

The BTS **Airline Fuel Cost and Consumption** table is used only as industry context. To check the assumed fuel burn, enter yearly U.S. domestic gallons in `BTS_DOMESTIC_GALLONS` in the settings cell.


## How to run

1. Install Python 3.10+ and the packages:
   ```bash
   pip install -r requirements.txt
   ```
   `requirements.txt` should list: `pandas`, `numpy`, `scipy`, `statsmodels`, `matplotlib`, `xlrd` (xlrd is needed to read the EIA `.xls` file). Pin the exact versions with `pip freeze` once the notebook runs cleanly.
2. Put the raw files in `Data/` (see above).
3. Open `nyc_fuel_full_analysis.ipynb` and choose **Run All**.
   - The first cell prints the raw data folder it found, the file it matched for each source, and the package versions.
   - The wild cluster bootstrap uses 9,999 draws (seed 400), so a full run can take several minutes.
4. Outputs appear in `data/processed/`, `output/figures/` and `output/tables/`.

All key settings are in the second code cell, each with a comment: sample period, NYC airports, the nonstop threshold, regional-to-network carrier mapping, Easter quarters, bootstrap draws and seed, and the fuel-burn assumption.

## Data preparation 

- **Fare panel:** 262,087 Table 1a airport-pair quarters → 41,392 in 2021 Q1–2026 Q1 → 8,921 with NYC on one side → 8,353 valid rows. These collapse to 84 NYC destination markets, of which **58** have a fare in all 17 quarters and at least 39 nonstop departures per quarter. That gives **986 market-quarters** (2022 Q1–2026 Q1), and year-over-year differencing leaves **754 observations** in 13 quarters.
- **Seat panel:** the **83** markets with nonstop service throughout 2022, observed 2023 Q1–2026 Q2 (**1,162** market-quarters). Route exits are kept as zero seats.
- **T-100 cleaning:** scheduled passenger flights only; zero-seat, zero-departure and intra-NYC records dropped; regional airlines flying for one network carrier are mapped to that partner.
- **Real dollars:** fares and fuel are converted to **2026 Q1 dollars** with CPI-U. The missing October 2025 CPI value is interpolated.
- **Route traits** (distance and seat-share HHI) are fixed at their **2022** values, before the outcomes they explain.

### Key variables

| Variable | Definition |
|---|---|
| Δ fare (%) | 100 × log change in real fare vs the same quarter a year earlier |
| Δ fare ($) | Dollar change in real fare vs the same quarter a year earlier |
| Δ fuel | Change in real jet fuel price ($/gal) vs the same quarter a year earlier |
| Δ seats | Arc-% change in seats: 200 × (S<sub>t</sub> − S<sub>t−4</sub>) / (S<sub>t</sub> + S<sub>t−4</sub>); a route exit = −200 |
| Distance | 2022 passenger-weighted route distance, thousands of miles |
| HHI | 2022 seat-share Herfindahl–Hirschman Index, thousands of points |
| Weight | 2022 average daily passengers |

## Model

Weighted least squares with route and quarter fixed effects:

```
ΔY_it = α_i + λ_t + β1 (ΔFuel_t × Distance_i) + β2 (ΔFuel_t × HHI_i) + ε_it
```

- **α_i (route effects)** absorb persistent differences between markets.
- **λ_t (quarter effects)** absorb everything common to all routes in a quarter, including the national fuel price itself. The model therefore identifies only *differences between routes*.
- **β1** is the extra fare response per 1,000 miles for each $1/gal change in fuel. **β2** is the extra response per 1,000 HHI points.
- H3 uses the same model with Δ seats as the outcome.

The notebook also estimates benchmark models (intercept only, national fuel, pooled), 16 robustness specifications, a placebo using next year's fuel, leave-one-year/quarter/market-out checks, a triple interaction, lagged fuel, and a monthly event study of the March 2026 fuel shock.

**Implementation check:** fixed-effect absorption is verified against a dummy-variable regression and `statsmodels`, and the fast bootstrap against a brute-force bootstrap that re-estimates the full model.

## Main results

| Term (per $1/gal) | Estimate | Two-way p | Conservative p |
|---|---|---|---|
| H1 Fuel × Distance ($) | +15.45 | 0.001 | 0.063 |
| H1 Fuel × Distance (%) | +3.04 | 0.009 | 0.254 |
| H2 Fuel × HHI ($) | +1.36 | 0.239 | 0.246 |
| H2 Fuel × HHI (%) | +0.58 | 0.164 | 0.219 |
| **H3 Seats: Fuel × HHI** | **−1.31** | **0.019** | **0.033** |

- The distance effect keeps its sign in 15 of 16 dollar specifications but falls to −$0.11 once the 2023-vs-2022 comparisons are dropped.
- Fuel terms add little in-sample fit beyond route and quarter effects (RMSE 7.30 → 7.20).
- The illustrative incremental pass-through is about 110% (95% CI 59–162%). It assumes 14 gallons per 1,000 passenger-miles, a figure not verified with BTS data.

## Limitations

- Only 13 quarters of fuel change, 11 of them declines.
- The 2022–2023 fuel spike coincided with the post-COVID recovery.
- DOT fares include connecting itineraries, while distance, seats and HHI describe nonstop service.
- The March 2026 event study fails its pre-trend test (p = 0.006), so it is descriptive only.
- Results apply to 58 established NYC routes, not to all U.S. routes.

## Deliverables

- Final report: https://github.com/rosenguyen2107/Airline-Responses-to-the-2026-Fuel-Shock/blob/main/Report.pdf
- Poster: https://github.com/rosenguyen2107/Airline-Responses-to-the-2026-Fuel-Shock/blob/main/Poster.pdf
- Presentation slides: https://github.com/rosenguyen2107/Airline-Responses-to-the-2026-Fuel-Shock/blob/main/Presentation.pdf

## Data license

All data come from U.S. government sources (DOT, BTS, EIA, BLS) and from FRED, and are in the public domain or free to reuse with attribution. No personal information is used.
