# E-commerce Journey Analytics

**Project maintainer:** Anshuman Singh Raghuvanshi  
**Dataset:** Retailrocket Recommender System Dataset (version 4)  
**Analysis tools:** Python, Pandas, DuckDB, SQL, Jupyter Notebook, Matplotlib

## Overview

This project analyzes anonymized e-commerce browsing activity to understand how visitors move from product views to cart activity and purchases. It examines session conversion, visitor return behavior, cohort retention, and cart abandonment, then uses the findings to propose a measurable cart-recovery experiment.

The main product question is:

> Which experiment should an e-commerce team test first to improve purchase conversion, given the behavioral events available in the dataset?

The analysis points to testing a cart-recovery reminder for recognized visitors who can be contacted with permission. This is an experiment proposal based on observational patterns; the dataset does not establish that a reminder will cause more purchases.

## Key Findings

The reproducible analysis reports the following results:

- The source data contains **2,756,101 events** from **1,407,580 anonymized visitor IDs**.
- Removing **460 exact duplicate rows** leaves the cleaned event records used for session analysis.
- A 30-minute inactivity rule produces **1,761,675 sessions**.
- Approximately **0.81% of sessions** contain a transaction.
- Returning sessions have a transaction rate of **1.91%**, compared with **0.53%** for first sessions. This is a descriptive comparison, not proof that returning status causes higher conversion.
- Among first observed cart-abandonment cases with a complete seven-day follow-up, **1,369 of 27,784 visitors** purchase later, a natural recovery rate of **4.93%**.
- For a proposed test designed to detect a 25% relative lift over the 4.93% baseline, the planning estimate is **5,416 visitors per arm** and approximately **nine calendar weeks**, including the outcome window.

## Project Questions

The notebooks and analysis address these questions:

1. How many visitors and sessions are represented in the event data?
2. How do visitors move through product views, add-to-cart events, and transactions?
3. How does observed transaction behavior differ between first and returning sessions?
4. How often do visitors return in later weeks?
5. How many visitors purchase after a cart-abandonment session?
6. What experiment could test whether a cart-recovery reminder improves conversion?

## Repository Structure

```text
ecommerce-journey-analytics/
├── docs/
│   └── experiment_design.md
├── notebooks/
│   └── 01_ecommerce_journey_analysis.ipynb
├── outputs/
│   ├── figures/
│   ├── tables/
│   ├── summary_metrics.json
│   └── validation_report.txt
├── scripts/
│   ├── download_data.py
│   ├── run_pipeline.py
│   └── validate_project.py
├── sql/
├── src/
│   └── ecommerce_journey/
├── data/                 # Downloaded locally; excluded from Git
├── .gitignore
├── requirements.txt
└── README.md
```

## Dataset

The project uses version 4 of the [Retailrocket Recommender System Dataset](https://www.kaggle.com/datasets/retailrocket/ecommerce-dataset). It contains anonymized behavioral events recorded between 3 May and 18 September 2015. The principal event types are `view`, `addtocart`, and `transaction`.

The raw dataset is intentionally not stored in this Git repository. The download utility retrieves the specified archive, checks its SHA-256 value, and extracts the required `events.csv` file into `data/raw/`.

### Download the data

Run these commands from the project root after setting up the Python environment:

```bash
python scripts/download_data.py
```

The downloaded file should be available at:

```text
data/raw/events.csv
```

The script verifies the archive and extracted file against the expected checksums. If the file is already present and passes validation, the script leaves it in place. To replace an existing file, use:

```bash
python scripts/download_data.py --force
```

## Setup and Run (macOS / Linux)

Open a terminal in the project root and create a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Download and verify the dataset:

```bash
python scripts/download_data.py
```

Run the complete analysis pipeline:

```bash
python scripts/run_pipeline.py
```

The pipeline builds the DuckDB analytical model, exports result tables and summary metrics, generates charts, executes the notebook, and runs project validation.

To run validation separately after the pipeline:

```bash
python scripts/validate_project.py
```

To open the notebook in JupyterLab:

```bash
jupyter lab notebooks/01_ecommerce_journey_analysis.ipynb
```

## Analysis Approach

### 1. Data preparation and quality checks

- Check required columns and event types.
- Verify transaction identifier consistency.
- Convert event timestamps from Unix time to UTC-aware timestamps in the analysis pipeline.
- Remove exact duplicate rows before calculating metrics.
- Validate the fixed dataset using file checksums.

### 2. Session and funnel analysis

Events are grouped into visitor sessions using a 30-minute inactivity threshold. The funnel examines the sequence from product view to cart activity and then transaction activity. Alternative session gaps are also compared as a sensitivity check.

### 3. Visitor behavior and retention

The analysis compares first and returning sessions and measures weekly return activity by anonymized visitor ID. Since the IDs are anonymous, this should be interpreted as visitor-ID activity rather than verified person-level retention.

### 4. Cart recovery

Cart-abandonment cases are followed over defined time windows. Visitors without a complete follow-up period are treated carefully to avoid counting incomplete observation windows as non-purchases.

### 5. Experiment proposal

The project documents a proposed 50/50 visitor-level test of a saved-cart reminder against the existing experience. The primary outcome is seven-day purchase conversion, analyzed by intention to treat. The design also identifies guardrail metrics and additional tracking events needed before a real experiment can be launched.

## Main Outputs

The `outputs/` directory contains generated figures, reviewed tables, a JSON summary of key metrics, and a validation report. The main visual analyses cover:

- Session funnel conversion
- Weekly activity metrics
- First-session versus returning-session conversion
- Cohort retention
- Purchase recovery after cart abandonment

## Technology Stack

- **Python** for data processing and analysis
- **Pandas** and **NumPy** for data manipulation
- **DuckDB** for analytical storage and querying
- **SQL** for transformations and metric calculations
- **Matplotlib** and **Seaborn** for visualizations
- **Jupyter Notebook** for exploratory and reproducible analysis
- **SciPy** for statistical and experiment-planning calculations

## Limitations

- The data is observational, so behavioral differences should not be interpreted as causal effects.
- `visitor_id` is anonymized and may represent a browser or cookie rather than a unique person.
- The dataset does not provide checkout-step details, acquisition channel, device, revenue, inventory status, or experiment assignment.
- A cart-recovery reminder can only be evaluated through a properly assigned experiment with consent-aware contact data and suitable outcome and guardrail tracking.

## Data Attribution and License

This project uses the Retailrocket Recommender System Dataset published by Roman Zykov / Retail Rocket on Kaggle. The source dataset is subject to the **CC BY-NC-SA 4.0** terms. Review the dataset's license and attribution requirements before redistributing data or derived outputs. The raw dataset is not included in this repository.

The analysis code and the dataset have separate licensing terms. Retain any applicable source `LICENSE` and dataset attribution files when sharing this project.

## Author

**Anshuman Singh Raghuvanshi**
