# Ensemble Ice Accretion Analysis

`ensemble_analysis.ipynb` runs a modified FRAM (Freezing Rain Accumulation Model) ice-accretion calculation on a 12-member WRF ensemble for a winter storm. It compares how much ice each member produces and saves the flat-ice field for the separate power-outage notebook.

## Ensemble

12 WRF members named `<microphysics>_<PBL>`, combining:

- **Microphysics:** Morrison, NSSL, Thompson, WDM7
- **PBL schemes:** MYJ, MYNN, YSU

The output is every 30 minutes.

## What the notebook does

### 1. Build FRAM input files (run once per event)
For each member, the notebook reads every `wrfout_d01_*` file in parallel and keeps the four FRAM inputs:

| Variable | How it's computed | Units |
|---|---|---|
| `wind_speed` | 10-m wind speed from `U10`, `V10` | m/s |
| `wetbulb` | 2-m wet-bulb temperature (MetPy), from `PSFC`, `T2`, `Q2` | °C |
| `precip_rate` | change in `RAINC + RAINNC` between 30-min outputs, divided by 0.5 h | mm/hr |
| `SR` | WRF `SR` (frozen fraction of precipitation); if missing, (ice + snow + graupel) / (ice + snow + graupel + rain + cloud) | fraction |

Each member is saved as `wrf_framinputs_<member>_<event_date>.nc`. Members that are already saved are skipped, so the step can be re-run after an interruption. The step stops with an error if the output is not every 30 minutes.

### 2. Modified FRAM ice accretion
- **Ice-to-liquid ratio (ILR):** one linear equation in precipitation rate, wet-bulb temperature and wind speed (knots) for each of three precipitation-rate regimes (< 0.5, 0.5–2.5, ≥ 2.5 mm/hr). ILR is clipped to [0, 1] and set to 0 where wet-bulb > 0 °C.
- **Ice accretion rate** = ILR × precipitation rate × liquid fraction (1 − SR). It is non-zero only where wet-bulb ≤ 0 °C and SR < 0.5.
- **Flat ice** is the running total of the accretion rate (mm, then converted to inches).
- **Radial ice** = flat ice × 0.3939.

### 3. Storm-total ice by member
- Radial ice maps, one panel per member (4 × 3 grid)
- Probability that radial ice is at least `threshold_in` (default 0.5"), as the fraction of members
- Flat ice maps, one panel per member

### 4. ILR distributions
ILR histograms for each member at "freezing gridpoints" (wet-bulb ≤ 0 °C), plus one plot with all members' ILR densities overlaid.

### 5. Member Analysis
A table of diagnostics for each member, a table of the averages for each PBL scheme, bar charts of four candidate drivers, and a scatter plot of precipitation rate against ILR. The four candidate drivers are:

1. liquid precipitation feeding accretion
2. the area and duration of freezing gridpoints
3. how close the wet-bulb temperatures are to 0 °C
4. near-surface wind speed

### 6. 2-m temperature near the Mississippi River
2-m temperature for each member, with the 0 °C line and the Mississippi River (Natural Earth), at the time with the most ice-accreting gridpoints. T2 is read directly from the raw `wrfout` files.

### 7. 90th-percentile radial ice
The 90th percentile of storm-total radial ice across members at each grid point, as a high-end scenario.

### 8. Save flat ice
Saves the modified-FRAM flat ice (running total, mm) for every member and time as `fram_flatice_<event_date>.nc`, for use in the outage notebook.

## Files

| File | Written by | Description |
|---|---|---|
| `wrf_framinputs_<member>_<event_date>.nc` | Section 1 | FRAM inputs for one member |
| `fram_flatice_<event_date>.nc` | Section 8 | Flat ice (`flat_ice_mm`) for all members, compressed float32 |
| `*.png` | Figure cells, only if `save_figs = True` | Figures |

## Settings

All event-specific settings are in the **Settings** cell:

| Setting | Meaning |
|---|---|
| `event_date` | Event tag (`ddmonyyyy`), used in file names and titles |
| `archive_name` | WRF archive folder for the event (e.g. `archive_20241214`) |
| `base_path` | Folder that holds one subfolder per ensemble member |
| `wrf_subdir` | Path from a member folder to its `wrfout` files |
| `out_dir` | Where the FRAM input files and the flat-ice file are written |
| `N_WORKERS` | Number of parallel processes for reading `wrfout` files |
| `save_figs` | `True` saves every figure as a PNG |

To run another event (for example 24 Feb 2022), change `event_date` and `archive_name`.

## Requirements

Python 3 with `numpy`, `pandas`, `xarray`, `netCDF4`, `matplotlib`, `cartopy` and `metpy`.

Section 1 uses `fork` multiprocessing, so it needs Linux or macOS. Cartopy downloads Natural Earth state, county and river shapefiles the first time it runs.

## How to run

1. Check the paths in the Settings cell.
2. Run **Kernel → Restart & Run All**. Section 1 only processes members that haven't been saved yet. The later sections need all the member files.

## Notes

- `total_liquid_ice_mm` in the diagnostics is summed over every gridpoint and time, not a single-point total. That is why the values are in the hundreds of thousands.
- The flat-ice maps use the same contour levels as the probability map (0, 1/6, …, 1). The radial-ice maps use 0.1, 0.25, 0.5, 0.75 and 1.0 inches.
- With 12 members, the 90th percentile at each point falls between the 2nd- and 3rd-largest member values.
