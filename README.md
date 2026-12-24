# Holdshort: Flight Delay Prediction

Predict arrival delays by joining FAA on-time performance records with weather observations. Large-scale joins, temporal validation, and probabilistic delay-distribution outputs rather than point estimates.

> **Status: planning.** This repository currently holds the project documentation. There is no code and there are no results yet.

## What it does

Travellers and airlines benefit more from knowing how likely a long delay is than from a single average.

| | |
|---|---|
| **Input** | Flight schedule and weather available before departure |
| **Output** | distribution of arrival delay |
| **Category** | Tabular + Time Series |
| **Difficulty** | Advanced |

## Planned work

1. **Join at scale**
2. **Time-correct features**
3. **Model the distribution**
4. **Validate across time**

The end product: a lookup page showing delay probability for a route and time.

## Data

BTS on-time performance records, NOAA hourly weather and a Kaggle 2015 snapshot.

- <https://www.transtats.bts.gov/Fields.asp?gnoyr_VQ=FGJ>
- <https://www.ncei.noaa.gov/data/global-hourly/>
- <https://www.kaggle.com/datasets/usdot/flight-delays>

Data is not stored in this repository. Download it into `data/` (git-ignored) and follow each source's licence and terms.

## Getting started

```bash
git clone <this-repository-url>
cd holdshort-flight-delay-prediction
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
```

Run instructions will be added as the code is written.

**Planned stack:** Python, polars, DuckDB, LightGBM, Streamlit

## Planned layout

```text
data/        raw and processed data (not committed)
notebooks/   exploration
src/         pipeline, training and evaluation code
tests/       unit tests
reports/     figures and written results
```

## Documentation

- [plan.md](plan.md): how the work will be done
- [info.md](info.md): full project description
