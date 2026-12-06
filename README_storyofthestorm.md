# Story of the Storm:

`storyofthestorm.ipynb` describes the large-scale weather setup ("story of the storm") for the winter storm, using both ERA5 reanalysis and a 12-member WRF ensemble. It then checks whether the WRF freezing-rain/sleet zone matches where WRF's frozen fraction of precipitation (SR) changes from liquid to frozen.

## Data

| Source | Location (set in the Settings cell) | Used for |
|---|---|---|
| ERA5 hourly, 37 pressure levels, 0.25° | `gs://gcp-public-data-arco-era5/...` (Google public ARCO archive, anonymous access) | ERA5 maps and table |
| WRF ensemble raw output | `wrf_base/<member>/wrf_subdir/wrfout_d01_*` | WRF synoptic fields |
| WRF-derived FRAM input files | `wrf_glob` (`wrf_framinputs_<member>_14dec2024.nc`) | SR, precipitation rate, WRF domain extent and reference longitude |

The ensemble has 12 members, named `<microphysics>_<PBL>`, with Morrison, NSSL, Thompson or WDM7 microphysics and MYJ, MYNN or YSU PBL schemes. The WRF paths point to the research computing cluster, so you need access to those directories to run the WRF sections. The first map time (12Z 13 Dec) has no WRF output, so the WRF figures cover three of the four map times.

## Settings

Everything you are likely to change is in the **Settings** cell:

| Setting | Meaning |
|---|---|
| `event_date` | Event day (`ddmonyyyy`). The map times are 12Z the day before through 00Z the day after. |
| `lon_w, lon_e, lat_s, lat_n` | Synoptic map box (degrees) |
| `ref_lon_manual` | Reference longitude for the 0 °C-line readout if no `wrf_framinputs` file is found |
| `wrf_glob` | Path pattern for the `wrf_framinputs` files |
| `wrf_base`, `wrf_subdir` | Where the `wrfout` files are |
| `wrf_member` | `"mean"` for the ensemble mean, or one member name (e.g. `"Thompson_MYNN"`) |
| `wrf_grid_deg` | Spacing (degrees) of the lat/lon grid that WRF fields are averaged onto |
| `pink`, `pink_edge` | Fill and outline colors for the freezing-rain/sleet zone |
| `save_figs` | `True` saves every figure as a PNG in the working directory |

In the SR analysis cell, `sr_precip_min` (default 0.1 mm/hr) sets the precipitation rate below which SR is hidden. The ensemble-mean SR is shown only where at least half of the members are precipitating.

## Requirements

Python 3 (developed on 3.13) with:

- `numpy`, `pandas`, `xarray`, `matplotlib`, `cartopy`
- `netCDF4` (or another xarray NetCDF engine) for the WRF files
- `zarr` and `gcsfs` for reading ERA5 from Google Cloud Storage (installed, not imported)

The ERA5 step needs an internet connection.

## How to run

1. Edit the paths in the Settings cell if your data are somewhere else.
2. Run **Kernel → Restart & Run All**. The cells depend on each other and must run from top to bottom.
3. To save the figures, set `save_figs = True` before running.

## Notes and caveats

- **ERA5 surface low on the box edge:** at all four times the lowest ERA5 MSLP in the map box lies on the box edge, so the table flags it "(box edge!)". The red "L" on those maps marks the lowest pressure inside the box, not necessarily the storm center.
- **WRF lows and troughs:** lows and 500-hPa troughs that fall on the edge of the WRF domain are reported as "outside WRF domain", and no "L" is drawn for them.
- **Gravity constant:** the ERA5 height conversion uses g = 9.80665 m s⁻² and the WRF conversion uses 9.81 m s⁻². The difference is negligible for these maps.
- **"Pink" region:** both the notebook and Dr. Gray's question call the freezing-rain/sleet zone "pink". On the maps it is a light purple (`#c77dff`).