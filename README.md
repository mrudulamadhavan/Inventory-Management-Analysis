# Inventory Management Dashboard (Power BI)

An interactive, single-page Power BI dashboard for tracking inventory, orders and supply chain performance across regions and product categories.

<!-- Add a screenshot: save it as dashboard.png in the repo root, then remove these comment markers
![Dashboard preview](dashboard.png)
-->

## Dashboard contents

**KPIs**
- Inventory Turnover Ratio
- Days Sales of Inventory
- Warehouse Utilization (%)

**Charts**
- Total Units Sold per Year
- Average Lead Time by Category
- Order count by Order Status
- Total Transportation Cost by Region and Category
- Total Inventory Level by Region and Category

**Slicers:** Region, Order Status, Product Category

## Dataset

`Inventory_SupplyChain_Dataset.csv` has 1,200 records and 15 columns, dated 14 Jan 2020 to 31 Dec 2024.

| Group | Columns |
|---|---|
| Dimensions | Date, Region, Category, Supplier, Warehouse, Order Status |
| Sales and inventory | Units Sold, Inventory Level, Average Inventory, Warehouse Capacity |
| Cost | Cost of Goods Sold (COGS), Transportation Cost |
| Service | Lead Time (Days), Order Accuracy, Backorder |

**Data coverage:** 2020 has only 104 records and 2021 has only 1, so yearly totals for those years are not comparable with 2022–2024.

## Key insights

These figures cover the full dataset, with no filters applied.

- 69.8% of orders are fulfilled, 20.7% are pending and 9.5% are canceled.
- Order accuracy is 91.3% and the backorder rate is 9.7%.
- Furniture has the highest backorder rate (12.4%) and Electronics the lowest (7.3%).
- Supplier D has the highest backorder rate (12.2%) and Supplier A the lowest (7.1%).
- Electronics has the highest total transportation cost (about 2.52 million).
- Average lead time is 15.7 days, and Accessories is the slowest category (16.6 days).

## How to use

1. Clone or download this repository.
2. Open `Dashboard.pbix` in [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/desktop).
3. Use the slicers to filter the visuals.
4. To refresh the data, go to **Transform data → Data source settings** and point the source to your local copy of the CSV.

## Repository structure

```
├── Dashboard.pbix
├── Inventory_SupplyChain_Dataset.csv
└── README.md
```

## Tools used

Power BI Desktop (data modelling, DAX measures and visualization)
