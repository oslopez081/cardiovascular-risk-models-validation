# Predictive Performance Validation of Preoperative Risk Models in Cardiovascular Surgery

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/oslopez081/cardiovascular-risk-models-validation/blob/main/notebooks/cardiovascular_risk_models_validation.ipynb)
![Language](https://img.shields.io/badge/Language-R%204.4%2B-276DC3?logo=r)
![Domain](https://img.shields.io/badge/Domain-Clinical%20Biostatistics%20%26%20Cardiovascular%20Anesthesia-c0392b)
![License](https://img.shields.io/badge/License-MIT-green)

## Overview

External validation study evaluating and comparing the **discriminative ability** and **calibration** of three risk stratification models—**EuroSCORE II**, the **Society of Thoracic Surgeons (STS) Score**, and **preoperative APACHE IV**—for predicting 30-day perioperative mortality in a prospective consecutive cohort of **$N = 197$ adult cardiovascular surgery patients**.

Beyond standard ROC curve analysis, this repository illustrates a key clinical biostatistics principle: **why aggregate macro-calibration ($O/E \approx 1.0$) can be misleading when patient-level discrimination ($\text{AUC}$) is near chance under low event rates**.

---

## Key Statistical Findings

Observed 30-day mortality in the cohort was **1.52%** ($n = 3/197$; 95% Wilson CI: 0.52%–4.38%), while composite major morbidity/mortality (stroke, acute kidney injury, surgical re-intervention, deep sternal wound infection, or death) was **10.66%** ($n = 21/197$).

| Risk Model | ROC-AUC (95% DeLong CI) | Expected Deaths ($E$) | Observed Deaths ($O$) | $O/E$ Ratio (95% CI) | Brier Score | Paired DeLong $p$ vs. EuroSCORE II |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **EuroSCORE II** | **0.957** (0.903–1.000) | 7.27 | 3 | **0.413** (0.133–1.280) | 0.0156 | *Reference* |
| **STS Mortality Score** | **0.808** (0.684–0.931) | 3.77 | 3 | **0.796** (0.257–2.469) | 0.0153 | $p = 0.0269^*$ ($\Delta\text{AUC} = 0.149$) |
| **Preop APACHE IV** | **0.562** (0.207–0.916) | 3.20 | 3 | **0.937** (0.302–2.904) | 0.0153 | $p = 0.0166^*$ ($\Delta\text{AUC} = 0.395$) |

### Clinical & Methodological Takeaways

1. **EuroSCORE II excels at individual risk ranking ($\text{AUC} = 0.957$):** Significantly outperformed both preoperative APACHE IV ($p = 0.0166$) and the STS Score ($p = 0.0269$) on paired non-parametric DeLong testing, but systematically overestimated absolute institutional risk ($O/E = 0.413$), indicating a candidate profile for local intercept recalibration.
2. **STS Score offers balanced local calibration ($O/E = 0.796$):** Delivered good individual discrimination ($\text{AUC} = 0.808$) alongside realistic absolute mortality predictions (3.77 expected vs. 3 observed deaths).
3. **Preoperative APACHE IV exhibits a "blind-mass" calibration artifact:** Despite showing the $O/E$ ratio numerically closest to unity (0.937), its patient-level discrimination was barely above chance ($\text{AUC} = 0.562$). Designed for acute ICU physiological derangement, APACHE IV compresses preoperative elective surgical scores around a flat low mean (1.63%), matching total event volume purely by coincidence while failing to identify high-risk patients.
4. **Low event-rate caution ($n = 3$ deaths):** With only three mortality events, traditional 10-bin Hosmer-Lemeshow tests lose statistical power and ROC confidence intervals widen considerably; interpreting $O/E$ ratios alongside Brier scores and composite morbidity endpoints provides a more balanced assessment.

---

## Repository Structure

```text
cardiovascular-risk-models-validation/
├── README.md
├── LICENSE
├── .gitignore
├── notebooks/
│   └── cardiovascular_risk_models_validation.ipynb
├── data/
│   └── README.md                  # Source description (raw clinical CSVs excluded via .gitignore)
└── output/
    ├── figures/                   # Exported 300 DPI PNG and PDF plots (generated on runtime)
    └── tables/                    # Exported Table 1 and summary metrics (XLSX/CSV)
```

---

## Running in Google Colab (R Kernel)

1. Click the **Open in Colab** badge at the top of this README (or upload `notebooks/cardiovascular_risk_models_validation.ipynb` to Google Colab).
2. Verify that the Colab runtime is set to **R** (`Runtime` → `Change runtime type` → `Runtime type: R`).
3. Upload your local de-identified input file (`datos_estudio.csv`) into `data/` or the Colab `/content/` Files panel. *(Institutional patient datasets are excluded from this public repository).*
4. Run all cells (`Runtime` → `Run all`). Publication figures (300 DPI PNG + PDF) and summary tables (XLSX + CSV) are exported automatically to `output/figures/` and `output/tables/`.

---

## License

Released under the **MIT License**. Raw institutional clinical records must not be committed to public version control.
