# WPF Phase I — WAsP Baseline

**Wind Power Forecasting Using WAsP and Machine Learning** — Final Year Project, Phase I (7th semester) completed.

A hybrid wind power forecasting system for the **49.3 MW Artistic Energy (AEPL) wind farm in Jhimpir, Sindh**, developed at COMSATS University Islamabad under NRPU Project No. 100734 in collaboration with NPCC, supporting Pakistan's Alternative Renewable Energy Policy (AREP) target of 30% variable renewable energy penetration by 2030.

**Phase I result:** the standalone WAsP physical baseline, validated against 103,488 SCADA records, achieved **R² = 0.9671**, MAE **2.2514 MW** (nMAE 4.57%) and RMSE **2.9246 MW** (nRMSE 5.93%). Full metrics are in [`results.md`](results.md); the complete progress report is [`FYP_Report.pdf`](FYP_Report.pdf).

![Project architecture — Phase I baseline generation and Phase II planned enhancement](images/project-architecture.png)

## Project Overview

Numerical Weather Prediction (NWP) models are limited to 3–10 km resolution — too coarse for plant-level forecasting. Phase I built a microscale physical baseline that goes beyond those limits using **QGIS, MATLAB, WAsP 12.10 and WAsP Climate Analyst**:

- 30 m NASA SRTM terrain model and surface roughness map of the Jhimpir wind corridor
- Verified coordinates for all **29 GE 1.7-103 turbines** extracted from OpenStreetMap
- A **2D power lookup table** (60 directions × 26 wind speeds) generated in WAsP
- Validation against historical SCADA data

Phase II (8th semester) will layer AI/ML/DL models on top of this physical baseline to correct its residual bias (+1.4216 MW) and improve multi-horizon forecast accuracy.

## Objectives

| # | Objective | Status |
|---:|---|---|
| 1 | Terrain and turbine configuration — SRTM environment and roughness map in QGIS, verified turbine coordinates via MATLAB | ✅ Accomplished |
| 2 | Wind simulation and power lookup table — observed wind climate and WAsP 12.10 modelling, 60 × 26 lookup table | ✅ Accomplished |
| 3 | SCADA baseline validation — MAE, MSE, RMSE, nMAE, nRMSE, MAPE, Bias and R² against 108,000 SCADA records | ✅ Accomplished |
| 4 | AI/ML/DL improvement — train models on AEPL meteorological data + WAsP baseline to reduce residual bias | 🔜 Phase II |

## Wind Farm Specifications

| Parameter | Value |
|---|---|
| Plant | Artistic Energy (Pvt.) Limited (AEPL) |
| Location | Jhimpir Wind Corridor, Thatta District, Sindh, Pakistan |
| Capacity | 49.300 MW gross / 47.200 MW net export |
| Turbines | 29 × GE 1.7-103 (IEC Class S), 1.7 MW each |
| Hub height / rotor diameter | 92.0 m / 103.0 m |
| Operating envelope | Cut-in 3.0 m/s · Rated 11.5 m/s · Cut-out 22.0 m/s |
| Commissioned | March 2018 |

## Phase I Progress

| Task | Completed | Deliverable |
|---|---|---|
| Literature review | 15 Aug 2026 | WAsP, statistical, physical, ML, DL and hybrid forecasting methods |
| WAsP 12.10 licensing & setup | 28 Aug 2026 | DTU Wind Energy academic licence activated (WAsP + Climate Analyst) |
| QGIS topographic & roughness maps | 25 Sep 2026 | Roughness and orography maps digitised to `.map` format |
| Turbine placement | 10 Oct 2026 | All 29 turbines placed at verified coordinates |
| Wind climate & turbine modelling | 22 Oct 2026 | OWC/GWC files and WTG model generated |
| Power lookup table generation | 30 Oct 2026 | Plant simulated, lookup tables exported |
| Baseline evaluation | 10 Nov 2026 | R² 0.9671, MAE 2.2514 MW, RMSE 2.9246 MW |

## Results

| Metric | Value |
|---|---:|
| Valid predictions | 103,488 / 108,000 (95.82%) |
| MAE | 2.2514 MW (nMAE 4.57%) |
| MSE | 8.5535 MW² |
| RMSE | 2.9246 MW (nRMSE 5.93%) |
| MAPE | 29.89% |
| R² | **0.9671** |
| Bias | +1.4216 MW (+2.88%) |

![Phase I baseline error metrics](images/baseline-metrics.png)

See [`results.md`](results.md) for the full evaluation, methodology and interpretation.

## Challenges and Adaptations

- **SRTM vs QGIS projection errors** — raw SRTM tiles caused slope speed-up errors in WAsP; QGIS was used to set correct projection parameters and smooth elevation data before export.
- **Turbine coordinates** — provided coordinates fluctuated by hundreds of metres from actual locations, which breaks wake calculations; MATLAB scripts extracted true coordinates from OpenStreetMap XML instead.
- **Plant-by-plant modelling** — instead of one unified WAsP model for all wind farms, each plant is modelled separately, respecting WAsP's microscale limits around the met tower.

## Confidentiality — Why the WAsP/QGIS Files Are Not Here

The WAsP and QGIS project files from this work — terrain and roughness maps, observed/generalised wind climate files, turbine placement files, the power lookup table and the SCADA dataset — are **intentionally not included in this repository**. This is a confidential partner project (NRPU Project No. 100734 with NPCC/AEPL), and those files and data cannot be shared publicly.

What this repository does share is the methodology, the project documentation and the summary results, so the work can be understood and evaluated without exposing confidential project assets.

## Phase II Plan

- Feature engineering and temporal alignment of WAsP simulation outputs with real meteorological and operational data
- Model development and training (Python/MATLAB) for non-linear flow patterns, terrain and wake effects
- Benchmarking against the Phase I baseline with MAE, RMSE, nRMSE and R²
- Thesis compilation and defence

## Related WPF Repositories

- [WPF Using Random Forest and XGBoost](https://github.com/muhammadbilal1010/WPF-using-XGboost-randomForest) — ensemble regression on turbine data (XGBoost R² 0.996892)
- [WPF Using Regression Models on MATLAB](https://github.com/muhammadbilal1010/WPF-Using-Regression-Models-on-MATLAB) — five regression models compared (Ridge R² 0.94415)
- [WPF Using Frequency-Time Routing](https://github.com/muhammadbilal1010/WPF-using-FrequencyTimeRouting) — RouteTS in MATLAB (average MSE 0.5380)
- [WPF — RouteTS and Other Baseline Models](https://github.com/muhammadbilal1010/WPF-ROUTE-TS-and-other-baseline-models) — RouteTS vs Linear/NLinear/DLinear/FITS/Autoformer

## Repository Structure

```text
WPF-Phase-I-WAsP-Baseline/
├── FYP_Report.pdf        # Phase I progress report (18 pages)
├── results.md            # Baseline evaluation metrics and methodology
├── images/
│   ├── project-architecture.png  # Project architecture from the FYP report
│   └── baseline-metrics.png  # Error metrics chart
├── README.md
└── .gitignore
```

## Team

- **Muhammad Bilal** — BS Computer Engineering, COMSATS University Islamabad · [@muhammadbilal1010](https://github.com/muhammadbilal1010)
- **Muhammad Eshan Ali** — BS Computer Engineering, COMSATS University Islamabad
- **Supervisor:** Dr. Muhammad Dilshad Sabir, Department of Computer Engineering
