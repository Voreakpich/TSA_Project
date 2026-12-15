# Data provenance and documentation

## Preferred candidate — Cambodia inflation

- Dataset page: https://data.mef.gov.kh/datasets/pd_66a9f36b36d76b00019fe83b
- Portal/provider: Cambodia Ministry of Economy and Finance (MEF) open-data portal.
- Local file: `raw/Cambodia_Inflation_Rate_2005_2025.csv`
- Supplied file coverage: January 2005–December 2025.
- Supplied file rows: 252 monthly observations (rerun notebook checks to verify).
- Candidate target: `YoY_Change_CPI_all_item`.
- Frequency: monthly.
- Licence/permission: **not yet confirmed**. Check the dataset page or contact the provider before sharing the raw file publicly.
- Access date: **fill in the date your group accessed/downloaded the source**.

### Columns in supplied file

`Date`, `CPI_all_item`, `MoM_Change_CPI_all_item`, `YoY_Change_CPI_all_item`, `CPI_3_Month_Moving_Avg`, `CPI_12_Month_Moving_Avg`, `YoY_3_Month_Avg`, `YoY_12_Month_Avg`.

Confirm the exact definitions, units, base year and calculation methods from official metadata. Do not assume that a column name alone fully defines its meaning.

## Alternative candidate — Cambodia rice prices

- Local file: `raw/Cambodia_Rice_Monthly_Average_Prices.csv`
- Candidate target: `Average_Price`.
- Frequency: monthly.
- Candidate period and row count: rerun checks in a notebook before reporting.
- `Average_Price` is calculated as `(Open + High + Low + Close) / 4`; it is an OHLC-derived proxy, not necessarily the true average transaction price.
- Original source URL/provider, access date, licence/permission and field definitions: **must be completed from the original dataset source** before submission.

## Data handling rules

1. Keep raw source files unchanged.
2. Document every cleaning or transformation.
3. Do not silently delete or fabricate missing observations.
4. Do not upload restricted data or personal information.
5. If redistribution is not permitted, remove the raw file from the public repository and document authorised retrieval steps instead.
