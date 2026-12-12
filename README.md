<p align="center">
  <img src="assets/logo.png" alt="DengueWatch logo" width="88">
</p>

<h1 align="center">DengueWatch Sri Lanka</h1>

<p align="center">
  <b>Weekly dengue forecasts for all 25 districts of Sri Lanka, from official public data.</b><br>
  Machine learning pipeline · FastAPI backend · React dashboard in English and සිංහල
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Source-private-555" alt="Source code is private">
</p>

> **This is a showcase repository.** The source code is private. This page shows what the project does, how it is built and how well it works.

<p align="center">
  <img src="assets/overview.png" alt="DengueWatch national overview: risk map of Sri Lanka by district and a sortable table of district forecasts" width="100%">
</p>

## What it does

DengueWatch predicts how many dengue cases each district will report in the next 1–4 weeks, and shows which districts are at high risk or above their usual level for the season.

- **National view:** an interactive risk map of the 25 districts, a sortable forecast table and CSV download.
- **District view:** a 4-week outlook, the past year of cases with the forecast, "forecast vs usual" and a printable PDF report.
- **Outbreak alerts:** flags districts whose forecast is above the usual level for that time of year (endemic channel method).
- **Bilingual:** the whole interface switches between English and Sinhala.
- **Updates itself:** every Monday it downloads the latest official reports and weather, retrains the model and refreshes the dashboard. Admins can also start an update from the app.

## Results

The model is tested with a **rolling-origin backtest**: from every week since January 2023 it forecasts 1–4 weeks ahead using only the data that existed at that time, and is retrained every 13 weeks.

| Forecast horizon | Typical error (MAE, cases) | R² | Better than naive baseline | Outbreak weeks caught | Alert precision |
|---|---|---|---|---|---|
| 1 week | 13.4 | 0.92 | +9% | 77% | 82% |
| 2 weeks | 16.4 | 0.87 | +14% | 75% | 81% |
| 3 weeks | 18.8 | 0.83 | +20% | 72% | 78% |
| 4 weeks | 21.4 | 0.78 | +23% | 71% | 74% |

Gradient Boosting beat Ridge Regression, Histogram Gradient Boosting and three simple baselines (last week, 4-week mean, seasonal average) at every horizon. The 80% prediction intervals covered 84% of real outcomes after calibration.

## How it works

<img src="assets/architecture.svg" alt="Pipeline: data sources, clean and merge, features, models, FastAPI and React" width="100%">

**Data.** Weekly district reports from the National Dengue Control Unit (parsed from PDF, with a check that every report's district counts add up to its printed total), Epidemiology Unit weekly reports back to 2010, daily weather from Open-Meteo aggregated to ISO weeks, and census populations to turn cases into incidence. About 17,900 district-weeks are used for training.

**Features.** Recent incidence (lags of 1–4 weeks, last year), spread from neighbouring districts and the whole country, rainfall, humidity and temperature 2–10 weeks earlier (the lag found in published Sri Lankan studies), heavy-rain and dry-week counts, and seasonality.

**Modelling.** The target is log(1 + weekly cases per 100,000). One model is trained per forecast step (direct forecasting), so no forecast is fed back into another. Risk levels use one national incidence scale so districts can be compared fairly.

**App.** FastAPI serves forecasts, maps, history and CSV exports behind login (salted PBKDF2 password hashes, session tokens, admin roles). Every week's forecasts are archived so they can later be compared with what was actually reported.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="assets/district.png" alt="District outlook for Colombo with 4-week forecast, forecast vs usual and the past year of cases"><br><sub>District outlook</sub></td>
    <td width="50%"><img src="assets/sinhala.png" alt="The national overview in Sinhala"><br><sub>The same dashboard in Sinhala</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/data-and-model.png" alt="Data and model page with data status, model accuracy and data sources"><br><sub>Data freshness, model accuracy and sources</sub></td>
    <td width="50%" align="center"><img src="assets/mobile.png" alt="Mobile layout of the national overview" width="210"><br><sub>Mobile layout</sub></td>
  </tr>
</table>

## Tech stack

| Area | Tools |
|---|---|
| Data & ML | Python, pandas, scikit-learn (Gradient Boosting, Ridge, Hist GBM), Jupyter |
| Data collection | PDF report parsing, Open-Meteo API, scheduled weekly updates |
| Backend | FastAPI, SQLite (users, sessions, update runs, forecast archive) |
| Frontend | React, TypeScript, Vite, Recharts, NSDI district boundaries |

## Limitations

- Educational demonstration only: the forecasts are **not** official surveillance alerts and must not replace public-health guidance.
- Weather for each district comes from one representative location, and weeks beyond the 16-day weather forecast use climatology.
- Mosquito (entomological) data, serotypes and MOH-area resolution are not included because they are not published in machine-readable form.

## About the source code

The code is kept private. I'm happy to walk through it, the data pipeline and the modelling choices in an interview. Reach me through my GitHub profile: [@rohandesilvaa](https://github.com/rohandesilvaa).
