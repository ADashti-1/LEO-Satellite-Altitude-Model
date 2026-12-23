# LEO Satellite Altitude & Thermospheric Decay Model (CHAMP)

**Anirudh Varanasi, Joe Yip & Aryan Dashti**

A coupled Python modelling, simulation, and visualisation framework that predicts thermospheric mass density, directional aerodynamic drag, and orbital altitude decay for the CHAMP satellite across 7.25 years of space-weather conditions (May 2002 – July 2009), validated against real CHAMP observations.

## Key Features

- **CH-Therm-2018 Density Model (`champ/density.py`):** Evaluates baseline exponential density alongside six empirical modulation factors (solar flux $P_{10.7}$, seasonal DOY, magnetic local time, latitude, longitude, and weighted merging electric field $E_m$), with linear interpolation across the 2004–2005 overlap period and optional SLR scaling ($k_\rho = 1.267$).
- **Directional Aerodynamic Drag (`champ/drag.py`):** Accounts for Earth's co-rotating atmosphere ($\mathbf{v}_{\mathrm{rel}} = \mathbf{v} - \boldsymbol{\omega}_E \times \mathbf{r}$) and irregular satellite geometry using a time-varying effective cross-sectional area:
  $$A_{\mathrm{eff}}(\alpha) = C_x \cos\alpha + C_y \sin\alpha$$
  with frontal area $C_x = 0.7425\,\mathrm{m}^2$ and lateral area $C_y = 3.1203\,\mathrm{m}^2$.
- **Stochastic Density Perturbations (`champ/altitude.py`):** Models unresolved short-timescale variability multiplicatively via an exact Ornstein–Uhlenbeck recurrence ($\tau = 300\,\mathrm{s}$, $\sigma = 0.05$, seed `73819`).
- **Orbital Altitude Decay ODE (`champ/altitude.py`):** Integrates mean orbital altitude across five manoeuvre-separated mission sections using `scipy.integrate.solve_ivp` (RK45) with time-varying $A_{\mathrm{eff}}(t)$, then superimposes analytical WGS84 oblateness, $J_2$ gravitational perturbations, and exponentially decaying eccentricity oscillations.
- **Parameter Calibration (`champ/optimisation.py`):** 6-pass, 15-point coarse-to-fine optimisation for global $C_D$, density scale/offset, and per-section $(C_D, b_j)$ parameters.
- **Interactive Web Apps (`explorer.py`, `extract.py`, `catalogue.py`):** Streamlit interfaces for interactive model-vs-CHAMP comparison, 3D Earth–orbit plotting, custom archive extraction, and local dataset cataloguing.
- **Residual Diagnostics (`champ/diagnostics.py`):** Spectral cycle search (Lomb–Scargle), single-factor residual profiles, 2D physical coupling heatmaps, geomagnetic lag analysis, and held-out gradient-boosting variance attribution.

## Repository Layout

```text
.
├── main.py                # CLI entry point (runs full pipeline & launches explorer)
├── explorer.py            # Interactive Streamlit comparison & 3D orbit app
├── extract.py             # Streamlit TND/SP3/OMNI2 extraction tool
├── catalogue.py           # Streamlit local archive inventory & file previewer
├── champ/                 # Core physics, data processing, plotting & diagnostics
├── data/
│   ├── processed_champ_data.csv
│   └── data.csv           # Small sample CSV
├── tests/
│   └── test_simulation.py # Unit tests for area projection, solver, optimisers & seed
└── requirements.txt
```

## Setup & Usage

Install dependencies in a virtual environment (Windows PowerShell):

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

On Linux/macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Common commands:

| Command | Purpose |
|---|---|
| `python main.py` | Run the full simulation pipeline, save `outputs/density_results.csv`, and launch the explorer |
| `python main.py --no-ui` | Run the models and print summary statistics without launching Streamlit |
| `python main.py --no-ui --diagnostics --plots` | Also generate diagnostic plots/report and display standalone Matplotlib plots |
| `python -m streamlit run explorer.py` | Launch the interactive Satellite Data Explorer |
| `python -m streamlit run extract.py` | Extract custom date ranges from a local raw `champ_data/` archive |
| `python -m streamlit run catalogue.py` | Browse and preview files in a local raw `champ_data/` archive |
| `python -m champ.diagnostics` | Run residual error diagnostics on `outputs/density_results.csv` |
| `python -m unittest discover -s tests -v` | Run the unit test suite |

## References

- Xiong et al. (2018), *An empirical model of the thermospheric mass density derived from CHAMP satellite*, Annales Geophysicae, 36, 1141–1152.
- Vielberg et al. (2021), *TND-IGG RL01: Thermospheric neutral density from accelerometer measurements*.
- GFZ German Research Centre for Geosciences, *Rapid Science Orbits (RSO) – CHAMP (L06, v01)*.
- NASA Space Physics Data Facility, *OMNI2 Hourly Data*.
