# TSA301 — Cambodia Monthly Inflation Forecasting

**Course:** TSA301 | Semester Final Project
**Academic year:** 2026–2027, Semester 1
**Primary candidate (Preferred):** Cambodia Monthly Inflation Rate Forecasting Using Time Series Models
**Backup candidate (Alternative):** Cambodia Monthly Rice Price Forecasting Using Time Series Models

> Topic approval is pending until confirmed by the lecturer. The preferred topic is the main working candidate; the rice-price topic is retained as an alternative.

## Project question (preferred)

Can Cambodia's monthly year-on-year (YoY) all-items CPI change be forecast 12 months ahead using historical monthly observations, and how could the forecast inform economic monitoring and planning?

- **Target:** `YoY_Change_CPI_all_item` (verify the source's exact unit/definition before final submission)
- **Frequency:** Monthly
- **Candidate horizon:** 12 months
- **Dataset period:** January 2005–December 2025 (252 monthly observations, as checked in the supplied CSV)

## Repository contents

- `data/raw/`: supplied candidate datasets; keep originals unchanged.
- `data/processed/`: derived or cleaned datasets (document every transformation).
- `notebooks/project/01_data_exploration.ipynb`: A3.1 initial exploration.
- `docs/project_proposal.md`: proposal draft.
- `docs/team_contributions.md`: fill in actual group members and evidence.
- `results/figures/`: saved plots and figures.

## Alternative candidate

Cambodia Monthly Rice Price Forecasting Using Time Series Models:
- Dataset: `data/raw/Cambodia_Rice_Monthly_Average_Prices.csv`
- Candidate target: `Average_Price` (OHLC-derived proxy: `(Open + High + Low + Close) / 4`)
- Frequency: Monthly; candidate horizon: 12 months.
- The dataset's original source URL/provider and licence must be documented by the group before submission.

## Getting started

1. Create a virtual environment.
2. Install dependencies: `pip install -r requirements.txt`
3. Start Jupyter: `jupyter notebook`
4. Open `notebooks/project/01_data_exploration.ipynb` and run cells from top to bottom.

## Reproducibility and data notes

- The inflation CSV was supplied for this project and is associated with the MEF dataset page: https://data.mef.gov.kh/datasets/pd_66a9f36b36d76b00019fe83b
- Record the date accessed, licence/permission, and any retrieval instructions in `data/README.md`.
- Do not publish data unless its licence/permission allows redistribution. If required, remove raw data from GitHub and provide retrieval instructions instead.
- Do not use future values when constructing features. Reserve a final chronological test period before model selection, as required by the course guide.
- A3.1 is about the problem, data suitability, initial exploration, teamwork and repository setup. Model fitting and final evaluation belong to later checkpoints.

## Acknowledgements

Follow the course guide's academic-integrity requirements. Cite datasets, external code and references, and disclose AI assistance as required by your lecturer.
