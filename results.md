# Results — Phase I WAsP Baseline Validation

Standalone WAsP physical baseline evaluated against historical SCADA records for the 49.3 MW Artistic Energy (AEPL) wind farm, Jhimpir. Source: Phase I progress report ([`FYP_Report.pdf`](FYP_Report.pdf), Table 5).

## Evaluation metrics

| Evaluation metric | Raw value | Normalised (% of capacity) |
|---|---:|---:|
| Total observations | 108,000 | 100.00% |
| Valid predictions | 103,488 | 95.82% |
| Mean Absolute Error (MAE) | 2.2514 MW | 4.57% nMAE |
| Mean Squared Error (MSE) | 8.5535 MW² | — |
| Root Mean Square Error (RMSE) | 2.9246 MW | 5.93% nRMSE |
| Mean Absolute Percentage Error (MAPE) | 29.89% | — |
| Coefficient of Determination (R²) | **0.9671** | — |
| Mean Prediction Bias | +1.4216 MW | +2.88% nBias |

![Phase I baseline error metrics](images/baseline-metrics.png)

## How the baseline was produced

1. **Terrain and roughness maps (QGIS)** — 30 m NASA SRTM elevation data for the Jhimpir wind corridor, projected to UTM Zone 42N, with digitised surface roughness (z₀ 0.01–0.05 m semi-arid scrub/soil, up to 1.50 m for built structures), exported to WAsP map format.
2. **Turbine placement** — all 29 GE 1.7-103 turbines (92 m hub height, 103 m rotor) placed at verified coordinates extracted from OpenStreetMap XML in MATLAB, because the originally provided coordinates fluctuated by hundreds of metres, which would corrupt wake calculations.
3. **Observed and generalised wind climate** — WAsP Climate Analyst processing of on-site anemometer data (90 m) into Weibull parameters across 12 directional sectors, producing OWC/GWC files.
4. **Turbine model** — GE 1.7-103 power and thrust curves configured as a WAsP `.wtg` file applied at all 29 locations.
5. **Power lookup table** — 2D lookup table over **60 directions × 26 wind speeds** generated in WAsP 12.10 and evaluated in MATLAB against SCADA records.

## Data quality

The quality filter removed 4.18% of faulty readings caused by sensor outages, maintenance activities and grid shutdowns, keeping 103,488 valid timestamps (95.82%).

## Reading the results

- **R² = 0.9671** shows the physical WAsP baseline already explains most of the variance in plant output — a strong Phase I foundation.
- The **+1.4216 MW bias** (+2.88%) means the standalone physical model systematically over-predicts. Diagnostic analysis links this to day-to-night thermal stability changes, cut-in non-linearities at 3.0 m/s, and cubic-ramp behaviour.
- Those residual patterns are exactly what **Phase II** targets: AI/ML/DL models trained on AEPL meteorological data combined with this WAsP baseline to reduce residual bias and improve multi-horizon forecast accuracy.

## Confidentiality note

The WAsP and QGIS project files behind these results — terrain/roughness maps, wind climate (OWC/GWC) files, turbine placement files, power lookup tables and the SCADA dataset — are **not included in this repository**. This is a confidential partner project, so those files cannot be shared publicly. This repository documents the methodology and the summary results only.
