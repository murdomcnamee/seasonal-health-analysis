# Data notes

## Public data

`data/aggregate_results.csv` contains the aggregate estimated marginal means, standard errors and confidence intervals used in the figures. The physical activity, VO₂peak and MAP values are transcribed from Table 2 of the submitted honours project. The plasma nitrite estimates come from an additional mixed model analysis of the private participant level dataset.

`data/key_comparisons.csv` contains the statistical comparisons referenced in the public summary and figure captions. The VO₂peak and MAP p values come from the Holm adjusted pairwise comparisons reported in Table 3 of the submitted honours project. The plasma nitrite overall and pairwise p values come from the additional analysis described below.

## Model specification

Linear mixed models were used with season as the factor of interest. Age, sex, BMI, sleep quality and sleep duration were included as covariates, with participant ID as a random intercept. Pairwise comparisons between seasons were adjusted using the Holm correction.

The additional plasma nitrite model used 55 complete observations from 21 participants. Continuous covariates were mean centred. Adjusted seasonal means were calculated at the centred covariate values and marginalised equally over the two sex levels. The overall seasonal p value is from a joint Wald test of the three season coefficients. Pairwise seasonal contrasts use Wald tests followed by Holm adjustment across the six season pairs.

## Season coding

- `U` = Summer
- `A` = Autumn
- `W` = Winter
- `S` = Spring

## Privacy

Participant level data are not included in the public repository. The figures use aggregate model estimates and standard errors.

The private source file contains participant level repeated measures data and should not be committed to the public repository. The `.gitignore` file excludes `data/health_data.csv` and common participant level filename patterns.

## Reproducibility

The public repository reproduces the figures and exposes the model specification without releasing participant level data. Full model refitting requires the private source dataset. The notebook therefore runs in public mode by default and only executes the private data model fitting section when `RUN_PRIVATE_REANALYSIS` is changed to `True` and `data/health_data.csv` is present.
