# Drinking Water Violations Analysis

Exploratory analysis of nine Pennsylvania water systems across six counties. Source attribution in the original repository: Pennsylvania DEP Safe Drinking Water Program, January 2026 snapshot; not independently verified.

Methods: schema and range checks, normalized violation-quarter indices, Kruskal–Wallis, Spearman correlation, illustrative negative-binomial GLM with population offset, and county aggregation. The original leaky classifier was removed; the notebook explains why a future-outcome dataset is needed.

![County comparison](outputs/county_rates.png)

Run `Dwv.ipynb` from this directory after installing `requirements.txt`. Results are descriptive and do not measure individual exposure or establish causation.
