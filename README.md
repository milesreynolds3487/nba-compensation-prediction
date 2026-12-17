# nba-compensation-prediction
Predicting NBA player market compensation using R, tidymodels, and regression pipelines.

# Predictive Modeling of NBA Athlete Compensation

An end-to-end machine learning and regression analysis in R forecasting NBA player compensation based on multi-metric box score performance.

## Project Overview
- **Objective**: Identify key performance drivers of NBA athlete salary allocations and evaluate predictive accuracy across multiple machine learning architectures.
- **Data Scope**: Box-score metrics and contract records spanning 50+ athletic and statistical variables.
- **Key Challenge**: Resolving high multicollinearity among traditional and advanced box-score metrics.

## Methodology & Tools
- **Environment**: R (`tidymodels`, `tidyverse`, `ggplot2`)
- **Workflow**: Exploratory data analysis, feature selection/engineering, 5-fold cross-validation.
- **Models Benchmarked**: 
  - Regularized Regression (Lasso / Elastic Net)
  - Decision Trees
  - Random Forest

## Key Insights
- **Scoring leads compensation, but isn't the whole story:** Points per game showed the strongest correlation with salary (r = 0.73), ahead of assists (0.59), rebounds (0.50), and defensive stocks (0.49). Minutes played (0.64 with salary) was excluded from modeling due to heavy multicollinearity with scoring (0.87).
- **Nonlinear modeling outperformed linear baselines:** A tuned Decision Tree (`tree_depth = 3`, `min_n = 11`) achieved the lowest 5-fold cross-validated RMSE (~$6.81M), beating Random Forest (~$7.15M), Lasso (~$7.29M), and Linear Regression (~$7.29M).
- **Box score stats alone hit a ceiling:** Evaluated on the held-out test set, the finalized Decision Tree produced an RMSE of ~$8.07M (R² = 0.411), consistently underpredicting top earners—showing that factors like age, draft position, injury history, and contract timing drive a large share of NBA pay.

## Deliverables & Source Files
- `Project HTML.html`: Complete interactive technical report with data visualizations and diagnostic outputs.
- `Project Rmd.Rmd`: Reproducible R Markdown analysis pipeline.
