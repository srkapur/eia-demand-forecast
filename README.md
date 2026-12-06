# EIA Electricity Demand Forecasting

An end-to-end MLOps project that forecasts hourly electricity demand for the next 24 hours for ERCOT (Texas). Other regions can be added later.

- **Data:** hourly demand from the US Energy Information Administration (EIA) API, plus hourly temperature from Open-Meteo.
- **Goal:** a model that beats a simple baseline (demand at the same hour yesterday). Predictions will be available through a web API and a dashboard.
- **Monitoring:** the system tracks data drift and forecast error. When performance drops, it retrains, and the new model replaces the live one only if it performs better.
- **Planned stack:** MLflow, Optuna, Prefect, FastAPI, Docker, GitHub Actions, Evidently.

**Status:** work in progress. Phase 0 of 12 (project setup) is done.