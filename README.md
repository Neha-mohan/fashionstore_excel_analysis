# Fashion Store Analysis (Excel Dashboard)

## Overview
An Excel analysis of 1,500 raw fashion e-commerce orders (January 2025 to December 2026). The project cleans messy order data, standardizes inconsistent text entries, and turns the result into KPIs, Pivot Tables and an interactive report that shows which categories, products and cities drive sales and how orders end up (delivered, returned, cancelled).

## Business Questions
- How much did the store sell, and what is the average order value?
- Which categories and products bring in the most sales?
- Which cities and payment methods contribute the most?
- What share of orders are delivered, returned or cancelled?
- How long do deliveries take, and how do customers rate the service?

## Data Cleaning
The raw data had inconsistent text, duplicates and missing values. I cleaned it in Excel before analysis:

| Issue in raw data | Result after cleaning |
|---|---|
| 25 spelling and case variants of Category | 5 clean categories |
| 24 variants of City | 12 cities |
| 23 variants of Payment Method | 6 payment methods |
| 18 variants of Delivery Status | 5 statuses |
| Duplicate records and rows with missing Order IDs | 27 rows removed (1,500 to 1,473 rows) |
| Unused columns (such as Rider ID, Warehouse, Legacy Notes) | Removed to keep a focused working table |
| No sales amount | Created a Sales column = Quantity x Unit Price x (1 - Discount %) |

## Dataset
| Item | Detail |
|---|---|
| Sheets | `Raw_Data` (original), `Working_data` (cleaned) |
| Size | 1,473 cleaned orders, 343 customers, 15 products, 5 categories |
| Period | January 2025 to December 2026 |
| Key columns | Order_ID, Order_Date, Customer_ID, City, State, Product_Name, Category, Size, Quantity, Unit_Price, Discount_Percent, Sales, Payment_Method, Delivery_Status, Delivery_Time_Days |

## Key Insights
- **Overall:** about ₹3.22M in sales from 1,473 orders and 343 customers, with an average order value of about ₹2,185.
- **Top categories:** Foot Wear (₹1.02M, 31.8%) and Clothing (₹935K, 29.0%) bring in about 61% of sales. Jewellery is the smallest at 8.7%.
- **Top products:** Formal Loafers (₹502K), Cotton Saree (₹380K) and Running Sneakers (₹375K) lead sales.
- **Cities:** Chennai is the top city (₹349K, 11.0%), followed by Coimbatore, Kolkata, Jaipur and Bengaluru.
- **Payments:** Credit Card (20.8%) and Cash On Delivery (19.5%) are the most used methods.
- **Order outcomes:** only about 18% of orders are marked Delivered. Returned (about 22%) and Cancelled (about 20%) orders together make up more than 40% of orders.
- **Service quality:** average delivery time is about 3.9 days and the average customer rating is about 3.7 out of 5.

## Recommendations
- Investigate the reasons behind returns and cancellations, since they affect more than 40% of orders.
- Focus stock and promotions on Foot Wear and Clothing, and test new offers to grow Jewellery.
- Improve delivery speed and service to lift the average rating of 3.7.

## Tools and Skills Used
- Microsoft Excel: data cleaning, Pivot Tables, Pivot Charts, Slicers
- Data standardization, duplicate removal and handling missing values
- KPI and dashboard design

## Workbook Structure
| Sheet | Purpose |
|---|---|
| Raw_Data | Original 1,500 order records |
| Working_data | Cleaned data (1,473 rows) with the Sales column |
| KPIs | Total Sales, Total Orders, Total Customers, Average Customer Rating, Average Delivery Time, Average Order Value |
| PIVOT_TABLE | Pivot Tables used for the analysis |
| REPORT | Final dashboard with charts and slicers |

## Note on the Data
Total sales include orders of every status (Delivered, Returned, Cancelled, In Transit, Processing). Sales from Delivered orders alone are about ₹563K.

## Preview
![Dashboard](images/02_report.png)
![KPIs](images/01_kpi.png)

## How to Use
1. Download the Excel file from the `excel` folder.
2. Open it in Microsoft Excel on a computer (slicers need the desktop app).
3. Go to the REPORT sheet and click the slicers to filter the dashboard.
