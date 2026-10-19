
# CSET485 — Adult Census Income Analysis

## Project Overview

This project investigates predictive modelling and fairness using the UCI Adult Census Income dataset. It examines how model choices, omitted variables, demographic subgroups, prediction errors and decision thresholds affect the interpretation of income predictions.

## Dataset

The project uses the Adult Census Income dataset from the UCI Machine Learning Repository.

The target variable is income:
- `1`: Income greater than $50K
- `0`: Income of $50K or less

The notebook loads the dataset and prepares the data for analysis.

## Project Files

- `adult_income_analysis.ipynb` — Jupyter notebook containing data preprocessing, model building, statistical analyses, fairness metrics and results.
- `requirements.txt` — Python package dependencies.
- `.gitignore` — Excludes virtual environments and temporary files.

## Setup

Python 3.13 or a compatible Python version is recommended.

Create and activate a virtual environment, then install the dependencies:

```bash
python -m venv .venv
```

On Windows Git Bash:

```bash
source .venv/Scripts/activate
```

Install the required packages:

```bash
python -m pip install -r requirements.txt
```

## Run the Notebook

1. Open `adult_income_analysis.ipynb` in VS Code.
2. Select the Python environment containing the installed dependencies.
3. Run the notebook cells from beginning to end.

An internet connection is required to load the dataset from its online source.

## Experiment Configuration

- Training split: 70%
- Test split: 30%
- Random seed: 836
