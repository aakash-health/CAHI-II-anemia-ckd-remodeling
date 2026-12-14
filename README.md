# Context-Aware Hematological Intelligence II: Disease-Mediated Remodeling of Anemia in Chronic Kidney Disease

Analysis code for Paper II of the *Context-Aware Hematological Intelligence* (CAHI) series.

**Notebook:** `rescuing_egfr.ipynb`

## Overview
This notebook examines how anemia prevalence, its predictors, biomarker relationships and mortality differ between adults with preserved kidney function (eGFR ≥ 60 mL/min/1.73 m²) and reduced kidney function (eGFR < 60). The data come from three NHANES cycles (2013–2018).

## Data
- **Source:** NHANES 2013–2014, 2015–2016 and 2017–2018, from the CDC National Center for Health Statistics: https://wwwn.cdc.gov/nchs/nhanes/
- **Mortality:** NCHS public-use Linked Mortality Files, with follow-up through 31 December 2019: https://ftp.cdc.gov/pub/Health_Statistics/NCHS/datalinkage/linked_mortality/
- All data are public and de-identified. The notebook downloads them directly, so no data files are included in this repository.
- **Analytic sample:** 15,995 non-pregnant adults (age ≥ 18 years) with a calculable eGFR.

## Workflow
| Step | Description | Language |
|---|---|---|
| 1 | Scrape and download NHANES XPT files and merge them by `SEQN`. | Python |
| 2 | Exclude participants under 18 and pregnant participants. Compute eGFR with the CKD-EPI 2021 creatinine equation. Writes `NHANES_CKD_GRAPH.csv`. | Python |
| 3 | Estimate survey-weighted anemia prevalence with 95% CIs, stratified by eGFR group, sex, age, race/ethnicity, BMI, diabetes and CRP. | R |
| 4 | Compute survey-weighted Pearson correlation tables for each eGFR stratum and plot heatmaps. | R / Python |
| 5 | Predict anemia from non-hematological biomarkers with logistic regression, random forest, SVM and XGBoost (stratified CV, AUC). | Python |
| 6 | Run SHAP feature-importance analysis on the random forest in each eGFR stratum. | Python |
| 7 | Build biomarker correlation networks (Spearman, \|Δr\| ≥ 0.2), compare edge rewiring between strata, run bootstrap resampling and make a t-SNE projection. | Python |
| 8 | Run Kaplan–Meier and Cox analyses of all-cause mortality by combined anemia and CKD status. | Python |

**Definitions**
- Anemia (WHO): Hb < 13 g/dL in men and < 12 g/dL in women.
- Diabetes: HbA1c ≥ 6.5%.
- Elevated CRP: > 3 mg/L.

## Requirements
- **Python ≥ 3.9:** `pandas`, `numpy`, `requests`, `scikit-learn`, `xgboost`, `shap`, `networkx`, `scipy`, `lifelines`, `matplotlib`, `seaborn`
- **R ≥ 4.2:** `survey`, `dplyr`, `ggplot2`, `corrplot`, `gridExtra`

## Usage
1. The notebook was developed in Google Colab and contains both Python and R cells.
2. Run the Python cells in a Python runtime and the R cells in an R runtime (or through `rpy2`).
3. Run steps 1–2 first. They create `NHANES_CKD_GRAPH.csv`, which every later step reads.

## Outputs
- `NHANES_CKD_GRAPH.csv`
- Results tables: prevalence and correlation
- Figures: prevalence forest plots, correlation heatmaps, SHAP plots, network-rewiring plots, t-SNE projection, Kaplan–Meier curves

## Citation
If you use this code, please cite:
Adhya A, Banerjee N, Chatterjee P. Context-Aware Hematological Intelligence: II. Disease-Mediated Remodeling of Anemia in Chronic Kidney Disease. *ACS Digital Medical Engineering* (submitted).

## Contact
Prathit Chatterjee (corresponding author): prathit.chatterjee@ihub-data.iiit.ac.in
