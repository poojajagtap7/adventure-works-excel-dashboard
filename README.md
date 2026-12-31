![Adventure Works Sales Performance Dashboard](logo.png)

# Adventure Works Sales Performance Dashboard (Advanced Excel)

An interactive Excel dashboard that analyses internet sales for Adventure Works Cycles, a fictional bicycle manufacturer. It covers 60,398 sales lines from 29 December 2010 to 28 January 2014, and was built as a group internship project.

## Dashboard

![Sales Performance Dashboard with KPI cards, charts and slicers](Dashboard.png)

## Key results

| Total sales | Production cost | Profit | Profit margin |
|---|---|---|---|
| 29.36M | 17.28M | 12.08M | 41.1% |

- **2013 was the strongest year**, with 16.35M in sales (56% of the total). 2010 and 2014 contain only a few weeks of data, so they are not comparable with full years.
- **Q4 is the biggest quarter**, with 9.11M across all years (31% of sales).
- **Australia is the top region**, with 9.06M (31% of sales), followed by Southwest US with 5.72M.
- **Sales depend on a few products.** The top 10 are all Mountain-200 or Road-150 bikes and bring in 12.47M (42% of sales).

## What the workbook includes

- KPI cards for sales, profit, production cost and profit margin
- Sales by year, month and quarter
- Monthly sales compared with production cost (combination chart)
- Top 10 products, top 10 customers and sales by region
- Slicers for region and calendar year

## How it was built

1. **Combined the data:** merged the two internet sales tables into one `SALES` table.
2. **Added details:** looked up product names, customer names and unit prices.
3. **Created date fields:** year, month, quarter, weekday, financial month and financial quarter (financial year starts in April).
4. **Calculated the measures:**
   - Sales amount = quantity × unit price × (1 − discount)
   - Production cost = quantity × standard cost
   - Profit = sales amount − production cost
5. **Built the data model:** linked `SALES` to the date, customer, product and territory tables.
6. **Built the dashboard:** PivotTables, PivotCharts and slicers.

**Tools:** Microsoft Excel, Power Query, Data Model, PivotTables, PivotCharts, slicers, lookup and date formulas

## Files

| File | Contents |
|---|---|
| `AdventureWorks_Sales_Dashboard.xlsx` | Final workbook with the analysis and dashboard |
| `FactInternetSales.xlsx`, `Fact_Internet_Sales_New.xlsx` | Sales transactions |
| `Dimcustomer.xlsx` | Customers |
| `DimProduct.xlsx`, `DimProductCategory.xlsx`, `DimProductSubCategory.xlsx` | Products |
| `DimDate.xlsx`, `DimSalesterritory.xlsx` | Calendar and sales regions |

## How to open it

1. Download `AdventureWorks_Sales_Dashboard.xlsx` (about 30 MB). GitHub can't preview a file this large.
2. Open it in desktop Excel for Windows.
3. Go to the **Sales Performance Dashboard** sheet and use the slicers to filter.

## Data source

Based on Microsoft's AdventureWorks sample database. The company and its customers are fictional.
