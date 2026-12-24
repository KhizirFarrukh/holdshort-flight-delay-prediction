# Flight Delay Prediction

**Project name:** Holdshort
**Category:** Tabular + Time Series
**Difficulty:** Advanced

## Overview

Predict arrival delays by joining FAA on-time performance records with weather observations. Large-scale joins, temporal validation, and probabilistic delay-distribution outputs rather than point estimates.

## Motivation

Travellers and airlines benefit more from knowing how likely a long delay is than from a single average.

## Problem definition

- **Input:** Flight schedule and weather available before departure
- **Output:** distribution of arrival delay

## Data

BTS on-time performance records, NOAA hourly weather and a Kaggle 2015 snapshot.

- <https://www.transtats.bts.gov/Fields.asp?gnoyr_VQ=FGJ>
- <https://www.ncei.noaa.gov/data/global-hourly/>
- <https://www.kaggle.com/datasets/usdot/flight-delays>

## Approach

- **Join at scale:** Match airports to weather stations and align time zones.
- **Time-correct features:** Only information available at the prediction time, including inbound aircraft delay where known.
- **Model the distribution:** Quantile gradient boosting and a delay-bucket classifier.
- **Validate across time:** Train on earlier years, test on later ones.

**Models compared:** Route historical average, logistic regression, quantile LightGBM.

## How success is measured

Pinball loss, Brier score for delays over 15 minutes and calibration plots.

## Challenges

- Leakage from actual departure times.
- Time-zone mistakes in joins.

## Deliverable

A lookup page showing delay probability for a route and time.

## Technology

Python, polars, DuckDB, LightGBM, Streamlit

## Possible extensions

- Analyse how delays propagate through the network.
