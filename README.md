# E-commerce Sales Dashboard (Power BI)

An interactive Power BI dashboard that analyzes 500 e-commerce orders across revenue, customers, product categories, regions, and order status. The data is stored in SQL Server and loaded into Power BI.

![Dashboard preview](images/dashboard.png)

## What this dashboard answers

- How much revenue are we making, and how is it trending month to month?
- Which product categories and cities bring in the most money?
- How many orders get cancelled or returned?
- Which sales channels and payment methods do customers prefer?

## Tools used

- **SQL Server + SSMS**: data storage
- **Power BI Desktop**: data modeling, DAX measures, visuals

## Dataset

500 rows, 20 columns, one row per order. The data is **synthetic** (randomly generated using cluade), so the numbers don't reflect a real business.

| Column                                 | Description                                        |
|----------------------------------------|----------------------------------------------------|
| order_id                               | Unique order ID                                    |
| customer_id                            | Customer ID (242 unique customers)                 |
| customer_name, age, gender             | Customer details                                   |
| city, state                            | Customer location (10 Indian cities)               |
| loyalty_tier                           | Bronze, Silver, Gold, Platinum                     |
| order_date, delivery_date              | Dates (delivery date is blank unless delivered)    |
| product_category                       | 7 categories (Electronics, Clothing, Books, etc.)  |
| unit_price_inr, quantity, discount_pct | Order pricing details                              |
| total_amount_inr                       | Unit price x quantity, minus discount, plus 18% GST|
| payment_method, sales_channel          | How the customer paid and where they ordered       |
| order_status                           | Delivered, Shipped, Processing, Cancelled, Returned|
| customer_rating                        | 1 to 5 (blank unless delivered)                    |
| is_repeat_customer                     | Yes / No                                           |

The file is in [`data/ecommerce_orders_dataset.csv`](data/ecommerce_orders_dataset.csv).

## Dashboard contents

**KPI cards**
- Net Revenue (excludes cancelled and returned orders)
- Orders
- Average Order Value
- Average Rating
- Unique Customers

**Visuals**
- Net revenue by month (line)
- Revenue by product category (bar)
- Revenue by city (bar)
- Orders by status (donut)
- Revenue by sales channel (bar)

**Filters**
- State, product category, order date range

## Key DAX measures

```DAX
Net Revenue =
CALCULATE(
    SUM(orders[total_amount_inr]),
    orders[order_status] IN {"Delivered", "Shipped", "Processing"}
)

Orders = COUNT(orders[order_id])

Distinct Customers = DISTINCTCOUNT(orders[customer_id])

Avg Order Value = DIVIDE([Net Revenue], [Orders])
```

## Key findings

> - Electronics drives 67.10% of revenue despite being 19.2% of orders.
> - Cancelled and returned orders make up 12.6% of all orders.
> - Revenue peaks in May.

## How to run it yourself

1. Create a table in SQL Server and import `data/ecommerce_orders_dataset.csv` (SSMS: right-click the database > Tasks > Import Flat File).
2. Open `ecommerce_dashboard.pbix` in Power BI Desktop.
3. Go to **Transform data > Data source settings** and point the connection to your own server and database.
4. Click **Refresh**.

## Project structure

```
.
├── data/
│   └── ecommerce_orders_dataset.csv
├── images/
│   └── dashboard.png
├── Ecommerce_Dashboard.pbix
└── README.md
```

## Author

[Yash Shirgaonkar](https://github.com/YashShirgaonkar) | [LinkedIn](https://www.linkedin.com/in/yashshirgaonkar/)
