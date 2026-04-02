# European bank regulatory data: The EBA disclosures panel (2012-2025)

## 1. Overview

Empirical banking research often relies on public bank data that is manually collected from heterogeneous financial disclosures and therefore suffers from inconsistent scope, accounting standards, and granularity across banks and time.

This dataset provides an analysis-ready alternative: a harmonized panel constructed from all European Banking Authority (EBA) Transparency Exercise (TE) releases since 2014, extended back to 2012 for some data points using the EBA stress test dataset. The TE files are structured disclosures that the EBA draws from banks' regulatory reporting submissions (COREP and FINREP) and therefore offer comparability across banks and countries.

The panel is intended for empirical work on capital regulation, bank lending and risk-taking, cross-border exposures, and supervisory policy evaluation.

**Keywords:** bank regulation, transparency exercise, EBA, COREP, FINREP, capital ratios, CET1, leverage ratio, risk-weighted assets, bank balance sheets, European banks, portfolio data.

**JEL codes:** G21, G28, E58, F34.


## 2. Coverage

- **Geography:** EU Member States and EEA countries (notably Norway and Iceland) covered by EBA TE / stress test exercises.
- **Time coverage:** Core panel 2014-2025; extension of selected variables back to 2012 from the 2013 stress test.
- **Frequency:** Early vintages semi-annual (2012-2017); later vintages quarterly (2018 and onwards). See [Reference dates](#6-reference-dates-frequencies).
- **Institutional coverage:** All banks that appear in the EBA TE in any year. Entry/exit due to mergers, resolution, or sample changes is handled under [Construction notes](#9-construction-notes-harmonisation-and-matching).

---

## 3. Files in this record

| File | Description |
|---|---|
| `dataset.csv` | Long-format panel (bank x period x variable x breakdown). |
| `dataset.parquet` | Long-format panel (bank x period x variable x breakdown) with persistent data types (recommended for Python and R users). |
| `datadictionary.csv` | Variable dictionary and metadata (codes, labels, categories, breakdown types). |
| `datadictionary.parquet` | Variable dictionary and metadata (codes, labels, categories, breakdown types) with persistent data types (recommended for Python and R users). |
| `datadictionary.md` | Variable dictionary and metadata (codes, labels, categories, breakdown types). |

---

## 4. Data structure (`dataset.csv` and `dataset.parquet`)

### 4.1 Columns

`dataset.csv` and `dataset.parquet` contain:

| Column | Description |
|---|---|
| `abbreviation` | Harmonised bank abbreviation (stable identifier). |
| `name_short` | Short bank name. |
| `bank_name` | Bank legal name as reported. |
| `country` | Country code. |
| `desc_country` | Country descriptor. |
| `ssm` | Indicator for SSM status (as provided/derived). |
| `finrep` | Indicator for FINREP reporting (as provided/derived). |
| `fin_year_end` | Financial year-end (if applicable). |
| `lei_code_master` | Stable LEI used for matching over time (see below). |
| `lei_code` | LEI as reported in a specific vintage/period. |
| `code` | Primary variable code (use this for filtering/merging). |
| `name` | Short variable name. |
| `label` | Full human-readable variable description. |
| `country_long_code` | Portfolio-country code (when applicable). |
| `country_long_rank` | Ordering index for portfolio-country (when applicable). |
| `period` | Reference date (parse as date). |
| `amount` | Reported value. |

### 4.2 Units

Values are as reported in the underlying EBA TE/stress test files. Units differ by variable (ratios vs amounts). Use `datadictionary.xlsx` for variable definitions and consult the EBA source documentation for the original unit conventions.

### 4.3 Missing values

In line with regulatory reporting conventions:

- Missing values are left blank.
- Genuine zeros are reported as `0`.

> **Note:** Reporting conventions improved over time and may not be applied perfectly in early years; treat blank vs zero cautiously for early vintages.


## 5. Data dictionary (`datadictionary.xlsx`)

The data dictionary contains:

| Column | Description |
|---|---|
| `code` | Full variable code (primary key). |
| `code_int` | Numeric identifier. |
| `name` | Short name (may contain spaces/special characters). |
| `label` | Detailed description. |
| `breakdown_type` | Indicates whether the variable has no breakdown (bank-level) or a breakdown (e.g., portfolio, geography, counterparty). |
| `breakdown_code` | Breakdown code (not recommended as primary filter due to vintage inconsistencies). |
| `category` | High-level variable category (capital, leverage, RWA, P&L, etc.). |


## 6. Reference dates (frequencies)

The EBA TE releases contain a mix of semi-annual and quarterly reference dates.

Reference dates included in this release (replace placeholders with your actual list): 

- **Stress test data**: 201212, 201306, 201312
- **Semi-annual**: 201412, 201506, 201512, 201606, 201612, 201706, 201712
- **Quarterly**: 201806, 201809, 201812, 201903, 201906, 201909, 201912, 202003, 202006, 202009, 202012, 202103, 202106, 202109, 202112, 202203, 202206, 202209, 202212, 202303, 202306, 202309, 202312, 202403, 202406, 202409, 202412, 202503, 202506




## 7. LEI codes and persistence

LEIs are generally persistent but may change when reporting entities change (e.g., introduction/removal of a holding company).

- Use `lei_code_master` as the stable identifier across time.
- Use `lei_code` if you need the LEI as reported in a specific vintage/period.


## 8. Source data

This dataset is constructed from:

- All EBA Transparency Exercise (TE) releases since 2014.
- The EBA 2013 stress test dataset for selected series.

For each vintage, the most recent files and metadata made available by the EBA were used.


## 9. Construction notes (harmonisation and matching)

- **Variable mapping:** Variable codes and labels are harmonised across TE vintages using EBA metadata and manual checks.
- **Bank matching:** Banks are matched over time using LEIs, and manual matching where LEI codes changed. `abbreviation` and `lei_code_master` provide stable identifiers.
- **Mergers and restructuring:** In mergers/acquisitions/resolution cases, the panel follows the TE reporting entity. Pre-merger balance sheets are not retrospectively reconstructed for merged entities.

## 10. Known limitations

- **Coverage changes:** The TE sample changes across vintages (entry/exit of banks).
- **TE subset:** TE is a curated subset of supervisory reporting; it may not include every item needed for a specific project.


## 11. Example code (Python)

Read in the data: 

```python

import pandas as pd 

# parquet (recommended)
dd = pd.read_parquet('./datadictionary.parquet')
df = pd.read_parquet('./dataset.parquet')

# csv (not recommended for R and Python)
dd = pd.read_csv('./datadictionary.csv', sep=';')
df = pd.read_csv('.//dataset.csv', sep=';')
```

It's strongly recommended to validate the data after immediately loading it and before further processing. The following code contains the currently applicable rules:

```python

from pandera.pandas import Column, DataFrameSchema, Check

# validate the data dictionary: 
schema = DataFrameSchema({
    "code": Column(str, Check.str_matches(r'^[A-Z]+\d+$')),  # e.g. FECPHD001
    "code_int": Column(int, Check.greater_than(0).less_than(1050)),
    "name": Column(str, Check.str_length(min_value=1)),
    "label": Column(str, Check.str_length(min_value=1)),
    "breakdown_type": Column(str),
    "breakdown_code": Column(str),
    "category": Column(str),
})

# validate
schema.validate(dd)

# extract valid values from dd
valid_codes = dd['code'].dropna().unique().tolist()
valid_code_ints = dd['code_int'].dropna().unique().tolist()
valid_names = dd['name'].dropna().unique().tolist()
valid_labels = dd['label'].dropna().unique().tolist()

# include these checks in the df schema
schema_df = DataFrameSchema({
    "abbreviation": Column(str, Check.str_length(min_value=1)),
    "name_short": Column(str, Check.str_length(min_value=1)),
    "bank_name": Column(str, Check.str_length(min_value=1)),
    "country": Column(str, Check.str_length(min_value=2, max_value=2)),  # ISO 2-letter country code
    "desc_country": Column(str, Check.str_length(min_value=1)),
    "ssm": Column(str, Check.isin(["Yes", "No"])),
    "finrep": Column(str, Check.isin(["Yes - IFRS", "Yes - GAAP", "No"])),
    "fin_year_end": Column(str, Check.isin(["31/12", "31/03", "30/06", "30/09", "04/04"])),  # Note that 04/04 is (was) indeed the financial year end for Nationwide Building Society
    "lei_code_master": Column(str, Check.str_length(min_value=20, max_value=20)),  # LEI codes are 20 chars
    "lei_code": Column(str, Check.str_length(min_value=20, max_value=20)),
    "code": Column(str, Check.isin(valid_codes)),  # must be in dd
    "name": Column(str, Check.isin(valid_names)),  # must be in dd
    "label": Column(str, Check.isin(valid_labels)),  # must be in dd
    "country_long_code": Column(str, Check.str_length(min_value=1)),
    "country_long_rank": Column(str, Check.str_length(min_value=1), nullable=True),  # for the EBA stress test data (201312, 201212, 201306), this is occasionally missing for some banks, so allow it to be nullable
    "period": Column(int, Check.in_range(200000, 209999)),  # valid YYYYMM range
    "amount": Column(float, nullable=True),
    "code_int": Column(int, Check.isin(valid_code_ints)),  # must be in dd
})

# validate 
schema_df.validate(df)
```

Select some items and transform to wide format: 

```python

df_subset = df.loc[df.code_int.isin([1,2,3]),]

df_wide = df_subset.pivot_table(
    index=['bank_name', 'period'],  # rows
    columns='name',                 # variable names become column headers
    values='amount'
).reset_index()

```

## 12. Future development

The EBA has indicated ongoing work (e.g., P3 data hub) and may reassess the role/format of the Transparency Exercise in the future. Future TE releases may be modified or discontinued.

## 13. Disclaimer

This dataset is provided "as is", without warranty of any kind. The authors and affiliated institutions accept no liability for errors, omissions, or outcomes arising from its use. Users are solely responsible for verifying suitability for their application. The views expressed or implied by this dataset do not necessarily represent the views of De Nederlandsche Bank (DNB).

## 14. Source and licensing

### 14.1 Underlying data (EBA)

All numerical bank figures originate from public EBA Transparency Exercise and stress test publications. The underlying EBA data may be protected by copyright and/or sui generis database rights and is made available under the terms published on the EBA website. Users are responsible for ensuring compliance with the latest EBA terms of use (see EBA "Terms and conditions" / "Copyright and re-use" pages).

### 14.2 Value-added compilation (this record)

The harmonisation work, variable mappings, derived identifiers, and documentation in this record are released under Creative Commons Attribution 4.0 International (CC BY 4.0) unless stated otherwise. This license applies only to the value-added elements (harmonisation/documentation/derived identifiers) and does not grant additional rights over the underlying EBA material beyond what EBA allows.

### 14.3 No endorsement

This is an independent compilation of EBA TE and stress test data. It is not an official EBA product and has not been endorsed or validated by the EBA.


## 15. How to cite

Use the citation provided by Zenodo on the record page (recommended). Zenodo assigns both a version DOI (specific release) and a concept DOI (all versions). For reproducibility, cite the version DOI.

**Suggested citation format**:

> Bun, M. and Cuijpers, E. (2026). *European bank regulatory data: The EBA disclosures panel (2012-2025)* Version 1.0. Zenodo. DOI: 10.5281/zenodo.19109425

**BibTeX**:

```bibtex
@dataset{cuijpers_bun_2026,
  author       = {Bun, Maurice and Cuijpers, Eric},
  title        = {European bank regulatory data: The EBA disclosures panel (2012-2025)},
  year         = {2026},
  version      = {1.0},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.19109425},
  url          = {https://doi.org/10.5281/zenodo.19109425}
}
```

## 16. Contact and feedback

Comments, error reports and suggestions are welcome.

- **Maintainer:** Eric Cuijpers -- e.cuijpers - at - dnb.nl
- **Affiliation:** De Nederlandsche Bank

When reporting issues, please include: bank identifier (`abbreviation`, `lei_code_master`), variable code, and period.
