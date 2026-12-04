# Adidas US Sales Analysis

A Python project that explores a public Adidas US sales dataset for 2020 and 2021. It cleans the data, adds sales and profit columns, and answers simple business questions about retailers, products, sales methods, cities and time.

## What the notebook does

1. **Looks at the data**: size, column names and types, summary statistics, unique values, missing values and duplicate rows.
2. **Cleans it**: fixes spelling in the retailer and sales method names, fills a few missing city and state values, drops duplicate rows.
3. **Adds columns**: Total Sales, Total Cost and Total Profit for every row.
4. **Answers business questions**: overall totals, sales by retailer, by product, by sales method, by city, and by month, quarter and year.
5. **Draws charts**: six matplotlib bar and line charts.

## Results at a glance

- Total sales are about **$120.2M**, total profit about **$45.7M**, a margin of about **38%**.
- Biggest retailer: **West Gear** ($32.4M). Biggest product: **Men's Street Footwear** ($27.7M).
- Biggest sales method: **Online** ($45.0M). Biggest city: **New York** ($5.7M).
- 2021 sales are much higher than 2020, but the 2020 records look incomplete, so the two years are not a fair comparison.

## Files

- `Adidas_US_Sales_Analysis.ipynb` - the notebook, with all outputs and charts saved.
- `README.md` - this file.

## Data

The dataset is not included in this repository. Get the public Adidas US sales dataset (`Adidas_US_Sales_Dataset.xlsx`, 9,650 rows for 2020 and 2021) and put it in the same folder as the notebook.

| Column | Meaning |
| --- | --- |
| Retailer ID | ID for the retailer in that row |
| Retailer | Shop or chain that sold the products |
| Invoice Date | Date of the sale |
| Region | Region of the US |
| State | State |
| City | City |
| Product | Product category |
| Sales Method | Online, Outlet or In-store |
| Price per Unit | Selling price for one unit |
| Units Sold | Number of units sold |
| Cost per Unit | Cost of one unit to Adidas |

## How to run

```bash
pip install pandas openpyxl matplotlib
jupyter notebook Adidas_US_Sales_Analysis.ipynb
```

Or open the notebook in Google Colab and upload the Excel file when it asks for it.

## Tools

Python, pandas, matplotlib.

## Note

This is a practice project on a public dataset. It is not official Adidas reporting.
