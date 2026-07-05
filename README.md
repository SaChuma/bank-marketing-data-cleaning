# 🐷 Cleaning Bank Marketing Campaign Data

Cleaning and restructuring raw marketing campaign data for a bank, so it can be loaded into a PostgreSQL database and reused for future campaigns.

![Piggy bank](piggy_bank.jpg)

## Project Overview

Personal loans are a lucrative revenue stream for banks. A bank ran a marketing campaign aimed at getting customers to take out a personal loan, and collected data on the clients contacted, the campaign itself, and relevant economic indicators.

The raw data (`bank_marketing.csv`) is messy: inconsistent categories, non-standard boolean encodings, and dates split across separate columns. This project cleans that data and splits it into three well-structured CSV files matching a schema the bank will use to build a PostgreSQL database — one that can also absorb data from future campaigns.

## Data

| File | Description |
|------|-------------|
| `bank_marketing.csv` | Raw input data (41,188 rows) |
| `client.csv` | Cleaned client demographic and credit data |
| `campaign.csv` | Cleaned campaign contact and outcome data |
| `economics.csv` | Cleaned economic indicators at time of contact |

### `client.csv`

| Column | Type | Description |
|--------|------|-------------|
| `client_id` | `int` | Client ID |
| `age` | `int` | Client's age in years |
| `job` | `object` | Client's type of job |
| `marital` | `object` | Client's marital status |
| `education` | `object` | Client's level of education |
| `credit_default` | `bool` | Whether the client's credit is in default |
| `mortgage` | `bool` | Whether the client has an existing mortgage |

### `campaign.csv`

| Column | Type | Description |
|--------|------|-------------|
| `client_id` | `int` | Client ID |
| `number_contacts` | `int` | Number of contact attempts in the current campaign |
| `contact_duration` | `int` | Last contact duration, in seconds |
| `previous_campaign_contacts` | `int` | Number of contact attempts in the previous campaign |
| `previous_outcome` | `bool` | Outcome of the previous campaign |
| `campaign_outcome` | `bool` | Outcome of the current campaign |
| `last_contact_date` | `datetime` | Last contact date (`YYYY-MM-DD`) |

### `economics.csv`

| Column | Type | Description |
|--------|------|-------------|
| `client_id` | `int` | Client ID |
| `cons_price_idx` | `float` | Consumer price index (monthly indicator) |
| `euribor_three_months` | `float` | Euribor 3-month rate (daily indicator) |

## Cleaning Steps

- **`job`, `education`** — replaced `"."` with `"_"` for consistent naming (e.g. `admin.` → `admin_`)
- **`education`** — replaced `"unknown"` values with `NaN`
- **`credit_default`, `mortgage`** — converted to boolean (`True` if `"yes"`, else `False`)
- **`previous_outcome`** — converted to boolean (`True` if `"success"`, else `False`)
- **`campaign_outcome`** — converted to boolean (`True` if `"yes"`, else `False`)
- **`last_contact_date`** — built from the raw `day` and `month` columns plus a new `year` column (fixed at `2022`, since the campaign ran that year), then formatted as `YYYY-MM-DD`
- Split the single raw file into `client.csv`, `campaign.csv`, and `economics.csv`, each keyed on `client_id`
- Enforced correct data types (`int`, `float`, `bool`, `object`) on every column

## Tech Stack

- Python
- pandas
- NumPy
- Jupyter Notebook

## Project Structure

```
.
├── notebook.ipynb        # Data cleaning workflow
├── bank_marketing.csv    # Raw input data
├── client.csv            # Cleaned output
├── campaign.csv          # Cleaned output
├── economics.csv         # Cleaned output
├── piggy_bank.jpg
└── README.md
```

## How to Run

1. Clone the repo
2. Install dependencies:
   ```bash
   pip install pandas numpy jupyter
   ```
3. Open and run `notebook.ipynb`:
   ```bash
   jupyter notebook notebook.ipynb
   ```
   This reads `bank_marketing.csv` and writes out `client.csv`, `campaign.csv`, and `economics.csv`.

## Next Steps

- Load the three CSVs into a PostgreSQL database using the schema above
- Set up a repeatable import pipeline for future campaign data
