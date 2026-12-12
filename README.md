# Sales Performance Dashboard (Power BI)

A simple one-page Power BI dashboard that tracks sales, profit and growth across regions and product categories.

## Business questions

- How much are we selling and how profitable is it?
- Which regions and categories perform best?
- How are sales trending month by month, and how do they compare to last year?

## Dataset

`data/sales_data.csv`: 600 sample orders from 2024 to 2025 (synthetic data).

| Column | Description |
|--------|-------------|
| OrderID | Unique order number |
| OrderDate | Date of the order |
| Region | North, South, East, West |
| Category | Electronics, Furniture, Office Supplies |
| Product | Product name |
| Quantity | Units sold |
| UnitPrice | Selling price per unit |
| UnitCost | Cost per unit |

## Dashboard

![Dashboard](images/dashboard.png)

**Visuals used**

- KPI cards: Total Sales, Total Profit, Profit Margin %, Total Orders
- Line chart: Sales by month, with last year for comparison
- Bar chart: Sales by region
- Donut chart: Sales by category
- Table: Top products by profit
- Slicers: Year, Region, Category

## DAX measures

All measures are in [`dax_measures.dax`](dax_measures.dax): Total Sales, Total Cost, Total Profit, Profit Margin %, Total Orders, Avg Order Value, Sales LY and Sales YoY %.

## How to rebuild

1. Open Power BI Desktop and choose **Get Data > Text/CSV**, then load `data/sales_data.csv`. Rename the table to `Sales`.
2. In Power Query, check that `OrderDate` is a Date type and numeric columns are numbers.
3. Create the `Date` table using the DAX in `dax_measures.dax`, mark it as a date table, and relate `Date[Date]` to `Sales[OrderDate]`.
4. Add the measures from `dax_measures.dax`.
5. Build the visuals listed above on a single page.
6. Save the file as `Sales_Dashboard.pbix`.

## Key insights

> Add 3 insights after you build the dashboard, for example: "West region leads in sales, Electronics drives most of the profit."

## Skills demonstrated

Data import and cleaning (Power Query), date table and relationships, DAX measures, time intelligence, dashboard design.
