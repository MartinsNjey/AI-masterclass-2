# Otieno Wholesale Analysis

## Project Description
This project analyses Otieno Wholesale Supplies order data for August and September 2026. It cleans and validates the data, identifies at-risk customers, examines revenue patterns and presents key findings using charts.

## Project Files

- `clean.py` 
- `analysis.py` 
- `data_quality_note.md` 
- `data/clean/orders_clean.csv` 
- `data/clean/cleaning_log.csv` 
- `output/at_risk_customers.xlsx` 
- `charts/1_at_risk_customers.png` 
- `charts/2_at_risk_by_county.png` 
- `charts/3_september_customer_revenue.png` 

## How to Run

1. Install the required packages:

```bash
python -m pip install pandas openpyxl matplotlib
```

2. Run the cleaning script:

```bash
python clean.py
```

3. Run the analysis script:

```bash
python analysis.py
```

## Findings

1. **11 customers are slipping away**, representing approximately KES 1.38 million in monthly revenue at risk.
2. **The top three customers account for 62% of September revenue**, creating a concentration risk.
3. **Mombasa has the highest revenue at risk**, with KES 370,900 of August revenue from customers now classified as lapsed or declining.

## Data Limitation

The analysis uses August and September 2026 data only. Two months cannot rule out seasonal changes. Comparing the same months from the previous year would help.

## Project Outcome

The project provides a cleaned dataset, an at-risk customer report, three charts and documented findings to support client decisions.