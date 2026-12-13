# San Diego Environmental Health Analytics

## Environmental Health Disparities and Strategic Resource Allocation

**MSBA 503 | Academic Consulting Project | December 2026**

An integrated spatial, statistical, and machine learning assessment of San Diego City Council District 8.

## Project Overview

This project investigates environmental and socioeconomic disparities associated with asthma-related emergency department utilization across all nine San Diego City Council districts.

## Analytical Scope

| Metric | Value |
|---|---:|
| Retained census tracts | 322 |
| Model-eligible census tracts | 319 |
| District 8 census tracts | 32 |
| Council districts analyzed | 9 |
| Verified internal findings | 61 |

## Data Sources

- California OEHHA CalEnviroScreen 5.0
- CDC PLACES 2025 Release
- San Diego City Council District geographic boundaries
- Government policy and funding research

## Analytical Methodology

- Data engineering and geographic integration
- Exploratory data analysis
- Spatial hotspot analysis
- K-means socioeconomic peer clustering
- Ordinary least squares regression
- Spatially grouped cross-validation
- Random forest and SHAP interpretation
- Feature ablation and sensitivity analysis
- Spatial autoregressive and spatial error modeling
- Policy evidence synthesis

## Principal Findings

- District 8 ranked second in mean tract-level asthma ED rates.
- District 8 asthma ED burden was 60.6% higher than other included city tracts.
- District 8 exhibited higher mean values for 11 of 14 environmental indicators.
- All 18 significant PM2.5 hotspots identified in the study were located in District 8.
- Socioeconomic vulnerability was a consistent analytical signal.
- Environmental coefficients were sensitive to spatial adjustment.
- Spatial validation revealed limitations in geographic predictive generalization.

## Strategic Recommendations

1. Healthy Homes and Exposure Reduction
2. Integrated Asthma Prevention and Care
3. Community Health Worker and Navigation Network
4. Structural Emissions Mitigation
5. Environmental Health Monitoring and Evaluation

The proposed initiative includes an illustrative $1 million, 24-month pilot.

## Repository Structure

| Directory | Description |
|---|---|
| notebooks | Analytical Jupyter notebooks |
| data | Cleaned data and geographic boundaries |
| figures | Analytical visualizations |
| results | Statistical outputs and evidence registers |
| reports | Internal report and stakeholder brief |
| presentations | Available presentation materials |

## Technology Stack

Python, pandas, NumPy, GeoPandas, SciPy, scikit-learn, statsmodels, SHAP, PySAL, Matplotlib, and Jupyter.

## Installation

Install dependencies using `pip install -r requirements.txt`.

## Reproducibility and Limitations

- Some notebooks retain original local paths and require adjustments.
- Raw source datasets and serialized models are excluded.
- The original data engineering notebook was unavailable.
- The policy synthesis notebook was recovered from session history.
- Dependencies represent selected installed versions, not a tested lockfile.
- District comparisons use unweighted tract-level means.
- The asthma ED outcome incorporates geographic modeling and smoothing.
- Observational associations do not establish causation.
- Proposed budgets and KPIs are hypothetical planning assumptions.
- External policy references require final independent verification.

## Acknowledgments

Collaborative MSBA 503 academic consulting project using public government datasets.

This project is an academic simulation, not an officially commissioned City of San Diego report.
