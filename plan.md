# Plan: Holdshort (Flight Delay Prediction)

## Objective

**Given:** Flight schedule and weather available before departure.

**Produce:** distribution of arrival delay.

## Success criteria

- The targets under Evaluation below are met, or the shortfall is explained.
- A working deliverable: a lookup page showing delay probability for a route and time.
- Another person can reproduce the results from a clean clone.

## Phases

### Phase 0: Setup and data

- Create the environment and pin dependencies.
- Obtain the data from the sources in [info.md](info.md), read the licence terms and record versions.
- Note the known issues before modelling: BTS on-time performance records, NOAA hourly weather and a Kaggle 2015 snapshot.
- Fix the evaluation split and random seeds before training anything.

### Phase 1: Join at scale

Match airports to weather stations and align time zones.

### Phase 2: Time-correct features

Only information available at the prediction time, including inbound aircraft delay where known.

### Phase 3: Model the distribution

Quantile gradient boosting and a delay-bucket classifier.

### Phase 4: Validate across time

Train on earlier years, test on later ones.

### Phase 5: Package and write up

- Build the deliverable: a lookup page showing delay probability for a route and time.
- Add tests for data processing and evaluation code.
- Write up results, failure cases and limitations, and update the README with run instructions.

## Models to compare

Route historical average, logistic regression, quantile LightGBM.

Start with the simplest option and keep each added piece of complexity only if it measurably helps.

## Evaluation

Pinball loss, Brier score for delays over 15 minutes and calibration plots.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Leakage from actual departure times | Fix an explicit prediction horizon |
| Time-zone mistakes in joins | Convert to UTC and unit-test |

## Tools

Python, polars, DuckDB, LightGBM, Streamlit

## Progress

- [ ] Phase 0: Setup and data
- [ ] Phase 1: Join at scale
- [ ] Phase 2: Time-correct features
- [ ] Phase 3: Model the distribution
- [ ] Phase 4: Validate across time
- [ ] Phase 5: Package and write up
