# Portico Vendor Recommender

Ranks maintenance vendors for property managers by satisfaction, speed, callbacks, and cost.

**Status:** Working prototype | **Stack:** Python, Streamlit, scikit learn | **Run:** `streamlit run streamlit_app.py`

[Core Capabilities](#core-capabilities) · [Scoring Model](#scoring-model) · [Quickstart](#quickstart) · [Project Structure](#project-structure)

A manager picks a community and a job type, and the app returns the top three vendors for that market and category. A second page shows a leaderboard across the full dataset with market and job type filters.

The shipped data is generated sample data. It holds 10 communities, 73 vendor and market combinations, 6 job types, and 882 historical job records.

## Core Capabilities

* **Vendor ranking**: Returns the top three vendors for a chosen community and job type.
* **Composite score**: Combines satisfaction, resolution speed, callback quality, and cost into one score.
* **Performance dashboard**: Shows portfolio level totals and a filterable leaderboard of vendor scores.
* **Sample data generator**: Regenerates the communities, vendors, job types, and job history used by the app.
* **Flask surface**: A second web app exposes recommendation, dashboard, and health routes with HTML templates.
* **Database schema**: A SQL schema is included for moving the sample tables into a managed database.

## Scoring Model

Each vendor needs at least two jobs in a category and market before it is scored. Job history is grouped by vendor, job type, and market to produce average satisfaction, average resolution days, average cost, callback rate, and job count.

| Dimension | Weight | Signal |
|---|---|---|
| Resident satisfaction | 35 percent | Average survey score |
| Resolution speed | 30 percent | Inverse of average resolution days |
| Callback quality | 20 percent | One minus the callback rate |
| Cost efficiency | 15 percent | Lower average cost scores higher |

Satisfaction, speed, and cost are scaled with a min max scaler before the weighted sum. The interface presents the composite on a 0 to 100 scale, so a cheap vendor with frequent callbacks can rank below a vendor that fixes the issue on the first visit.

## Quickstart

Create an environment, install the dependencies, and start Streamlit:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
streamlit run streamlit_app.py
```

The sample data can be regenerated with `python scripts/generate_data.py`. The Flask surface in `app.py` needs Flask installed separately because it is not listed in the requirements file.

## Project Structure

```text
streamlit_app.py        Streamlit recommendation and dashboard pages
app.py                  Flask routes for recommendations and dashboard
models/scorer.py        Aggregation, scaling, and ranking logic
data/communities.csv    Community and market list
data/vendors.csv        Vendor registry by market and job type
data/job_types.csv      Maintenance categories
data/jobs.csv           Historical job records
scripts/generate_data.py Sample data generator
scripts/schema.sql      Database schema
templates/              Flask page templates
requirements.txt        Streamlit app dependencies
```

## Limits And Next Steps

* **Sample data**: Scores describe the generated dataset, not live Portico operations.
* **Scaling scope**: The scaler fits across the scored frame, so scores are relative to the current dataset rather than an absolute standard.
* **Next data step**: Point the loader at a real work order export and rerun the ranking before using it for dispatch decisions.

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
