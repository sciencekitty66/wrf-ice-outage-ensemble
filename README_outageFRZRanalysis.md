# Freezing Rain and Power Outages: HRRR Training Curve Applied to WRF FRAM Ice

`outageFRZRanalysis.ipynb` estimates how likely each county is to have a power outage during a winter storm, using the WRF ensemble's modified-FRAM ice forecasts. It works in three steps:

1. **Train:** link HRRR freezing rain to observed outages (EAGLE-I) over four past cold seasons.
2. **Predict:** apply that relationship to the flat ice from each WRF ensemble member for the event.
3. **Verify:** compare the predictions with the outages EAGLE-I observed during the event.

It is the third notebook in the workflow, after the story of the storm notebook and the ensemble analysis notebook. It reads the `wrf_framinputs_*` and `fram_flatice_*` files that the ensemble analysis notebook writes.

## What the notebook does

### Settings and WRF domain
- **Settings:** event dates, file paths and analysis choices, all in one cell. Only the **EDIT PER EVENT** block changes between events.
- **WRF domain:** the extent comes from the event's first `wrf_framinputs` file. The analysis uses only the US counties inside that box (2021 Census county boundaries).

### 1. HRRR daily freezing rain by county (training data)
- **Seasons:** every day from Nov 1 to Mar 31 in the 2018–19 through 2021–22 seasons. HRRR has freezing rain (`FRZR`) from HRRRv3 (Jul 2018), and the EAGLE-I figshare data ends in 2022.
- **Daily totals:** the hourly freezing rain from the 00Z run (forecast hours 1–24) is summed, using Herbie. Only hours with 2-m wet-bulb ≤ −1 °C count (Stull 2011 wet-bulb; threshold from Sanders and Barjenbruch).
- **County values:** each day is reduced to the mean and maximum over the HRRR grid points in each county.
- **Cache:** each day is saved as `fzra_<date>.csv` in `save_dir`, so later runs only download days that are missing. Days with missing HRRR files are skipped and listed.

### 2. Domain-total time series
For each season, a plot of daily freezing rain summed over the domain counties against EAGLE-I domain-total peak customers out, plus same-day and next-day Spearman correlations.

### 3. FRZR > outage curve
- **County-day table:** for each county and UTC day, the 2-day freezing rain (that day's county maximum plus the previous day's) and the peak percent of customers out. Customer totals come from the EAGLE-I modeled-customers file.
- **Rows dropped:** county-seasons EAGLE-I didn't monitor, counties without customer totals, and rows above 100%.
- **Outage:** a county-day with at least `OUT_EVENT`% of customers out (default 5%).
- **The curve:** the probability of an outage in each 2-day freezing-rain bin: 0, 0–2.5, 2.5–6.35, 6.35–12.7, 12.7–20 and ≥ 20 mm. The 95% confidence intervals come from resampling whole weeks 1,000 times. The curve is saved as `frzr_outage_curve.csv`.

### 4. Apply the curve to WRF FRAM flat ice
- **Daily ice:** each member's running-total flat ice is turned into daily amounts, then county maximums and 2-day totals, in the same way as the training data.
- **Probabilities:** each member's 2-day ice is converted to an outage probability with the curve (with the low and high CI values too), then the probabilities are averaged across members.
- **Outputs:** a table of each member's expected number of outage counties, maps of ensemble-mean ice, outage probability and member spread, and a 4 × 3 grid of member maps.

### 5. Flat ice vs. liquid freezing rain
- **Why:** the curve was trained on *liquid* freezing rain but is applied to *flat ice*.
- **Comparison:** WRF liquid freezing rain is computed from the same runs: precip rate × (1 − SR), counted only where wet-bulb ≤ −1 °C. It is compared with flat ice county by county, which gives an effective ice-to-liquid ratio, a rank correlation, and the expected outage counties from each predictor.

### 6. Verification against observed outages
- **Observed data:** EAGLE-I outages from the event-year file, over the storm days plus the day after. Only counties EAGLE-I reported that year are scored.
- **County-level check:** each county's storm-maximum probability against whether it ever reached the outage threshold. Reports AUC, Brier skill score, rank correlation, and expected vs. observed counties.
- **County-day check:** scored the same way the curve was built, for the whole domain, inside the "ice area" (ensemble-mean 2-day ice ≥ 2.5 mm) and outside it. Includes a reliability table.
- **Two comparisons:** flat ice vs. liquid freezing rain as the predictor, and averaging member probabilities vs. applying the curve to the ensemble-mean ice.

### 7. Outage-threshold sensitivity
Rebuilds the curve with 1, 2, 5 and 10% outage thresholds and scores each version on the event.

### 8. County size
The curve split into small, medium and large counties (terciles of customers served).

## Requirements

Python 3 with:
- `numpy`, `pandas`, `xarray`, `geopandas`, `matplotlib`
- `herbie-data` (and `cfgrib`) for HRRR
- `scipy`, `scikit-learn`, `requests`, `tqdm`

**Internet access** is needed to download HRRR (first run only), the Census county shapefile, and EAGLE-I from figshare. The event-year EAGLE-I file is read from disk.

## How to run

1. Edit the **EDIT PER EVENT** block.
2. Run **Kernel → Restart & Run All**.

The first run downloads four seasons of HRRR, which takes a long time. Later runs use the cache.