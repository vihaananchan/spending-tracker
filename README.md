# Spending tracker

A Streamlit dashboard for personal spending. It reads a list of transactions and shows where the money went, by category and over time.

The page shows:

- total spent, number of transactions and the average transaction
- spending by category as a bar chart and as a pie chart
- spending over time
- the filtered transactions as a table

The sidebar filters by category and by date range.

## Data

The transactions are made up. `generate_data.py` creates 200 random transactions across 2024 in six categories (food, transport, rent, entertainment, health and shopping), each with a sensible amount range and description. It uses a fixed random seed, so it always produces the same `transactions.csv`.

To use real spending instead, replace `transactions.csv` with a file that has the same four columns: `Date`, `Category`, `Description` and `Amount`.

## Running it

```
pip install streamlit pandas plotly
cd "spending tracker"
python generate_data.py
streamlit run app.py
```

Both scripts find `transactions.csv` next to themselves, so they also work when started from another folder.

## Limitations

Amounts are shown in dollars and there is no currency setting. The data lives in one CSV file, so there is no way to add or edit transactions from the page itself.
