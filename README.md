# Seasonal Health Analysis

Analysis of seasonal variation in physical activity, cardiorespiratory fitness and blood pressure using repeated measures data and linear mixed models.

## Project overview

This project is a secondary analysis of longitudinal data collected from 27 healthy office workers in Edinburgh across summer, autumn, winter and spring. It examines whether physical activity, VO₂peak and mean arterial pressure vary by season, and explores whether plasma nitrite may contribute to the seasonal patterns observed in VO₂peak and blood pressure.

## Analysis

Linear mixed models were used with season as the factor of interest. Age, sex, BMI, sleep quality and sleep duration were included as covariates, with participant ID as a random intercept. Pairwise comparisons between seasons were adjusted using the Holm correction.

Participant level data are not included in the public repository. The figures use aggregate model estimates and standard errors.

## Key results

- An additional mixed model analysis found that plasma nitrite varied by season after adjustment for age, sex, BMI, sleep quality and sleep duration (overall p < .001). Winter and spring were lower than summer after Holm adjustment.
- No statistically significant seasonal differences were found for physical activity or sedentary time.
- VO₂peak was lower in winter than summer (p = .033) and lower in spring than summer (p = .001) in the full sample.
- Mean arterial pressure was higher in autumn than summer (p = .015) and higher in winter than summer (p = .004) in the full sample.
- For mean arterial pressure, the summer to winter difference remained statistically significant in both the nitrite adjusted model (p = .038) and the nitrite data subset without nitrite as a covariate (p = .022), so these analyses did not provide evidence that nitrite explained the seasonal increase.
- For VO₂peak, no seasonal pairwise comparison was statistically significant in either the nitrite adjusted model or the nitrite data subset without nitrite as a covariate.

## Repository contents

- `Seasonal_Health_Analysis.ipynb` — notebook containing the analysis workflow, model specification and figures.
- `Seasonal_Health_Analysis.html` — standalone browser version of the analysis.
- `data/aggregate_results.csv` — aggregate estimated marginal means, standard errors and confidence intervals used in the figures.
- `data/key_comparisons.csv` — the key p values and contrasts referenced in the written results and figure captions.
- `DATA_NOTES.md` — data provenance, privacy and reproducibility notes.
- `requirements.txt` — Python packages required to run the notebook.

## Running the notebook

Install the packages in `requirements.txt`, then open `Seasonal_Health_Analysis.ipynb` in Jupyter.

The public repository runs from the aggregate results supplied in `data/`. The participant level source dataset is intentionally excluded. If the private source dataset is available locally, place it at `data/health_data.csv` and set `RUN_PRIVATE_REANALYSIS = True` in the notebook to refit the mixed models.
