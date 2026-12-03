# Credit Pre-Screening Use Case

This project explores a credit application pre-screening workflow using a synthetic dataset created for the Calibo AI Academy Mini Use Case 02. It includes a baseline logistic-regression model, cross-validated model comparison, a two-lane screening design, fairness checks, and applicant-segment analysis.

> **Educational use only.** The dataset is simulated, and the models learn historical application decisions rather than loan repayment outcomes. Do not use this project to approve or decline real credit applications. Any real-world lending workflow requires independent validation, legal and fairness review, and meaningful human oversight.

## Repository contents

- `credit_pre_screening_path3.ipynb` — the final Path 3 analysis notebook. Saved cell outputs are cleared; the notebook reads the bundled data using a repository-relative path.
- `data/MUC02_Credit_PreScreening_Dataset.csv` — 12,000 synthetic application records.
- `credit_pre_screening_summary.docx` — the accompanying project insight summary.

## Setup and run

Use Python 3.10 or later:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook
```

Open `credit_pre_screening_path3.ipynb` from the repository root and run the cells in order. The notebook loads `data/MUC02_Credit_PreScreening_Dataset.csv`.

## Method overview

The notebook prepares affordability features, handles missing values in a preprocessing pipeline, compares Logistic Regression, Decision Tree, Random Forest, and Gradient Boosting, and evaluates automated decline/fast-track thresholds against an error limit. It also examines performance and historical decisions across demographic groups and uses clustering to explore where model errors occur.

The analysis is based on simulated historical decisions, not observed repayment or default outcomes. Thresholds and reported business impacts are assignment findings, not credit policy recommendations.
