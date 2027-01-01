# Superstore Analysis Dashboard
 
A Tableau dashboard analysing sales, profit, orders and returns from the Sample Superstore dataset (2023–2026).
 
## Preview
 
![Cover page](screenshot/Superstore_Analysis.jpeg)
 
![Dashboard](screenshot/Superstore_Analysis_Dashboard.jpeg)
 
## Features
 
- **KPI cards:** profit, quantity, sales, order lines and returned orders
- **Trend chart:** monthly trend with a measure selector
- **Category view:** profit by category and sub-category
- **City view:** top 10 cities by profit, split by category
- **Map:** sales and profit by country
- **Top performer:** regional manager with the highest sales
- **Year filter**
 
## Dataset
 
File: `Sample - Superstore.xls`
 
| Sheet | Rows | Contents |
|---|---|---|
| Orders | 10,194 | Order, customer, location, product, sales, quantity, discount and profit |
| People | 4 | Regional manager for each region |
| Returns | 296 | Returned order IDs |
 
## Key Insights
 
- Total sales are 2,326,534 and profit is 292,297, a margin of about 12.6%.
- Profit grew every year, from 51,684 in 2023 to 95,926 in 2026.
- Technology earns the most profit (146,543). Furniture earns only 19,730 on sales of 754,748.
- Tables (-17,753), Bookcases (-3,632) and Supplies (-1,171) make losses.
- The West region leads with sales of 739,814 (manager: Sadie Pawthorne).
- New York City is the most profitable city (62,037).
 
## How to Use
 
1. Open the workbook in Tableau Desktop or Tableau Public.
2. If prompted, reconnect the data source to `Sample - Superstore.xls`.
3. On the cover page, click **Dashboard**.
4. Use **Select Year** and the measure dropdown to explore.
 
## Tools
 
- Tableau
- Microsoft Excel
 
## Author
 
Mayuri Nalage
