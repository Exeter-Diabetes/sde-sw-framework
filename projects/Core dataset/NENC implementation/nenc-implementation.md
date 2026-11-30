# Implementation in the North East and North Cumbria SDE

## Overview

Initial implementation of the Diabetes Core Dataset (DIA-Core) is underway in the North East and North Cumbria (NENC) Secure Data Environment (SDE), using primary care data from two GP practices.

The initial phase focuses on Stage 1 of the DIA-Core implementation framework: identification of the diabetes cohort within the underlying primary care population and derivation of selected core demographic variables. This provides a starting point for evaluating the implementation of the framework across different regional SDEs and primary care data sources.

## Initial cohort characteristics

The table below summarises the initial diabetes cohort and its demographic characteristics across the two GP practices.

| Characteristic | Combined GP practice population |
| :--- | ---: |
| Total population, n | |
| Individuals with diabetes, n | |
| Individuals with diabetes, % of total population | |
| **Demographic characteristics of individuals with diabetes** | |
| Male, % | |
| Female, % | |
| Mean age at reference date or end of available follow-up, years | |

*The population denominator, reference date and handling of missing demographic data will be confirmed alongside the results.*

## Initial data quality assessment

Alongside cohort identification, we plan to undertake a series of initial data quality checks to assess the completeness, validity and consistency of the data supplied by the two GP practices. Checks will be undertaken separately by practice where appropriate, as well as for the combined population.

| Data quality check | Measure | Result |
| :--- | :--- | ---: |
| Patient identifiers | Number of missing patient identifiers | |
| Patient identifiers | Number of duplicate patient identifiers in the patient-level dataset | |
| Cohort consistency | Number of patients appearing in both diabetes and non-diabetes cohorts | |
| Diabetes prevalence | Percentage of the population identified as having diabetes, by practice | |
| Sex | Percentage with missing or unknown sex | |
| Age | Percentage with missing or invalid age | |
| Age | Minimum and maximum age (years) | |
| Ethnicity | Percentage with missing or unknown ethnicity | |
| Registration dates | Percentage with missing registration start date | |
| Date consistency | Number of patients with registration end date before registration start date | |
| Clinical data linkage | Percentage of the diabetes cohort with linked clinical observation records | |
| Prescribing data linkage | Percentage of the diabetes cohort with linked prescribing records | |
| HbA1c | Percentage of the diabetes cohort with at least one valid numeric HbA1c measurement | |
| HbA1c | Percentage of HbA1c measurements with missing or implausible values after unit harmonisation | |

Demographic checks will be undertaken in both the diabetes and non-diabetes populations where the relevant variables are available. Checks requiring longitudinal clinical or prescribing data will initially be restricted to the diabetes cohort. The findings will help identify any differences in data availability or recording between practices and inform subsequent derivation of DIA-Core variables.

## Next steps

Subsequent work will focus on classification of diabetes type, derivation of the remaining DIA-Core variables, and assessment of data availability and consistency across SDEs. Findings from the initial implementation will inform further refinement of the framework and its application to wider populations.
