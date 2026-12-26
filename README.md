# TNBC Biomarker Discovery

Multi-cohort computational pipeline for identification and validation of a prognostic gene signature in Triple-Negative Breast Cancer (TNBC).

## Overview
- Discovery cohorts: TCGA-BRCA (TNBC subset) + METABRIC (TNBC subset) → 436 patients, 186 OS events
- External validation: GSE58812 (OS), GSE21653 (DFS)
- Methods: differential expression, pathway enrichment, univariate & multivariate Cox, risk-score construction, Kaplan–Meier, C-index, time-dependent ROC

## Key results
- 8-gene prognostic signature
- Discovery C-index ≈ 0.68; highly significant KM separation
- External OS (GSE58812): directional trend (log-rank p ≈ 0.097)
- External DFS (GSE21653): not significant

## Repository structure
- `notebooks/` — analysis notebooks
- `results/` — DEG tables, signature genes, risk scores
- `figures/` — volcano, enrichment, KM, ROC plots
- `requirements.txt` — Python dependencies

## How to reproduce
1. Create conda/pip environment from `requirements.txt`
2. Place public data (TCGA/METABRIC/GEO) under `data/raw/` (not included)
3. Run notebooks in order

## Note
Raw expression matrices are not included due to size; they are available from UCSC Xena, cBioPortal and GEO.
