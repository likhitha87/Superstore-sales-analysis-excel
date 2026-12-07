# Superstore Sales Analysis (Excel Dashboard)

An interactive Excel dashboard that shows which categories, regions and discount levels drive profit for a retail superstore, and where the business is losing money.

## Business Question
Which products, regions and discount levels make or lose money, and what should the business change?

## Dashboard
![Superstore Sales Dashboard](Dashboard.png)

## Dataset
- Superstore Sales dataset (Kaggle), 9,994 order lines
- Period: 2014 to 2017, United States
- Columns used: Order Date, Ship Date, Region, Category, Sub-Category, Sales, Quantity, Discount, Profit

## Tools Used
Excel: Pivot Tables, PivotCharts, Slicers, GETPIVOTDATA, custom number formats

## Process
1. **Cleaned the data:** fixed date formats, checked for duplicates and blanks (none found).
2. **Added helper columns:** Year, Month, Delivery Days, Profit Margin %, Discount Band.
3. **Built 6 pivot tables and charts:** year, category, region, sub-category, monthly trend, discount band.
4. **Built the dashboard:** KPI cards (Sales, Profit, Margin), slicers (Region, Category, Year) and a timeline that filter every chart.

## Key Findings
- Sales grew about 51% from 2014 to 2017, and profit grew about 89%.
- Furniture: $742K in sales, but only $18K in profit.
- Tables, Bookcases and Supplies are loss-making sub-categories.
- Discounts above 20% turn orders unprofitable (about -$135K combined).
- Sales peak every year in Sep, Nov and Dec (year-end seasonality).

## Recommendations
1. Cap discounts at 20%. Orders discounted above that level lose money.
2. Review pricing and costs for Tables and Bookcases, or stop discounting them.
3. Improve Furniture margins before pushing more Furniture sales.
4. Plan inventory and marketing around Sep, Nov and Dec.

## Files
- `Superstore_Sales_Project.xlsx`: workbook with data, pivot tables and dashboard
- `Dashboard.png`: dashboard screenshot

## How to Use
Open the workbook, go to the **Dashboard** sheet and use the slicers on the right to filter by Region, Category and Year.

## Author
Likhitha | linkedin.com/in/boncheruvu-likhitha-062b11292 | github.com/likhitha87
