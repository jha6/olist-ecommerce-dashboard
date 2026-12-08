# Olist E-commerce Dashboard | Power BI

I built this dashboard to track how many orders were placed, how many
were delivered, and how item revenue from delivered orders changed
over time.

![Olist Power BI dashboard showing order counts, delivery status, and monthly revenue](olist-dashboard.png)

## Key findings

- The report shows approximately **99,000 total orders**, including
  **96,000 delivered orders**.
- Total item revenue was **13.59 million** across all order statuses,
  including **13.22 million** from delivered orders.
- **November 2017** had the highest monthly delivered item revenue
  in the report, at **987,765.37**.

## How I built it

1. **Data cleaning and validation.** I imported the Customers, Orders,
   and Order Items CSVs into Power Query. I profiled and cleaned the
   data, flagged records for review, and used a Left Anti join to
   check for unmatched records between tables.
2. **Data modeling.** I connected Customers to Orders and Orders to
   Order Items so I could analyze order status alongside item revenue.
3. **DAX measures.** I calculated order counts, item revenue, and
   average order value for both all orders and delivered orders.
4. **Report design and validation.** I built KPI cards, an order status
   bar chart, a monthly revenue trend, and a monthly detail table.
   I tested the Year slicer across 2016, 2017, and 2018.

## Data source

[Brazilian E-Commerce Public Dataset by Olist on Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

| File used | Contents |
| --- | --- |
| `olist_customers_dataset.csv` | Customer identifiers and locations |
| `olist_orders_dataset.csv` | Order identifiers, timestamps, and statuses |
| `olist_order_items_dataset.csv` | Individual order items and prices |
