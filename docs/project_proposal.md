# Project Proposal — Preferred Topic

## Working title
Cambodia Monthly Inflation Rate Forecasting Using Time Series Models

## Approval status
Pending lecturer confirmation. Do not treat the topic as approved until the lecturer confirms it.

## Problem and intended decision
Monthly inflation information is useful to economic analysts and policy/planning stakeholders who monitor changes in consumer prices. This project will investigate whether historical monthly inflation observations can support a 12-month-ahead forecast. The forecast may provide an additional input for monitoring and planning; it is not a substitute for official economic analysis or policy judgement.

## Forecasting question
Can Cambodia's monthly year-on-year (YoY) change in the all-items Consumer Price Index (CPI) be forecast 12 months ahead from historical monthly observations?

## Target, unit, frequency and horizon
- Target column: `YoY_Change_CPI_all_item`
- Unit: percentage change, subject to confirmation from the dataset metadata/codebook.
- Frequency: monthly.
- Candidate forecast horizon: next 12 months.

## Dataset
- Provider/portal: Cambodia Ministry of Economy and Finance (MEF) open-data portal; dataset page identifies the inflation dataset.
- Dataset page: https://data.mef.gov.kh/datasets/pd_66a9f36b36d76b00019fe83b
- Local file: `data/raw/Cambodia_Inflation_Rate_2005_2025.csv`
- Supplied file coverage: January 2005–December 2025; 252 monthly rows (verify by rerunning the notebook).
- Access date, licence/permission, and official column definitions: **to be confirmed and recorded before submission**.

## Initial data-suitability plan
The notebook will verify date parsing and ordering, monthly continuity, duplicate timestamps, missing values, numeric types, unusual values and descriptive statistics. It will plot the target with labelled axes and units and describe visible trend, seasonality, abrupt changes and unusual observations. Any interpretation will be based on the resulting plots and checks, not assumed in advance.

## Preliminary methodology (not a final model commitment)
Use a chronological evaluation design in a later checkpoint. Establish a simple baseline and compare an appropriate taught method. Select models only after inspecting the series and following course instruction. Keep the final test period untouched during model selection.

## Risks and limitations
- Confirm the exact definition and units of the target column from source documentation.
- Confirm dataset licence/permission and whether redistribution is allowed.
- Historical patterns may change; forecasts are uncertain and should be interpreted cautiously.
- A 12-month horizon must be justified by chronological validation and the intended use.

## Team plan
Complete `docs/team_contributions.md` with actual member names, roles, tasks, dates and evidence links. All members should understand the problem and dataset.
