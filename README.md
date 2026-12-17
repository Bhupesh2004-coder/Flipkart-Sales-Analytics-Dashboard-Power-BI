# Flipkart Orders Dashboard (Power BI)

A Power BI dashboard looking at 500 Flipkart orders from 2018 (`1,500` item rows across `19` Indian states). It tracks total sales, profit, items sold, payment methods, top cities, top customers, and monthly trends.

## Quick Numbers (Jan – Dec 2018)

| Metric | Value | Notes |
| --- | --- | --- |
| **Total Sales** | ₹4,37,771 (₹438K) | Across 500 distinct orders |
| **Total Profit** | ₹36,963 (₹37K) | ~8.4% overall profit margin |
| **Total Quantity** | 5,615 units | ~11.2 units and 3 items per order |
| **True Avg Order Size** | ₹875.54 | `₹4,37,771 ÷ 500 orders` *(see known issues below)* |
| **Categories** | 3 | Electronics, Clothing, Furniture |
| **Sub-Categories** | 17 | Across 336 customer names |

## What I Found in the Data

1. **1 in 3 orders lost money:** Items that made money earned **₹75,042**, but 529 losing item rows wiped out **₹38,079** of that. Stopping those losses matters more than just chasing more orders.
2. **Early months carried the year:** **January to March** brought in **₹25,942** in profit—about **70%** of the whole year's profit. **November** was the best single month (**₹10,253**), while **May (-₹3,730)**, **July (-₹2,138)**, **September (-₹1,399)**, and **December (-₹1,604)** ended in a loss.
3. **Best and worst products:** **Printers (₹8,606)**, **Bookcases (₹6,516)**, and **Sarees (₹4,057)** made the most profit. Five sub-categories lost money overall: **Furnishings (-₹806)**, **Electronic Games (-₹644)**, **Kurti (-₹401)**, **Skirt (-₹315)**, and **Leggings (-₹130)**.
4. **COD brings sales, Credit Cards bring profit:** **Cash on Delivery (COD)** had the highest sales (**₹1,55,181**), but **Credit Cards** made the most profit (**₹12,612** at a **14.5%** margin). **UPI** had the lowest margin at **4.8%**.
5. **Big sales in Mumbai, tiny profit:** **Indore (₹6,763 profit)** and **Pune (₹6,160 profit)** did great. **Mumbai** had **₹58,886** in sales, yet made only **₹803** in profit because Electronics lost **-₹1,808** there. **Rajasthan (-₹323)** and **Hyderabad (-₹280)** lost money overall.
6. **Top spenders weren't always profitable:** **Harivansh** spent the most (**₹9,902** in one order) but ended at **-₹157** profit. Meanwhile, **Madan Mohan** (**₹7,766** sales) brought in **+₹2,166** profit.

## Data Model & Dashboard Structure

The `.pbix` file (`Flipkart_Order_Dashboard.pbix`) uses two main tables joined in a many-to-one relationship on `Order ID`:

1. **`Flipkart_orders`** (`500` rows): `Order ID`, `Order Date`, `CustomerName`, `State`, `City`, and calculated column `Quarter_Display`
2. **`Flipkart_details`** (`1,500` rows): `DetailID`, `Order ID`, `Amount`, `Profit`, `Quantity`, `Category`, `Sub_Category`, `PaymentMode`, calculated column `Average Price` (`Amount / Quantity`), and measure `Total Amount`

### Visuals on Page 1

1. **KPI Cards + Sparklines:** Total Amount, Total Profit, Total Quantity, and Total AOV
2. **Sales by State:** Top 4 states by sales
3. **Payment Methods:** Donut chart showing sales share by payment mode
4. **Profit by Sub-Category:** Top 5 sub-categories by profit
5. **Sales by Category:** Donut chart across Electronics, Clothing, and Furniture
6. **Top Customers:** Top 4 customers by sales
7. **Profit by Month:** Monthly profit trend line
8. **Quarter Slicer:** Filters the report by `Quarter_Display` (`January - March`, `April - June`, `July - September`, `October - December`)

## Known Issues to Fix in the `.pbix`

1. **AOV card shows `₹121K` instead of `₹876`:** The dashboard sums the row-level `Average Price` column (`SUM(Amount / Quantity)`) across all 1,500 rows. Replace it with a proper DAX measure:
   ```dax
   True AOV = DIVIDE(
       SUM(Flipkart_details[Amount]),
       DISTINCTCOUNT(Flipkart_orders[Order ID])
   )
   ```
2. **Label typo:** The quantity KPI label reads `"Total Quality"` instead of `"Total Quantity"`.
3. **Chart heading mismatch:** The top-right bar chart is titled `"Profit by Category"` even though it plots the top 5 `Sub_Category` values.
4. **Sparkline metric:** All four header sparklines plot `Sum(Profit)` over the top 5 days by amount rather than each card's own metric.

## How to Open

1. Download `Flipkart_Order_Dashboard.pbix` from this repo.
2. Open it in **Power BI Desktop**.
3. The data is already cached inside the `.pbix` file, so all visuals work out of the box. *(If you want to refresh the data from CSVs, update the local file paths in Power Query under **Transform data**.)*

## Files

- `Flipkart_Order_Dashboard.pbix` — Power BI Desktop report file
- `Insights.pdf` — 3-page plain-English insights report with charts
- `Flipkart_Details` — Dataset 1
- `Flipkart_Order` — Dataset 2
- `README.md` — Project summary
