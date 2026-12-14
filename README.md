# 🐷 Cleaning Bank Marketing Campaign Data

> Cleaning and restructuring raw bank marketing campaign data into database-ready tables, so it can be loaded into PostgreSQL and reused for future campaigns.

![Project Diagram](images/project-diagram.png)
*Workflow: bank_marketing.csv → clean and transform → client.csv, campaign.csv, economics.csv → PostgreSQL*

![Piggy bank](piggy_bank.jpg)

Personal loans are a lucrative revenue stream for banks. A bank ran a marketing campaign to get customers to take out a personal loan and collected data on the clients contacted, the campaign itself, and relevant economic indicators. This project cleans that raw data and splits it into three well-structured CSV files that match the schema the bank will use to build its PostgreSQL database.

---

## Table of Contents

| Section | What you'll find |
|---|---|
| [The Problem](#the-problem) | Why the raw data couldn't be used as is |
| [What I Built](#what-i-built) | The cleaning and splitting pipeline |
| [Tools & Skills Used](#tools--skills-used) | Tech stack and skills demonstrated |
| [The Dataset](#the-dataset) | Source file, size and output files |
| [Data Quality Issues](#data-quality-issues) | Problems found and how I fixed them |
| [Project Structure](#project-structure) | Folder layout and how to run the project |
| [Data Model](#data-model) | The three output tables and their columns |
| [Dashboard](#dashboard) | Output preview and validation |
| [Key Findings](#key-findings) | Main results |
| [What I Learned](#what-i-learned) | Takeaways and challenges |
| [References](#references) | Sources and resources |
| [About Me](#about-me) | Who I am and how to reach me |

---

## The Problem

- The campaign results sit in a single flat file, `bank_marketing.csv`, with inconsistent categories, non-standard boolean encodings and dates split across separate columns.
- The bank wants to build a PostgreSQL database, which needs fixed column names and data types.
- The database must also be able to absorb data from future campaigns, so the structure has to be consistent and reusable.
- Without clean, structured data, the bank can't reliably analyse how effective its campaigns are.

## What I Built

A Python and pandas cleaning pipeline in a Jupyter notebook that:

1. Reads the raw `bank_marketing.csv` (41,188 rows)
2. Cleans and standardises categorical values
3. Converts yes/no and outcome fields to booleans
4. Builds a proper `last_contact_date` column
5. Splits the data into three tables keyed on `client_id`
6. Enforces the correct data type on every column
7. Exports `client.csv`, `campaign.csv` and `economics.csv`

## Tools & Skills Used

**Tools**
- Python
- pandas
- NumPy
- Jupyter Notebook
- Git & GitHub

**Skills**
- Data cleaning and transformation
- Data type conversion
- String and date manipulation
- Splitting a flat file into relational tables
- Data validation
- Technical documentation

## The Dataset

| Detail | Description |
|---|---|
| Raw input | `bank_marketing.csv` |
| Size | 41,188 rows |
| Content | Client demographics, campaign contacts and outcomes, and economic indicators |
| Campaign year | 2022 |

| Output file | Description |
|---|---|
| `client.csv` | Cleaned client demographic and credit data |
| `campaign.csv` | Cleaned campaign contact and outcome data |
| `economics.csv` | Cleaned economic indicators at time of contact |

## Data Quality Issues

| Issue | Where found | How I resolved it |
|---|---|---|
| Dots in category values (e.g. `admin.`) | `job`, `education` | Replaced `"."` with `"_"` (e.g. `admin_`) |
| `"unknown"` used as a missing-value placeholder | `education` | Replaced with `NaN` |
| Yes/no text instead of booleans | `credit_default`, `mortgage`, `campaign_outcome` | Converted to boolean (`True` if `"yes"`, else `False`) |
| Outcome stored as text | `previous_outcome` | Converted to boolean (`True` if `"success"`, else `False`) |
| Date split across columns | `day`, `month` | Combined with a new `year` column (fixed at `2022`) into `last_contact_date`, formatted `YYYY-MM-DD` |
| Mixed and incorrect data types | All tables | Enforced `int`, `float`, `bool`, `object` and `datetime` as specified |
| Single flat file | Whole dataset | Split into three tables, each keyed on `client_id` |

## Project Structure

```
.
├── notebook.ipynb        # Data cleaning workflow
├── bank_marketing.csv    # Raw input data
├── client.csv            # Cleaned output
├── campaign.csv          # Cleaned output
├── economics.csv         # Cleaned output
├── piggy_bank.jpg
├── images/
│   ├── project-diagram.png
│   ├── data-model.png
│   └── output-preview.png
└── README.md
```

**How to run**

1. Clone the repo
2. Install dependencies:
   ```bash
   pip install pandas numpy jupyter
   ```
3. Open and run the notebook:
   ```bash
   jupyter notebook notebook.ipynb
   ```
   It reads `bank_marketing.csv` and writes `client.csv`, `campaign.csv` and `economics.csv`.

## Data Model

![Data Model](images/data-model.png)

All three tables share `client_id` as their key (one row per client in each table).

### `client.csv`

| Column | Type | Description |
|---|---|---|
| `client_id` | `int` | Client ID |
| `age` | `int` | Client's age in years |
| `job` | `object` | Client's type of job |
| `marital` | `object` | Client's marital status |
| `education` | `object` | Client's level of education |
| `credit_default` | `bool` | Whether the client's credit is in default |
| `mortgage` | `bool` | Whether the client has an existing mortgage |

### `campaign.csv`

| Column | Type | Description |
|---|---|---|
| `client_id` | `int` | Client ID |
| `number_contacts` | `int` | Contact attempts in the current campaign |
| `contact_duration` | `int` | Last contact duration, in seconds |
| `previous_campaign_contacts` | `int` | Contact attempts in the previous campaign |
| `previous_outcome` | `bool` | Outcome of the previous campaign |
| `campaign_outcome` | `bool` | Outcome of the current campaign |
| `last_contact_date` | `datetime` | Last contact date (`YYYY-MM-DD`) |

### `economics.csv`

| Column | Type | Description |
|---|---|---|
| `client_id` | `int` | Client ID |
| `cons_price_idx` | `float` | Consumer price index (monthly indicator) |
| `euribor_three_months` | `float` | Euribor 3-month rate (daily indicator) |

## Dashboard

This project delivers cleaned data rather than a visual dashboard, so this section shows the output and its validation.

![Output Preview](images/output-preview.png)

- Preview of each final DataFrame (`.head()` and `.info()`)
- Checks that column names and data types match the bank's specification
- *(If you add a dashboard later, put the screenshot and link here.)*

## Key Findings

1. **Structure:** one flat file of 41,188 rows became three tables, each keyed on `client_id` and ready for PostgreSQL.
2. **Consistency:** every column now has the data type the bank's schema requires.
3. **Data quality:** inconsistent category text, `"unknown"` placeholders and non-standard boolean encodings were standardised.
4. **Dates:** day and month fields were turned into a single, properly typed `last_contact_date`.

**Next steps**
- Load the three CSVs into a PostgreSQL database using the schema above
- Set up a repeatable import pipeline for future campaign data

## What I Learned

- How to clean and restructure a flat file with pandas
- Why consistent data types matter before loading into a database
- How to handle missing-value placeholders such as `"unknown"`
- How to build a datetime column from separate day and month fields
- How to design output tables so future campaigns can be imported easily

## References

- [DataCamp: Cleaning Bank Marketing Campaign Data](https://www.datacamp.com/projects/82)
- [pandas documentation](https://pandas.pydata.org/docs/)
- [PostgreSQL documentation](https://www.postgresql.org/docs/)

## About Me

Hi, I'm **Sa Chuma**, a [your role, e.g. aspiring data analyst] passionate about turning messy data into useful insights.

- 💼 LinkedIn: [your-profile](https://linkedin.com/in/your-profile)
- 🐙 GitHub: [SaChuma](https://github.com/SaChuma)
- 📧 Email: your.email@example.com
