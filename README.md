# NHS Chronic Disease Risk Prediction

> Explainable AI for CVD and diabetes risk using NHS open datasets.

## Problem Statement
Early identification of high-risk patients enables preventive 
intervention and reduces acute care burden. This model delivers 
explainable, fair, and auditable predictions for NHS stakeholders.

## Tech Stack
Python · LightGBM · SHAP · Azure ML · Pandas · Scikit-learn · Power BI

## Pipeline
1. NHS open datasets ingested and cleaned
2. Feature engineering + temporal validation (leakage-safe splits)
3. LightGBM classifier trained for CVD and diabetes risk
4. SHAP explainability for clinical interpretability
5. Fairness evaluation across demographic groups

## Results
- AUC > 0.82 with temporal validation
- SHAP explainability for clinical trust
- Fairness evaluated across age, gender, ethnicity groups
- Aligned with NHS AI ethics framework and ICO guidance

## Data Source
NHS Digital open datasets — publicly available at:
https://digital.nhs.uk/data-and-information

## Status
Portfolio project | GDPR-aware | NHS-aligned ethical AI design
