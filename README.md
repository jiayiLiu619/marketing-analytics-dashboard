# marketing-analytics-dashboard

A Power BI dashboard built on top of a cleaned customer and transaction dataset (50,000+ records) to visualize key marketing and business performance metrics.

## Dashboard Preview

![Dashboard](dashboard.png)

## Visualizations

- **Revenue by Channel** — Total revenue breakdown across Web, Mobile, Store, and Partner channels
- **Gross Profit by Channel** — Gross profit comparison by channel
- **Revenue by Customer Segment** — Revenue distribution across New, Returning, and High Value segments
- **Return Count by Channel** — Volume of returned transactions filtered by channel

## Data Sources

Built on cleaned outputs from the [Data Quality & ETL Pipeline](https://github.com/jiayiLiu619/data-quality-etl-pipeline) project:
- `customers_cleaned.csv` — 10,000 validated customer records
- `transactions_cleaned.csv` — 28,000+ cleaned transaction records

## Tools Used

- Power BI Desktop
- Python, pandas, SQL (data preparation)
- SQLite (data storage)
