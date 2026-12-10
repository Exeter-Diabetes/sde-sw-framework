# Implementation in the North East and North Cumbria SDE

## Overview

Implementation of the Diabetes Core Dataset (DIA-Core) is underway in the North East and North Cumbria (NENC) Secure Data Environment (SDE), initially using primary care data from two GP practices: one using EMIS and one using TPP.

The initial work focuses on identifying the diabetes cohort, deriving selected core variables, and refining the codelists and algorithms across the two primary care clinical systems. This will help identify differences in data structure, availability and clinical coding, and support the development of a consistent and reproducible approach to implementing DIA-Core.

Implementation will subsequently be expanded to all 104 GP practices included in the project, alongside linked secondary care data from two acute trusts, where available.

## Initial cohort characteristics

The table below summarises the initial diabetes cohort and its demographic characteristics across the two GP practices.

| Characteristic | Combined GP practice population |
| :--- | ---: |
| Total population, n | 63331 |
| Individuals with diabetes, n | 4738 |
| Individuals with diabetes, % of total population | 7.48% |
| **Demographic characteristics of individuals with diabetes** | |
| Male, % | |
| Female, % | |
| Mean age at reference date or end of available follow-up, years | |

*The population denominator, reference date and handling of missing demographic data will be confirmed alongside the results.*

## Initial data quality assessment

Alongside cohort identification, we plan to undertake a series of initial data quality checks to assess the completeness, validity and consistency of the data supplied by the two GP practices. Checks will be undertaken separately by practice where appropriate, as well as for the combined population.

| Data quality check | Measure | Result |
| :--- | :--- | ---: |
| Patient identifiers | Number of missing patient identifiers | 0 |
| Patient identifiers | Number of duplicate patient identifiers in the patient-level dataset | |
| Cohort consistency | Number of patients appearing in both diabetes and non-diabetes cohorts | 0 |
| Diabetes prevalence | Percentage of the population identified as having diabetes, by practice | A83010 9.97 A85006 5.94|
| Sex | Percentage with missing or unknown sex | ~0% (4)  |
| Age | Percentage with missing or invalid age |0.18% (n = 116) |
| Age | Minimum and maximum age (years) |0-120 (placed cutoff at 115 for datast) |
| Ethnicity | Percentage with missing or unknown ethnicity | 604 |
| Registration dates | Percentage with missing registration start date | ~0% (1) |
| Date consistency | Number of patients with registration end date before registration start date | 0 |
| Clinical data linkage | Percentage of the diabetes cohort with linked clinical observation records | 100% |
| Prescribing data linkage | Percentage of the diabetes cohort with linked prescribing records | |
| HbA1c | Percentage of the diabetes cohort with at least one valid numeric HbA1c measurement | |
| HbA1c | Percentage of HbA1c measurements with missing or implausible values after unit harmonisation | |

Demographic checks will be undertaken in both the diabetes and non-diabetes populations where the relevant variables are available. Checks requiring longitudinal clinical or prescribing data will initially be restricted to the diabetes cohort. The findings will help identify any differences in data availability or recording between practices and inform subsequent derivation of DIA-Core variables.

## Next steps

Findings from the two GP practices will inform refinement of the codelists and algorithms, classification of diabetes type and derivation of the remaining DIA-Core variables. The refined framework will be applied across all 104 GP practices, incorporating linked secondary care data from the two acute trusts where available, and assessing consistency across data sources.
