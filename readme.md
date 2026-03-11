<div align="center">

# 🧠 Employee Attrition Predictor

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-0.84_ROC--AUC-FF6600?style=flat-square)](https://xgboost.readthedocs.io/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-Latest-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

</div>

---

## 📖 Table of Contents

- [Introduction](#-introduction)
- [Key Features](#-key-features)
- [End-to-End ML Pipeline](#-end-to-end-ml-pipeline)
- [Installation](#%EF%B8%8F-installation)
- [Running the Project](#-running-the-project)
- [Project Structure](#-project-structure)
- [License](#-license)

---

## 🎯 Introduction

The **Employee Attrition Predictor** is an end-to-end machine learning solution developed for **Company I**, an IT consulting firm facing critical employee retention challenges.

The IT/tech sector consistently reports annual attrition rates of **13–21%**, significantly higher than most other industries. Replacing a single skilled IT professional costs approximately **1.5–2× their annual salary** when factoring in recruitment, onboarding, and lost productivity. This project addresses that problem head-on with data-driven prediction and actionable simulation.

### The Problem Statement

> *"Can we identify which employees are at high risk of leaving — before they actually hand in their resignation — and simulate what interventions would be most effective in retaining them?"*

### The Solution

This project builds a **binary classification pipeline** on top of the IBM HR Analytics dataset (augmented with custom features) to:

1. **Predict** employees likely to leave with high confidence.
2. **Explain** *why* attrition happens via feature importance analysis.
3. **Simulate** targeted retention interventions (financial, career, and well-being) to estimate how many employees can be saved.

### Key Result

> 🎯 Intervention simulation retains **65.5%** of high-risk employees.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 📊 **Exploratory Data Analysis** | Full statistical profiling with `ydata-profiling`, distribution plots, and attrition rate breakdowns |
| 🔍 **Feature Correlation Analysis** | Separate analysis of numerical and categorical features against the target variable |
| ⚙️ **Automated Preprocessing** | Drops zero-variance columns, applies binary and one-hot encoding automatically |
| 🤖 **Dual Model Training** | Trains and compares Random Forest vs XGBoost with imbalance-aware parameters |
| 📈 **Robust Evaluation** | Uses ROC-AUC, F1-Score, Precision, Recall, and Confusion Matrix (not just accuracy) |
| 🔦 **Feature Importance** | Identifies the top attrition drivers consistent across both models |
| 🧪 **Intervention Simulator** | Simulates three retention packages on high-risk employees and reports conversion rate |
| 📄 **HTML Profiling Report** | Auto-generates `IBM_HR_profiling_report.html` for stakeholder review |

---

## 🔄 End-to-End ML Pipeline

```mermaid
flowchart TD
    A[📂 data.csv\nRaw HR Dataset] --> B[🔍 Exploratory Data Analysis]
    B --> C[📊 Statistical Profiling\nydata-profiling HTML Report]
    B --> D[📉 Feature Distribution\nAnalysis vs Attrition]
    D --> E[⚙️ Data Preprocessing]
    E --> E1[Drop Zero-Variance Columns]
    E --> E2[Drop Uninformative Columns\n]
    E --> E3[Categorical Encoding\nBinary + One-Hot]
    E1 & E2 & E3 --> F[🧩 Feature Matrix X]
    F --> G[✂️ Train/Test Split]
    G --> H1[🌲 Random Forest]
    G --> H2[⚡ XGBoost]
    H1 & H2 --> I[📊 Model Evaluation\nROC-AUC · F1 · Confusion Matrix]
    H2 --> J[🔦 Feature Importance\nTop Attrition Drivers]
    H2 --> K[🧪 Intervention Simulator\nFinancial · Career · Well-being]
    K --> L[📋 Retention Report\n __% Conversion Rate]
```

---

## ⚙️ Installation

### Prerequisites

| Requirement | Version |
|---|---|
| Python | ≥ 3.9 |
| pip | Latest |
| Jupyter Notebook / VS Code | Any recent version |

### Step 1 — Clone the Repository

```bash
git clone https://github.com/KhanhE6-2k4/employee-attrition-predictor.git
cd employee-attrition-predictor
```

### Step 2 — Create a Virtual Environment

```bash
# Using venv (recommended)
python -m venv .venv
source .venv/bin/activate        # macOS / Linux
.venv\Scripts\activate           # Windows
```

### Step 3 — Install Dependencies

```bash
pip install -r requirements.txt
```

<details>
<summary>📦 Full list of core dependencies</summary>

```txt
pandas>=1.5.0
numpy>=1.23.0
matplotlib>=3.6.0
seaborn>=0.12.0
scipy>=1.9.0
scikit-learn>=1.2.0
xgboost>=1.7.0
ydata-profiling>=4.0.0
jupyter>=1.0.0
ipywidgets>=8.0.0
```

</details>

---

## 🚀 Running the Project

### Option A — Jupyter Notebook (Recommended)

```bash
# Start Jupyter from the project root
jupyter notebook "Financial Proposal.ipynb"
```

Then run all cells in order using **Cell → Run All**, or execute them step by step to follow the analysis.

### Option B — VS Code

1. Open the project folder in VS Code.
2. Install the **Jupyter** extension if not already installed.
3. Open `Financial Proposal.ipynb`.
4. Select your Python interpreter (the `.venv` you created).
5. Click **Run All** or run cells individually.

### Option C — Google Colab

```python
# Run this cell first to mount your Google Drive
from google.colab import drive
drive.mount('/content/drive')

%cd "/content/drive/MyDrive/YOUR_FOLDER"
```

> ⚠️ Make sure `data.csv` is placed in the same directory as the notebook before running.

### Expected Outputs

After a full run, you will have:

- ✅ `IBM_HR_profiling_report.html` — Interactive dataset profiling report.
- ✅ Inline plots for all EDA, evaluation, and feature importance sections.
- ✅ Console output with model metrics and intervention simulation results.

---

## 📁 Project Structure

```
employee-attrition-predictor/
│
├── 📓 Financial Proposal.ipynb     # Main analysis notebook (end-to-end pipeline)
├── 📊 data.csv                     # IBM HR Analytics dataset (augmented)
├── 📄 IBM_HR_profiling_report.html # Auto-generated profiling report (after first run)
├── �️  Slide.pdf                   # Project presentation slides
├── 📋 requirements.txt             # Python dependencies
└── 📖 README.md                    # Project documentation (this file)
```

### Notebook Structure

```
Financial Proposal.ipynb
│
├── 1. Context and Market Analysis
│   ├── 1.1 Company Context
│   └── 1.2 Market Analysis (Attrition rates, Cost analysis, Key drivers)
│
├── 2. Setup
│   ├── 2.1 Import Libraries
│   ├── 2.2 Connect to Google Drive (optional)
│   └── 2.3 Load the Data
│
├── 3. Exploratory Data Analysis (EDA)
│   ├── 3.1 Target Variable Analysis (Attrition distribution)
│   ├── 3.2 Features Analysis & Correlation
│   ├── 3.3.1 Numerical Features (histograms, mean difference %)
│   └── 3.3.2 Categorical Features (grouped bar charts, attrition rate %)
│
├── 4. Data Preprocessing
│   ├── 4.1 Irrelevant Features Removal
│   └── 4.2 Categorical Encoding (Binary + One-Hot)
│
├── 5. Model Training
│   ├── Train/Test Split (70/30 stratified)
│   ├── Random Forest
│   └── XGBoost
│
├── 7. Evaluation
│   ├── ROC-AUC, F1-Score, Precision, Recall
│   └── Confusion Matrix heatmaps
│
├── 8. Feature Importance
│   └── Bar charts for both models
│
├── 9. Intervention Simulation
│   ├── Financial Package (+15% Incentive)
│   ├── Career Growth Package (+1 JobLevel)
│   └── Well-being Package (0 Overtime, −1 StressRating)
│
├── 10. Conclusion
└── References
```
---

## 📜 License

This project is licensed under the **MIT License**.


