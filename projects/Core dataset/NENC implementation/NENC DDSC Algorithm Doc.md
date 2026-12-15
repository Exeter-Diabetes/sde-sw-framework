# DDSC diabetes classification pipeline

## Role in this project

The BHF Data Science Centre (BHF DSC) Diabetes Phenotyping Algorithm uses
primary-care diabetes codes, HbA1c results, and diabetes medication history to
classify people as Type 1, Type 2, other diabetes, diabetes not otherwise
specified (NOS), or unlikely to have diabetes. In this project, the DDSC
algorithm is the reference method for deriving and documenting diabetes
classification from the Axym data. Its rules and codelists should be adapted
and validated against the fields available here; the current source tables do
not provide every input used by the published algorithm.

## Source tables

All source tables are in database `Axym`, schema `axym`.

| Table | Role in the pipeline |
|---|---|
| `DiabetesPatient` | Defines the supplied diabetes cohort and provides patient, practice, age, and month-of-birth details. |
| `DiabetesObservation` | Provides dated SNOMED-coded clinical events, including potential diabetes diagnoses and HbA1c results. |
| `DiabetesMedication` | Provides dated medication issues used to identify insulin and other antidiabetic treatment. |
| `DiabetesDerived` | Provides derived patient attributes such as ethnicity; not a primary DDSC classification signal. |
| `WorkingArea.DiabetesCodes` | Project codelist of diabetes SNOMED codes, used to identify relevant diagnosis observations. |

`NHSNUMBER` links a person’s records across the diabetes tables.

## Proposed shared intermediate tables

Implementation of the DDSC algorithm for the NENC Core Diabetes Dataset makes use of a number of intermediate tables to store data,
Assist with troubleshooting, and allow individual steps of the process to be easily repeatable  

| Table | Role |
|---|---|
| `WorkingArea.DDSC_Run` | One row per execution: run ID, extract date, algorithm/codelist version, status, and useful row counts. |
| `WorkingArea.DDSC_DiabetesCodes` | Matched diagnosis-code events per person, after code-list matching and date cleaning. |
| `WorkingArea.DDSC_HbA1c` | HbA1c observations with normalized units, high-value flags, and consecutive-reading features. |
| `WorkingArea.DDSC_Medications` | Medication events mapped to insulin, metformin, and other antidiabetic groups. |
| `WorkingArea.DDSC_Features` | One row per person containing the summarized diagnosis, HbA1c, medication, and date features required by the decision tree. |
| `WorkingArea.DDSC_Classification` | Decision-step results and final class for each person, linked to the run. |

Each stage should be reproducible from its source tables and prior stage. Keep
the decision features and step outputs so collaborators can review how a final
classification was reached. Restrict access to the shared schema according to
the SDE's data-access rules.
