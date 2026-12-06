# Coffee Sales Analysis

An Excel dashboard that turns two years of coffee shop transactions into a one-page sales review: revenue and order volume, the product mix, how customers pay, and how sales move across the year.

Built to answer a simple operational question: **what actually sells, and how do people pay for it?**

![Coffee sales dashboard](images/coffee-sales-dashboard.jpg)

## Key numbers

| Metric | 2024 | 2025 |
| --- | --- | --- |
| Sales | 85,831 | 36,441 |
| Orders | 2,693 | 1,203 |
| Average order value | 31.9 | 30.3 |

## What the analysis found

1. **Card is the business.** 96% of payments are card and 4% cash. Cash handling is close to irrelevant to the operation, and card fees are a real line to negotiate.
2. **Milk-based espresso carries the menu.** Latte is the top product by sales, followed by Americano with Milk, Cappuccino, Americano and Hot Chocolate. The plain Americano sits below the milky versions, which says what the regulars actually order.
3. **Basket size is stable.** Average order value is 31.9 in 2024 and 30.3 in 2025. Customers spend about the same per visit in both years, so the lever is visits, not price.
4. **Two peaks and one trough.** March and February are the strongest months of the year and July is the weakest, which is what staffing and stock planning should follow.

## Data

Transaction-level coffee shop sales for 2024 and 2025: order date, product, quantity, sales value and payment method. The menu covers espresso drinks (Americano, Americano with Milk, Cappuccino, Cortado, Espresso), cocoa and hot chocolate.

## How it was built

- **Power Query** — cleaned and combined the two years of transactions, typed the date and value columns, and split product and payment attributes.
- **Power Pivot** — a small model with the sales table and product and date lookups.
- **Pivot tables and charts** — KPI cards for sales and orders per year, sales by month, top products, payment split, plus a coffee-type slicer that filters the whole page.
- **Design** — one dark-theme dashboard sheet, sized to be read in a single screen without scrolling.

## What is in this repository

- `images/coffee-sales-dashboard.jpg` — the dashboard.
- The Excel workbook is not committed here.

## Tools

Excel · Power Query · Power Pivot · Pivot Tables · Pivot Charts
