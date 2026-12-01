---
title: "Stage 2: Derivation of core variables"
---

# Stage 2: Derivation of the remaining DIA-Core variables

## Overview

Following [Stage 1: Diabetes cohort ascertainment and classification](diabetes_cohort.md), the second stage of implementing the Diabetes Core Dataset (DIA-Core) involves deriving the remaining core dataset variables for individuals with diabetes.

We recommend retaining all available instances of each variable, where applicable, to maximise flexibility for downstream research. For example, the dataset should retain all cleaned BMI measurements, medication prescriptions and cardiovascular disease events, rather than only the most recent record.

See the [standardised input data requirements](data_requirements.md) for further information on the input tables, variables and coding systems required.

&nbsp;

## 1. Demographics

| Variable | Codelists and implementation guidance |
|---|---|
| Date of birth | [Date of birth](../../code_lists/sociodemographics/date%20of%20birth/index.md) |
| Sex | Recorded sex from patient demographics |
| Ethnicity | [Ethnicity](../../code_lists/sociodemographics/ethnicity/index.md) |
| Date of death | Preferentially derived from national mortality registration data where available |

Output: one row per patient containing demographic information.

Quality assurance: distribution of age, sex and ethnicity, including missingness, and number of recorded deaths.

&nbsp;

## 2. Diabetes features

Date and age at diabetes diagnosis and diabetes type are derived as part of [Stage 1](diabetes_cohort.md).

Information on diabetes remission should also be retained, where available, following the [diabetes phenotype guidance](../../code_lists/conditions/diabetes/index.md).

&nbsp;

## General principles for cleaning clinical measurements and biomarkers

- Standardise measurement units before applying plausibility thresholds.
- Where recorded units are unavailable, use codelist-specific unit information or documented, measurement-specific rules to infer units where possible.
- Measurements with units that cannot be reliably established should be flagged and excluded from cleaned measurement values where appropriate.
- Apply age-appropriate plausibility thresholds, particularly when processing data from children and adolescents.
- Retain original measurement values, units and clinical codes where possible to support quality assurance and reproducibility.
- Document unit conversions, assumptions and any adaptations to the recommended cleaning rules.

&nbsp;

## 3. Clinical measurements

| Variable | Codelists and implementation guidance |
|---|---|
| BMI | [BMI](../../code_lists/investigations/BMI/index.md) |
| Weight | [Weight](../../code_lists/investigations/Weight/index.md) |
| Height | [Height](../../code_lists/investigations/Height/index.md) |
| Systolic and diastolic blood pressure | [Blood pressure](../../code_lists/investigations/Blood%20pressure/index.md) |

Output: longitudinal tables containing patient identifier, measurement date, cleaned measurement value and standardised unit.

Quality assurance: distributions of measurement values and dates, number and percentage of patients with measurements, and frequency of measurements per patient.

&nbsp;

## 4. Biomarkers

| Variable | Codelists and implementation guidance |
|---|---|
| HbA1c | [HbA1c](../../code_lists/investigations/HbA1c/index.md) |
| Total cholesterol | [Total cholesterol](../../code_lists/investigations/Total%20cholesterol/index.md) |
| HDL cholesterol | [HDL](../../code_lists/investigations/HDL/index.md) |
| Triglycerides | [Triglycerides](../../code_lists/investigations/Triglycerides/index.md) |
| Alanine aminotransferase (ALT) | [ALT](../../code_lists/investigations/ALT/index.md) |
| Estimated glomerular filtration rate (eGFR) | [eGFR and serum creatinine](../../code_lists/investigations/eGFR/index.md) |
| Urine albumin/creatinine ratio (ACR) | [ACR, urine albumin and urine creatinine](../../code_lists/investigations/ACR/index.md) |

Output: longitudinal tables containing patient identifier, measurement date, cleaned measurement value and standardised unit.

Quality assurance: distributions of measurement values and dates, number and percentage of patients with measurements, and frequency of measurements per patient.

Cleaned HbA1c measurements derived during Stage 1 can be reused.

&nbsp;

## 5. Diabetes complications

| Variable | Codelists and implementation guidance |
|---|---|
| Retinopathy | [Retinopathy](../../code_lists/conditions/retinopathy/index.md) |
| Foot complications | [Foot complications](../../code_lists/conditions/foot%20complications/index.md) |
| Lower limb amputation | [Lower limb amputation](../../code_lists/conditions/foot%20complications/index.md#lower-limb-amputation) |
| Cardiovascular disease, including hypertension and heart failure | [Cardiovascular disease](../../code_lists/conditions/cardiovascular%20disease/index.md) |
| Chronic kidney disease, dialysis and kidney transplantation | [Chronic kidney disease](../../code_lists/conditions/chronic%20kidney%20disease/index.md) |
| Diabetic ketoacidosis (DKA) and hyperosmolar hyperglycaemic state (HHS) | [DKA and HHS](../../code_lists/conditions/hyperglycaemic%20crisis/index.md) |

Where available, primary care records should be supplemented with linked secondary care and mortality data. Recorded disease history should be distinguished from acute clinical events where possible.

We recommend building on existing phenotyping resources developed by the BHF Data Science Centre, including:

- SCORE-CVD algorithms for identifying acute myocardial infarction and stroke events.
- Heart Failure Phenotype Benchmarking resources for identifying heart failure.
- Kidney Data Science Catalyst algorithm for identifying and staging chronic kidney disease.

Further information, including codelists, implementation code and guidance on applying these algorithms within DIA-Core, is provided on the cardiovascular disease and chronic kidney disease pages.

Output: longitudinal tables containing patient identifier, event date, complication type, subtype or severity (where applicable), and source of the clinical record.

Quality assurance: number and percentage of patients with each complication, distribution of event dates, frequency of recorded events per patient, and distribution of complication subtypes and severity.

&nbsp;

## 6. Lifestyle

| Variable | Codelists and implementation guidance |
|---|---|
| Alcohol status | [Alcohol status](../../code_lists/sociodemographics/alcohol%20status/index.md) |
| Smoking status | [Smoking status](../../code_lists/sociodemographics/smoking%20status/index.md) |

Output: longitudinal tables containing patient identifier, observation date and recorded lifestyle category.

Quality assurance: distribution of lifestyle categories, number and percentage of patients with recorded information, and frequency of records per patient.

&nbsp;

## 7. Medication and device prescriptions

| Variable | Codelists and implementation guidance |
|---|---|
| Diabetes glucose-lowering medications | [Diabetes medications](../../code_lists/medications/diabetes%20medications/index.md) |
| Continuous glucose monitoring devices | [CGM](../../code_lists/medications/CGM/index.md) |
| Lipid lowering medications | [Lipid lowering medications](../../code_lists/medications/lipid%20lowering%20medications/index.md) |
| Blood pressure lowering medications | [Blood pressure lowering medications](../../code_lists/medications/blood%20pressure%20lowering%20medications/index.md) |
| Antiplatelet therapy | [Antiplatelet medications](../../code_lists/medications/antiplatelet%20medications/index.md) |

Output: longitudinal tables containing patient identifier, prescription date, medication class, drug substance or device category, and available prescription quantity and dose information.

Quality assurance: distribution of prescription dates, number and percentage of patients prescribed each medication class, and frequency of prescriptions per patient.

Cleaned glucose-lowering medication prescription tables derived during Stage 1 can be reused.

&nbsp;

## Quality assurance

For continuous variables and dates, we recommend reporting the minimum, 25th percentile, median, 75th percentile, maximum and mode, where appropriate.

For categorical variables, we recommend reporting counts, percentages and missingness.

Data availability and completeness should be assessed for each core dataset variable, with any limitations in data coverage or adaptations to the recommended implementation documented.

&nbsp;

## Final dataset

The final Diabetes Core Dataset comprises:

- A patient-level diabetes cohort containing demographics and diabetes features.
- Longitudinal clinical measurement and biomarker tables.
- Longitudinal diabetes complication tables.
- Longitudinal lifestyle information.
- Longitudinal medication and device prescription tables.

All tables should be linkable using a consistent pseudonymous patient identifier.

The physical structure of the dataset may vary between SDEs, but variable definitions, coding systems and derivation rules should be consistent wherever possible.
