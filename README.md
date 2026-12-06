# Modeling Ice Accretion Impacts on Electric Infrastructure Using WRF Output

This repository contains the Jupyter notebooks, scripts and figures for a study of freezing-rain ice accretion and the resulting customer power outages, using a 12-member WRF ensemble.

The main case study is the **14 December 2024** winter storm. The workflow is set up per event and has also been run for **5 January 2025** and **24 February 2022**.

## Workflow: run the notebooks in this order

Each notebook has its own README with full details (data, settings, outputs and caveats). Please read before running that notebook.

| Step | Notebook | README | What it does |
|---|---|---|---|
| 1 | `storyofthestorm.ipynb` | `README_storyofthestorm.md` | Sets up the meteorology of the event |
| 2 | `ensemble_analysis.ipynb` | `README_ensemble_analysis.md` | Builds the FRAM inputs and computes ice accretion for each ensemble member |
| 3 | `outageFRZRanalysis.ipynb` | `README_outageFRZRanalysis.md` | Turns ice into outage probabilities and checks them against observed outages |

### Running a new event
Each notebook has a settings cell at the top. Set the event date (and storm days) there, then run the three notebooks in order. Each README lists the event-specific inputs.

## Data

- **WRF ensemble:** 12 members, NetCDF4 (`wrfout_d01_*`), 30-minute output covering each event. Stored on the university HPC.
- **ERA5:** read directly from Google's public ARCO ERA5 archive (no login needed).
- **HRRR:** downloaded with Herbie, for the training curve.
- **EAGLE-I power outages (ORNL):** Event-year files come from the ORNL/Globus EAGLE-I datasets.

### How to access the data
- **For users on the university HPC:** the raw WRF output files are stored in the shared project directory. The derived files (FRAM inputs, flat ice, cached HRRR and EAGLE-I data) are written to the folders set in each notebook's settings cell.

## License
MIT License
