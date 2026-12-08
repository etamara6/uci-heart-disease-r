# UCI Heart Disease Dataset — Exploratory Data Analysis

An exploratory data analysis (EDA) of the **UCI Heart Disease Dataset** using R, the `tidyverse` ecosystem, and Quarto. This project investigates clinical, physiological, and demographic factors associated with cardiovascular disease across 920 patient records collected from four hospital sites in the United States, Hungary, and Switzerland.

## Research Questions

1. **Blood Pressure & Cholesterol:** How do ACC/AHA blood pressure categories relate to serum cholesterol levels and age distribution across the patient cohort[cite: 1]?
2. **Exercise-Test Biomarkers:** Which exercise-test metrics (maximum heart rate, ST depression) best distinguish patients with heart disease from healthy individuals across age groups[cite: 1]?
3. **Chest Pain Profiles:** Which chest pain type carries the highest disease burden, and how does exercise-induced angina vary across categories[cite: 1]?
4. **Regional Comparison:** How do the four clinical sites differ in patient volume and exercise-test profiles[cite: 1]?

## Dataset Overview

The dataset (`heart_disease_uci.csv`) contains **920 observations** and **16 variables**[cite: 1]:

| Variable | Type | Unit | Description |
| :--- | :--- | :--- | :--- |
| `id` | numeric | — | Unique patient identifier[cite: 1] |
| `age` | numeric | years | Patient age at time of examination[cite: 1] |
| `sex` | character | — | Biological sex (`Male` / `Female`)[cite: 1] |
| `dataset` | character | — | Clinical site (`Cleveland`, `Hungary`, `Switzerland`, `VA Long Beach`)[cite: 1] |
| `cp` | character | — | Chest pain type (`typical angina`, `atypical angina`, `non-anginal`, `asymptomatic`)[cite: 1] |
| `trestbps` | numeric | mm Hg | Resting blood pressure on admission[cite: 1] |
| `chol` | numeric | mg/dl | Serum cholesterol[cite: 1] |
| `fbs` | logical | — | Fasting blood sugar > 120 mg/dl (`TRUE` / `FALSE`)[cite: 1] |
| `restecg` | character | — | Resting ECG result (`normal`, `ST-T wave abnormality`, `lv hypertrophy`)[cite: 1] |
| `thalch` | numeric | bpm | Maximum heart rate achieved during exercise test[cite: 1] |
| `exang` | logical | — | Exercise-induced angina (`TRUE` / `FALSE`)[cite: 1] |
| `oldpeak` | numeric | mm | ST depression induced by exercise relative to rest[cite: 1] |
| `slope` | character | — | Slope of the peak exercise ST segment[cite: 1] |
| `ca` | numeric | vessels (0–3) | Number of major vessels colored by fluoroscopy[cite: 1] |
| `thal` | character | — | Thalassemia result (`normal`, `fixed defect`, `reversable defect`)[cite: 1] |
| `num` | numeric | 0–4 | Heart disease severity (`0` = no disease; `1–4` = increasing severity)[cite: 1] |

## Key Findings

* **Cohort Prevalence:** 55.3% of patients (509 of 920) have a positive heart disease diagnosis (`num > 0`), reflecting a specialist cardiology referral population[cite: 1].
* **Exercise Biomarkers Outperform Resting Metrics:** Across every age group, patients with heart disease consistently achieve a lower mean maximum heart rate (`thalch`) and exhibit higher ST depression (`oldpeak`) than healthy patients, whereas resting blood pressure and cholesterol show smaller, less consistent differences[cite: 1].
* **Silent Ischaemia:** Asymptomatic patients represent the largest share of confirmed disease cases (392 cases) and show the highest rate of exercise-induced angina (67%), highlighting how cardiovascular disease frequently manifests under physical stress even without resting chest pain[cite: 1].
* **Hypertension & Age:** Most patients fall into Stage 1 or Stage 2 Hypertension (ACC/AHA 2017 thresholds), with median age and mean cholesterol rising steadily across higher blood pressure categories[cite: 1].

## Repository Structure

```text
├── heart_disease_uci.csv   # Raw UCI Heart Disease dataset (920 rows × 16 columns)
├── index.qmd               # Quarto source document with R / tidyverse analysis
├── index.html              # Rendered Quarto HTML report
└── README.md               # Project documentation
