# SparseAH-ROptSub
Reproducible code and materials for sparse additive hazards regression with regularized optimal subsampling for massive survival data.


# Scalable Sparse Additive Hazards Regression via Regularized Optimal Subsampling

This repository contains the reproducibility code for the manuscript  
“Scalable Sparse Additive Hazards Regression for Massive Survival Data via Regularized Optimal Subsampling.”

The project implements a stabilized active-set-oriented optimal subsampling procedure for sparse additive hazards regression. The code reproduces the main simulation studies, supplementary experiments, and the MSK-MET pan-cancer real-data analysis reported in the manuscript.

## Repository Structure

- `main_simulations/`: scripts for the main 200-replication simulation studies, main selection tables, active-coordinate summaries, and main figures.
- `real_data_analysis/`: scripts for preprocessing the public MSK-MET cohort, fitting the full-data sparse additive hazards model, running subsampling comparisons, and generating real-data tables and figures.
- `supplementary_experiments/`: scripts for supplementary weak-signal figures, high-dimensional experiments, and active-coordinate ASE diagnostics.
- `utilities/`: scripts for PDF rendering checks and manuscript quality scans.

## Data

The real-data analysis uses the public MSK-MET pan-cancer cohort available from cBioPortal under study ID `msk_met_2021`.

## Reproducibility

The scripts are organized to regenerate the manuscript tables and figures from fixed random seeds. Long simulation scripts use 200 Monte Carlo replications and may require substantial computation time.
