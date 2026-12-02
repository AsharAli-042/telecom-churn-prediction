# Telecom Customer Churn Analysis & Baseline Prediction

**Course:** CSC-487 — Introduction to Data Science (Assignment No. 2: Complex Computing Problem)  
**Dataset:** [IBM Telco Customer Churn (Kaggle)](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

---

## Overview
This repository contains a reproducible, leakage-free Python pipeline for auditing, exploring, preprocessing, and modeling telecom customer churn using **Logistic Regression** and **K-Nearest Neighbors (KNN)** baselines.

## Repository Structure
```text
telecom-churn-ccp/
├── churn_analysis.ipynb   # Main analysis & modeling notebook (Modules 1–6)
├── figures/               # Exported EDA and evaluation plots
├── requirements.txt       # Python dependencies
├── README.md              # Project setup and dataset instructions
└── .gitignore             # Excludes virtual environments, caches, and raw data
```

## Dataset Acquisition
Raw data is excluded from version control. To reproduce the analysis:
1. Download `WA_Fn-UseC_-Telco-Customer-Churn.csv` from [Kaggle — Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn).
2. Place the file in `../Dataset/WA_Fn-UseC_-Telco-Customer-Churn.csv` (relative to `telecom-churn-ccp/`), or update `DATA_PATH` in the first code cell of `churn_analysis.ipynb`.

## Setup & Execution
```bash
# 1. Create and activate a virtual environment
python -m venv .venv
# Windows (PowerShell):
.venv\Scripts\Activate.ps1
# macOS / Linux:
# source .venv/bin/activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch Jupyter and run churn_analysis.ipynb
jupyter notebook churn_analysis.ipynb
```
