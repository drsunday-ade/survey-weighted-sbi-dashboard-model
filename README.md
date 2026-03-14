# survey-weighted-sbi-dashboard-model
Survey-weighted risk stratification of short preceding birth interval (&lt;24 months) in Nigeria using NDHS 2024 birth-recode data. Includes design-based logistic modelling, bootstrap internal validation, calibration, risk-tier profiling, and dashboard-ready outputs for postpartum family-planning targeting.
# NDHS 2024 Short Birth Interval: Survey-Weighted Risk Stratification in Nigeria

This repository contains the analytic pipeline, fitted models, tables, figures, and supporting data objects for a survey-weighted risk stratification study of **short preceding birth interval (SBI; <24 months)** using the **2024 Nigeria Demographic and Health Survey (NDHS)** birth recode data.

The study applies a **design-based modelling framework** using survey-weighted logistic regression, calibration profiling, and internal validation to generate **programme-ready risk tiers** for postpartum family-planning targeting and reproductive health decision support.

## Study objective

To develop and internally validate a **survey-weighted, dashboard-ready risk model** for short preceding birth interval among non-first births in Nigeria, and to evaluate whether **postpartum physiology** and **fertility-intention** indicators improve discrimination beyond sociodemographic predictors alone.

## Methods at a glance

- Cross-sectional analysis of **NDHS 2024 birth recode microdata**
- Outcome: **short preceding birth interval (<24 months)**
- Base model: sociodemographic predictors
- Extended model: sociodemographic + postpartum physiology + fertility-intention predictors
- Internal validation: **PSU-within-stratum bootstrap**
- Performance assessment: **survey-weighted AUC, calibration deciles, risk-tier stratification**
- Outputs: publication-ready tables, figures, scored analytic datasets, and fitted model objects

## Repository structure

```text
data/
  analytic_h10.rds
  scored_h10.rds
  codebook_h10.csv
  value_labels_h10.csv

models/
  model_base.rds
  model_ext.rds
  perf_metrics.csv

figures/
  F1_SBI_by_zone.png
  F2_ROC_base_vs_extended.png
  F3_Calibration_deciles.png
  F4_Forest_OR_top_terms.png
  F5_Heatmap_zone_by_tier.png

tables/
  T1_cohort_summary.csv/.html
  T2_baseline_by_outcome.csv/.html
  T3_model_ext_OR.csv/.html
  T4_risk_tiers.csv/.html
  T5_region_by_tier.csv/.html
Data source

The analysis is based on the 2024 Nigeria Demographic and Health Survey (NDHS). Users must comply with all DHS/ICF data access, attribution, and use requirements. Raw restricted data are not redistributed here unless permitted by the data provider.

How to cite

Recommended citation

Adetunji SA, Balogun T, Bottoman M. NDHS 2024 short birth interval: survey-weighted risk stratification in Nigeria [GitHub repository]. 2026. Available from: https://github.com/<username>/ndhs2024-sbi-survey-weighted-risk-model

BibTeX

@misc{adetunji2026ndhs_sbi,
  author       = {Adetunji, Sunday A. and Balogun, Tomiisin and Bottoman, Madalitso},
  title        = {NDHS 2024 Short Birth Interval: Survey-Weighted Risk Stratification in Nigeria},
  year         = {2026},
  publisher    = {GitHub},
  howpublished = {\url{https://github.com/<username>/ndhs2024-sbi-survey-weighted-risk-model}}
}
Authors

Sunday A. Adetunji, MD, MPH
College of Health, Obafemi Awolowo University, Nigeria
College of Health, Oregon State University, USA
Corresponding author: adetunjs@oregonstate.edu

ORCID: 0000-0001-9321-9957

Tomiisin Balogun
Joseph Ayo Babalola University, Nigeria
Corresponding author: tomiisin.balogun@gmail.com

Madalitso Bottoman, BSc
Department of Public Health, Shareworld University, Malawi
Corresponding author: madalistobottoman@gmail.com

Author contributions

Sunday A. Adetunji: Conceptualization, Data Curation, Formal Analysis, Investigation, Methodology, Project Administration, Resources, Software, Supervision, Validation, Visualization, Writing – Original Draft Preparation, Writing – Review & Editing.

Tomiisin Balogun: Investigation, Validation, Visualization, Writing – Review & Editing.

Madalitso Bottoman: Investigation, Validation, Visualization, Writing – Review & Editing.

Correspondence

For scientific correspondence, collaboration, or reproducibility questions, contact: Sunday A. Adetunji at adetunjs@oregonstate.edu
.
