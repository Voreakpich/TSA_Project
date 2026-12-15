# TSA301 - Cambodia Monthly Inflation Forecasting

This repository contains the TSA301 final-project materials for the preferred
topic:

**Cambodia Monthly Inflation Rate Forecasting Using Time Series Models**

## Project Archive

The submitted project archive is
[`Z_Preferred_project.zip`](Z_Preferred_project.zip).

The archive includes the project documentation, raw inflation dataset, data
directories, initial exploration notebook, and dependency list.

## Project Question

Can Cambodia's monthly year-on-year (YoY) all-items CPI change be forecast 12
months ahead using historical monthly observations?

## Repository Contents

- `Z_Preferred_project.zip` - complete preferred-project submission archive
- `README.md` - project overview

## Archive Contents

- `data/raw/` - supplied source data
- `data/processed/` - reserved for cleaned or derived datasets
- `notebooks/01_data_exploration.ipynb` - initial data exploration
- `docs/project_proposal.md` - project proposal
- `docs/team_contributions.md` - team contribution record
- `requirements.txt` - Python dependencies

## Getting Started

```bash
unzip Z_Preferred_project.zip
cd Z_Preferred_project
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/01_data_exploration.ipynb` and run the cells from top to bottom.

## Data Note

The supplied `Cambodia_Inflation_Rate_2005_2025.csv` covers January 2005 through
December 2025. Dataset units, source metadata, licence, and redistribution
permissions should be confirmed before final submission.
