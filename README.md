# Oakland City Statistics Dashboard

A [Streamlit](https://streamlit.io) dashboard from Empower Oakland that puts scattered public data about the City of Oakland in one place, so you can see how the city is doing today compared with the past.

**Live app:** https://oaklandcitydashboard.streamlit.app/

## What's in it

The app has three tabs:

| Tab | What it shows | Source |
|---|---|---|
| **Crime Activity and Response** | Monthly counts for the top crime types, year-over-year change in violent crime by quarter, average police response times for Priority 1 calls, and a heatmap of crime by type and quarter | Oakland Open Data Platform (OPD CrimeWatch), OPD crime stats, OPD Supplemental Biannual Staffing Report |
| **Campaign Funding and Expenses** | Contributions by race and year, labor/union funding compared with other funding, the top filers, and a detailed breakdown of 2024 campaign spending | Oakland Open Data Platform, Public Ethics Commission ("Show Me the Money") |
| **City Services** | Service requests to the Oakland Call Center by category, with close rates and monthly trends | Oakland Open Data Platform, Public Works / DOT service requests |

## How it works

- Everything is in one script: `streamlit_oakland_dashboard.py`.
- The data lives in **public Google Sheets**, read through [`st-gsheets-connection`](https://github.com/streamlit/gsheets-connection). Because the sheets are public, you don't need any credentials or `secrets.toml`.
- Each chart loads its data with either `conn.read(spreadsheet=url)` or `conn.query(sql, spreadsheet=url)`. With `conn.query`, the connector loads the worksheet into an in-memory DuckDB database and runs the SQL against it. The table name in the SQL is the **worksheet's name**, in double quotes (for example, `from "Crime map"`).
- Charts are built with [Altair](https://altair-viz.github.io/), and the crime heatmap uses [pydeck](https://deckgl.readthedocs.io/).
- Results are cached for an hour (the connector's default `ttl`).

```
.
├── streamlit_oakland_dashboard.py   # the app
├── csv_modifier.py                  # one-off prep script for the crime map data
├── requirements.txt
├── files/                           # logos and extra CSS
├── .streamlit/config.toml           # theme (brand colors and font)
└── .devcontainer/                   # GitHub Codespaces / VS Code dev container
```

## Running locally

You need Python 3.11 or later.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run streamlit_oakland_dashboard.py
```

The app opens at http://localhost:8501. The first load takes 30–60 seconds while it downloads the larger sheets.

You can also open the repo in **GitHub Codespaces**. The dev container installs the dependencies and starts the app for you.

## Updating the data

To refresh the data, update the Google Sheets. You don't need to change any code: the deployed app picks up the changes within an hour, once its cache expires.

The crime map sheet is built from a CrimeWatch CSV export from the Oakland Open Data Platform. `csv_modifier.py` adds the `Latitude`, `Longitude` and `Date Quarter` columns. Set the input and output paths at the top of the script, run it, and paste the result into the "Crime map" worksheet.

## Deployment

The app runs on **Streamlit Community Cloud** and redeploys automatically whenever `main` changes. If you change `requirements.txt`, Streamlit Cloud reinstalls the packages and picks up the newest versions of anything that isn't pinned.

## Gotchas

- **Don't put `--` comments in `conn.query()` SQL.** The connector finds table names with `sql_metadata`. Version 3.x of that library can miss a table when there's an inline comment, and then the app crashes with `_duckdb.CatalogException: Table ... does not exist`.
- **Errors on Streamlit Cloud are redacted.** To see the full traceback, open **Manage app → logs**, or run the app locally.
- **Most packages aren't pinned.** If the deployed app breaks with no code change, a dependency upgrade is the likely cause. Run the app locally with a fresh virtual environment to reproduce it.
