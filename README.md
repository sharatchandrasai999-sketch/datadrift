# 📊 DataDrift: did this week's data quietly change?

[![CI](https://github.com/sharatchandrasai999-sketch/datadrift/actions/workflows/ci.yml/badge.svg)](https://github.com/sharatchandrasai999-sketch/datadrift/actions/workflows/ci.yml) ![Python](https://img.shields.io/badge/python-3.11%2B-blue) ![pandas](https://img.shields.io/badge/pandas-3-150458) ![License](https://img.shields.io/github/license/sharatchandrasai999-sketch/datadrift) [![Live demo](https://img.shields.io/badge/live%20demo-recorded%20run-brightgreen)](https://sharatchandrasai999-sketch.github.io/datadrift/)

**The dashboard numbers jumped overnight. Is it the business, or did the data pipeline break?**

DataDrift compares two CSVs, a trusted baseline and today's file, and reports **added columns, removed columns, type changes and numeric drift** in one readable report. On the bundled example it catches **1 added column, 1 removed column, 1 type change and 1 drifted column** (`monthly_spend` mean moved from 49.25 to 79.81, a drift score of **14.40** against a threshold of 0.2).

| | |
|---|---|
| ▶️ **Live demo** | [sharatchandrasai999-sketch.github.io/datadrift](https://sharatchandrasai999-sketch.github.io/datadrift/) (a recorded run of this repo's code on the example files) |
| 💻 **Code** | this repo, `src/datadrift/` |
| ✅ **Tests** | 10 passing in CI on every push |

![DataDrift report: region added, tenure_months removed, plan str to int64, monthly_spend DRIFT score 14.3962](docs/screenshots/demo.png)

---

## The business question

Analysts build reports on files that change every day. When a column is renamed upstream, a text field turns into numbers, or a value suddenly doubles, the report still runs but tells the wrong story. DataDrift is the check you run *before* you trust the numbers.

## What it reports

| Check | How |
|---|---|
| **Added / removed columns** | set difference of the two headers |
| **Type changes** | dtype per shared column, e.g. `str` → `int64` under pandas 3 |
| **Numeric drift** | mean and standard deviation of each shared numeric column; flags `DRIFT` when `abs(mean_current − mean_baseline) / std_baseline` exceeds the threshold (default 0.2) |
| **Row counts** | rows in both files |
| **Safe on bad data** | a baseline std of 0 or NaN (e.g. an all-NaN column) is treated as 1.0, so the report never crashes |

No accuracy claims are made: the drift score is a simple standardized mean shift, not a statistical test.

## How it works

```mermaid
flowchart LR
    A[baseline.csv] --> C[Load with pandas]
    B[current.csv] --> C
    C --> D[Schema diff<br/>added / removed / dtype]
    C --> E[Numeric columns in both]
    E --> F[Score = shift in mean<br/>÷ baseline std]
    F --> G{Score > threshold?}
    G -- yes --> H[DRIFT]
    G -- no --> I[ok]
    D & H & I --> J[Text or JSON report]
```

| Step | What I did | Tools |
|---|---|---|
| 1. Load | read both CSVs, clean errors for missing or empty files | pandas 3 |
| 2. Schema | compare column sets and dtypes | pandas |
| 3. Drift | standardized mean shift per numeric column, guarded against zero or NaN std | pandas, math |
| 4. Report | aligned text table, or `--format json` for pipelines | argparse, json |

## Example output

```
Dataset drift report
====================

Summary
-------
Baseline rows: 20
Current rows:  20
Threshold:     0.2
Drifted columns: 1

Added columns
-------------
region

Removed columns
---------------
tenure_months

Type changes
------------
plan: str -> int64

Numeric drift
-------------
column             base mean  base std    cur mean   cur std   score  flag
customer_id             10.5    5.9161        10.5    5.9161     0.0  ok
age                    35.65    5.9141       35.65    5.7972     0.0  ok
monthly_spend          49.25    2.1227      79.809    1.8445 14.3962  DRIFT
```

## Project layout

```
datadrift/
├── src/datadrift/
│   ├── detect.py       # schema diff, drift score, report building
│   ├── cli.py          # `datadrift` command, text and JSON output
│   └── __main__.py
├── examples/
│   ├── baseline.csv    # 20 rows
│   └── current.csv     # 20 rows, with planted changes
├── tests/test_datadrift.py
├── .github/workflows/ci.yml
└── pyproject.toml
```

## Run it yourself

```bash
git clone https://github.com/sharatchandrasai999-sketch/datadrift.git
cd datadrift
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -e .                 # installs pandas 3, needs Python 3.11+

datadrift examples/baseline.csv examples/current.csv
datadrift examples/baseline.csv examples/current.csv --threshold 0.5 --format json
```

## Tests

```bash
pip install pytest
python -m pytest
```

10 tests cover added, removed and retyped columns, a drifted vs a stable column, row counts, the all-NaN guard, missing and empty files, and both CLI output formats.

## Limitations and next steps

- A mean shift misses changes in shape (same mean, very different spread). Next: add a KS test or PSI per column.
- Categorical columns are checked for type only, not for new or vanished categories.
- Next: a `--fail-on-drift` exit code so it can block a pipeline in CI.

## License

MIT, see [LICENSE](LICENSE).
