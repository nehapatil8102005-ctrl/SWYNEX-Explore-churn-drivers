# SWYNEX Task 2: Explore churn drivers

Simulated customer churn project. All data is **synthetic** (fictional practice case).

## Files
- `data/practice-data.csv` - original input (160 rows, 6 fields, unchanged)
- `data/data-dictionary.csv` - field descriptions
- `eda.ipynb` - EDA notebook (checks, tables, plots, validation)
- `output/churn_by_tenure.csv` and `output/churn_by_tenure.png` - churn rate by tenure group
- `output/churn_by_tickets.csv` and `output/churn_by_tickets.png` - churn rate by ticket group
- `output/validation_results.csv` - 3 validation cases (expected, observed, evidence)

## Tools
Python 3.14, pandas, matplotlib, Jupyter (VS Code)

## How to reproduce
1. `pip install -r requirements.txt`
2. Keep `practice-data.csv` in `data/`
3. Open `eda.ipynb` and run all cells (outputs are written to `output/`)

## Workflow (original to output)
1. Read `practice-data.csv` and check missing values, columns and value ranges (nothing is filled silently).
2. Group tenure into 0-12, 13-24, 25-36 and 37-60 months and compute the churn rate of each group.
3. Group tickets into 0-2, 3-5 and 6-8 and compute the churn rate of each group.
4. Save tables and bar plots, then run validation cases.

## Findings
- Overall churn rate is 20% (32 of 160 records).
- Churn is highest in the first year (34.3% for 0-12 months) and lowest at 25-36 months (11.1%).
- Churn rises with ticket volume: 15.0% (0-2), 21.2% (3-5), 25.0% (6-8).

## Assumptions
- Each row is one customer history record; `customer_id` repeats (8 customers, 20 rows each).
- Churn rate is the mean of `churn` (1 = churned, 0 = stayed) within a group.
- Bin edges were chosen for readable group sizes.

## Validation
See `output/validation_results.csv`: T01 normal input, T02 empty input, T03 invalid `churn` value (2). All passed in the observed run.

## Limitations
- Only 8 unique customers, so records are not independent.
- Small groups (27 to 65 records); differences may be noise.
- Association only, not cause. `contract` and `monthly_charge` are not analyzed.
- Synthetic data only.
