# 10-homework
Foundations homework - merging data

## 01 – Police-involved killings per capita

Using the Washington Post's Fatal Force database (2015–2024), Census population estimates and a state abbreviations table, I:

- Counted police killings in each state with "groupby" and ".agg()"
- Explained why the first merge with population data matched zero states (abbreviations vs. full names)
- Calculated killings per capita: **New Mexico** has the highest rate per capita, while **California** has the highest raw count
- Found that Puerto Rico has population data but no killings in the dataset


## 02 – Nursing home fines

Using CMS data on nursing homes and federal penalties, I:

- Read the data as strings and converted fines and star ratings with `pd.to_numeric()`
- Treated homes without penalties as $0 in fines, bringing the average fine per home from about **$66,000** to about **$30,000**
- Calculated the share of homes fined in each state, noting that Guam's 100% is a single home
- Compared ownership types: for-profit homes were fined more often and had lower average star ratings than non-profit and government homes

## Data

Data files are not included in this repo (see ".gitignore").
