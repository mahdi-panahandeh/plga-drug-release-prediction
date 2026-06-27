# 💊 ML Prediction of Drug Release from PLGA Nanoparticles

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org)
[![XGBoost](https://img.shields.io/badge/XGBoost-2.0+-orange.svg)](https://xgboost.readthedocs.io)
[![RDKit](https://img.shields.io/badge/RDKit-2023.9+-green.svg)](https://www.rdkit.org)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## Overview

Predicting drug release profiles from poly(lactic-co-glycolic acid) (PLGA) nanoparticles is critical for rational drug delivery system design, yet experimental characterization is time-consuming and resource-intensive. This project develops and compares machine learning models to predict cumulative drug release from PLGA nanoparticles using a publicly available dataset of 4,913 release measurements across 321 unique formulations encompassing 65 small molecule drugs.

---

## 🏆 Key Results

| Model | Features | Test R² | MAE |
|-------|----------|---------|-----|
| Pre-synthesis | 8 (drug properties + formulation) | 0.703 | 0.132 |
| RDKit + Critical | 37 (molecular descriptors + formulation) | 0.730 | 0.126 |
| Full Model | 11 (pre-synthesis + post-synthesis) | **0.743** | **0.124** |

### Uncertainty Quantification Results

| Confidence Group | Count | MAE |
|-----------------|-------|-----|
| High confidence (uncertainty < 0.1) | 494 | **0.071** |
| Low confidence (uncertainty > 0.2) | 186 | 0.226 |

> 💡 High-confidence predictions achieve **3x lower MAE** than low-confidence ones — enabling ~50% reduction in experimental workload.

---

## 🔬 Key Findings

- **Time** is the most influential predictor of drug release (importance=0.246)
- **Drug LogP** (hydrophobicity) is the second most important feature — hydrophobic drugs show higher uncertainty
- **Pre-synthesis model** (R²=0.730) achieves comparable performance to the full model (R²=0.743) — enabling computational screening **before any lab work**
- **Hydrophobic drugs** (high LogP) exhibit significantly higher prediction uncertainty (MAE=0.226) vs hydrophilic drugs (MAE=0.071)
- **Group-based splitting** by formulation index prevents data leakage — a critical methodological consideration for time-series drug release data

---

## 📊 Dataset

- **Source:** Bao et al., Scientific Data, 2024 — DOI: 10.17632/zzvtdrcy76.2
- **Size:** 4,913 release measurements
- **Formulations:** 321 unique PLGA formulations
- **Drugs:** 65 small molecule drugs
- **Splitting:** GroupShuffleSplit by Formulation Index (256 train / 65 test formulations)

---

## 🛠️ Methods

### Models
- **XGBoost** — primary prediction model (n_estimators=1000, max_depth=6, lr=0.01)
- **Random Forest** — uncertainty quantification via tree prediction variance

### Feature Engineering
- RDKit molecular descriptors calculated from Drug SMILES (88 unique drugs → 202 descriptors)
- One-hot encoding of Formulation Method (O/W, S/O/W, W/O/W, S/W/O/W)
- Median imputation for missing Polymer Mw values (40% missing)

### Critical Methodological Contribution
Standard random splitting on time-series drug release data causes **data leakage** — where time points from the same formulation appear in both train and test sets. This project uses **GroupShuffleSplit** to ensure all time points of each formulation appear exclusively in either training or test sets.

### Uncertainty Quantification
Prediction uncertainty estimated from the standard deviation of individual tree predictions within the Random Forest model — enabling identification of which formulations require experimental validation.

---

## 📁 Repository Structure

```
plga-drug-release-prediction/
│
├── README.md
├── requirements.txt
├── data/
│   └── plga_dataset.csv
├── notebooks/
│   ├── 01_EDA.ipynb                    # Exploratory data analysis
│   ├── 02_preprocessing.ipynb          # Data cleaning and feature engineering
│   ├── 03_model_comparison.ipynb       # Three model comparison
│   ├── 04_uncertainty_analysis.ipynb   # Uncertainty quantification
│   └── 05_drug_chemistry_analysis.ipynb # Drug property analysis
├── results/
│   ├── figures/
│   │   ├── uncertainty_distribution.png
│   │   └── uncertain_vs_certain_drugs.png
│   └── model_comparison.csv
└── reports/
    └── PLGA_Drug_Release_Report.pdf
```

---

## 🚀 Installation

```bash
git clone https://github.com/yourusername/plga-drug-release-prediction
cd plga-drug-release-prediction
pip install -r requirements.txt
```

---

## 📋 Requirements

```
pandas>=2.0.0
numpy>=1.24.0
matplotlib>=3.7.0
seaborn>=0.12.0
scikit-learn>=1.3.0
xgboost>=2.0.0
rdkit>=2023.9.1
shap>=0.43.0
jupyter>=1.0.0
```

---

## 💻 Usage

```python
# Quick start — run the full pipeline
jupyter notebook notebooks/03_model_comparison.ipynb

# Uncertainty quantification
jupyter notebook notebooks/04_uncertainty_analysis.ipynb
```

---



## 🔮 Future Work

- [ ] Incorporate ionic/salt-specific molecular descriptors for complex drugs
- [ ] Graph Neural Networks for richer drug molecular representation
- [ ] Expand dataset with additional hydrophobic drug formulations
- [ ] Integrate mechanistic release models (Korsmeyer-Peppas) with ML

---



## 👤 Author

**Mahdi Panahandeh**  
Department of Polymer Chemistry  
University of Tehran  
📧 mahdipanahandeh2@gmail.com

---



⭐ If you find this useful, please consider starring the repository!

