# Penalised Regression for Collinear Predictors

Comparison of ordinary and regularised regression methods for predicting species richness
from strongly collinear bioclimatic variables.

## Overview

Six WorldClim bioclimatic predictors are used to model a standardised biodiversity
(species-richness) index across 120 locations. Three of the predictors — annual mean
temperature and two temperature extremes — are almost perfectly collinear, which inflates
the variance of ordinary least-squares estimates. This project examines how
dimension-reduction and shrinkage methods handle that collinearity, and which predicts
best on held-out data.

## Data

`dataset_WorldClim.csv` — 120 locations, six bioclimatic predictors (bio1, bio4, bio5,
bio6, bio12, bio15) and a standardised richness response. Derived from the publicly
available WorldClim bioclimatic variables.

## Methods

- Diagnostics for multicollinearity: correlation structure and variance inflation factors
  (VIF up to ~19 for the temperature block).
- Model selection on the full linear model: stepwise AIC, best-subset by adjusted R² and
  Mallows' Cp, and a nested F-test of the reduced versus full model.
- A train/test comparison of five approaches — OLS, principal-component regression (PCR),
  partial least squares (PLS), ridge, and LASSO — with the number of components or the
  penalty chosen by 10-fold cross-validation.

## Key results

Ridge regression gave the **lowest test error (MSE 85.3)**, clearly beating OLS (92.9) and
the other methods (91–91.3). It outperformed by distributing shrinkage across the
correlated temperature block rather than forcing the signal onto a single variable, as
subset selection and LASSO do. Precipitation (bio12) was the dominant predictor throughout.

## Repository contents

- `analysis.Rmd` — full analysis source
- `dataset_WorldClim.csv` — data
- `report.pdf` — rendered report
- `README.md`

## Running the analysis

Requires R with `glmnet`, `pls`, `car`, `leaps`, and `GGally`. Place the CSV in the working
directory and knit `analysis.Rmd`.

## Notes

Developed during my MSc in Bioinformatics and Biostatistics. This repository centres on the
penalised-regression comparison; the source also contains related multiple-regression and
logistic-regression exercises from the same assignment. Code comments are in Spanish.
