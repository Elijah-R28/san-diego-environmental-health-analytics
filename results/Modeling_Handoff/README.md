# MSBA 503 - Environmental Justice Analysis

## Project status

Data engineering and exploratory data analysis are complete.
Formal modeling has not started.

## Dataset

- Master census tracts: 322
- Model-eligible census tracts: 319
- District 8 census tracts: 32
- Council districts represented: 9
- Dependent variable: asthma

## District 8 findings

- Asthma burden rank: 2 of 9
- Mean asthma rate: 49.18
- Other districts mean: 30.62
- Relative difference: 60.61%
- Upper quartile tracts: 18
- Upper decile tracts: 8

## Modeling architecture

Use Model_Feature_Manifest.json for shared predictor specifications.

Use Model_Comparison_Sample_Membership.csv for matched samples.

Use identical geographic validation folds when comparing OLS
and Random Forest models.

## Outstanding requirements

Verify the geographic resolution of the asthma outcome.
Verify indicator definitions and measurement periods.
Verify CDC PLACES estimation methodology.
Construct shared spatial weights and validation folds.

Repeated asthma values must not be assumed to represent
independent underlying outcome measurements.

## Interpretation

This project investigates geographic and ecological associations.
It does not establish individual-level or causal effects.

District summaries are unweighted tract-level statistics,
not official population-weighted district estimates.

## Data preservation

The master dataset has not been modified during EDA.
All candidate predictors and eligible observations remain available.
