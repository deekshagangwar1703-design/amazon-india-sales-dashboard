# Amazon India Sales & Profit Performance Dashboard

## 1. Project Overview
This interactive dashboard analyzes **10,000 e-commerce orders** across Amazon India from **January 2024 to August 2026** to help leadership track revenue growth, category profitability, order leakage from returns/cancellations, and regional demand.

- **Target Audience:** E-Commerce Business Leadership & Category Managers
- **Tool Used:** Microsoft Excel / Google Sheets (`.xlsx`)
- **Dataset Size:** 10,000 rows × 13 original columns (+ 5 derived columns)

## 2. Data Preparation & KPI Definitions
### Data Checks Performed
- Verified row count (`10,000` order records) and checked for duplicate `Order_ID` entries (0 duplicates found).
- Audited missing values across all columns and preserved the original `Order_Date` column intact.
- Created 5 derived helper columns (`Month_Year`, `Year`, `Net_Sales_INR`, `Is_Returned`, `Is_Cancelled`) to support time-series grouping and loss analysis.

### Handling of Cancelled & Returned Orders
- In the raw dataset, `Profit_INR` is `₹ 0` for all **Cancelled** (`500` orders) and **Returned** (`485` orders) transactions, while `Total_Sales_INR` records gross order value.
- Gross KPIs track total order demand (`₹ 15.58 Cr`), while `Net_Sales_INR` isolates fulfilled order revenue (`₹ 14.01 Cr`) and dedicated Return/Cancellation Rate KPIs track operational leakage.

### Core KPI Formulas
- **Total Sales (Gross):** `=SUM(Total_Sales_INR)` → **₹ 15.58 Cr**
- **Total Profit:** `=SUM(Profit_INR)` → **₹ 3.32 Cr**
- **Total Orders:** `=COUNTA(Order_ID)` → **10,000**
- **Total Units Sold:** `=SUM(Quantity)` → **24,926**
- **Average Order Value (AOV):** `=Total Sales / Total Orders` → **₹ 15,579**
- **Profit Margin %:** `=Total Profit / Total Sales` → **21.29%**
- **Return Rate %:** `=Returned Orders / Total Orders` → **4.85%**
- **Cancellation Rate %:** `=Cancelled Orders / Total Orders` → **5.00%**

## 3. Dashboard Preview
![Amazon India Sales & Profit Dashboard](Screenshots/EXACT_FILENAME_HERE)

## 4. Key Insights & Findings
1. **Electronics Dominates Revenue & Profit:** **Electronics & Mobiles** generates **₹ 12.36 Cr** (**79.3%** of total sales) and **₹ 2.63 Cr** in profit (**21.29%** margin), followed by **Home & Kitchen** (**₹ 1.80 Cr** sales, **₹ 38.15 Lakh** profit).
2. **Strong Overall Fulfilment & Margin Stability:** Out of 10,000 orders, **81.44%** (`8,144`) are Delivered and **8.68%** (`868`) are Shipped, maintaining a healthy **21.29%** overall profit margin across the 2024–2026 period.
3. **Nearly 10% Order Leakage from Returns & Cancellations:** Combined returns (**4.85%**, `485` orders) and cancellations (**5.00%**, `500` orders) account for **9.85%** of total order volume—representing **₹ 1.56 Cr** in unrealized gross sales (`₹ 79.61 Lakh` returned + `₹ 76.88 Lakh` cancelled).
4. **Top 3 States Drive Nearly Half of National Sales:** **Maharashtra** (**₹ 2.96 Cr**, `1,838` orders), **Karnataka** (**₹ 2.44 Cr**, `1,515` orders), and **Delhi** (**₹ 2.23 Cr**, `1,441` orders) lead all 10 states, together contributing **49.0%** of total revenue.
5. **High-Ticket Electronics Lead Product Revenue:** Flagship smartphones, laptops, and appliances dominate the Top 10 products list due to high unit prices compared to Pantry & Groceries (**₹ 15.25 Lakh** total sales across `987` orders).

## 5. Business Recommendations
1. **Target Return Reduction in High-Value Electronics:** Introduce pre-shipment quality checks, clearer product specification guides, and installation support for top Electronics SKUs to reduce the **4.85%** return rate and recover lost margin.
2. **Expand Regional Inventory in Top Metro Hubs:** Pre-position fast-moving Electronics and Home & Kitchen inventory in **Maharashtra, Karnataka, and Delhi** fulfillment centers to speed up delivery and cut the **5.00%** cancellation rate.
3. **Cross-Sell High-Margin Accessories & Home Goods:** Bundle **Home & Kitchen** and **Beauty & Personal Care** items during checkout for Electronics buyers to grow order frequency without relying solely on high-ticket items.

## 6. How to Use the Interactive Filters
- On the **`Dashboard`** tab, use cells **`I4` (Filter Year)** and **`J4` (Filter Category)** to dynamically recalculate all 8 KPI cards:
  - **Filter Year (`I4`):** Enter `All`, `2024`, `2025`, or `2026`.
  - **Filter Category (`J4`):** Enter `All`, `Electronics & Mobiles`, `Home & Kitchen`, `Fashion & Apparel`, `Beauty & Personal Care`, or `Books & Media`.

## 7. Limitations & Future Scope
- **Dataset Scope:** Covers 10 sampled Indian states over 32 months (`Jan 2024 – Aug 2026`) without customer-level repeat purchase IDs or marketing acquisition cost data.
- **Future Enhancements:** Adding customer cohort retention metrics, granular return reason codes, and delivery SLA turnaround times would enable deeper operational root-cause analysis.
-
