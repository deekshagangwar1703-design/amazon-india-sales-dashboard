# Amazon India Sales Dashboard

**Student:** Deeksha Gangwar | **Tool used:** Excel / Google Sheets

## 1. Project overview
This interactive dashboard analyzes **10,000 e-commerce orders** across Amazon India from **January 2024 to August 2026** to address revenue concentration, profit margin stability, and order leakage from returns and cancellations. It is built for **e-commerce leadership, category managers, and operations teams** to monitor monthly trends, evaluate regional performance, and identify high-return product categories.

## 2. Dataset
- **Size & Date Range:** **10,000 rows × 13 original columns** (+ 5 derived columns), covering **January 2024 to August 2026**.
- **Sections Covered:**
  - **Overall Performance:** Total Sales (`₹ 15.58 Cr`), Total Profit (`₹ 3.32 Cr`), Profit Margin (`21.29%`), Total Orders (`10,000`), Units Sold (`24,926`), Average Order Value (`₹ 15,579`), and Monthly Sales & Profit Trends.
  - **Category & Product Performance:** Sales, profit, and unit volume across 5 product categories plus the Top 10 highest-grossing products.
  - **Order Status & Loss Analysis:** Order breakdown across Delivered (`81.47%`), Shipped (`8.68%`), Cancelled (`5.00%`), and Returned (`4.85%`) statuses.
  - **Payment, Fulfillment & Geography:** Revenue and profitability across payment methods, fulfillment channels (`Amazon FBA`, `Seller Flex`, `Merchant FBM`), and 10 Indian states.

## 3. Data preparation
- **Checks done:** Verified all `10,000` records for duplicate `Order_ID` entries (`0` duplicates found), audited missing values across all columns, and kept the original `Order_Date` column intact.
- **Fields I created:** Added 5 helper columns (`Month_Year`, `Year`, `Net_Sales_INR`, `Is_Returned`, `Is_Cancelled`) using formulas to group monthly trends and flag returned/cancelled transactions.
- **How I treated cancelled and returned orders:** In the raw dataset, `Profit_INR` is `₹ 0` for all **Cancelled** (`500`) and **Returned** (`485`) orders while `Total_Sales_INR` records gross demand. Gross KPIs track total order volume (`₹ 15.58 Cr`), `Net_Sales_INR` isolates fulfilled order revenue (`₹ 14.01 Cr`), and dedicated Return/Cancellation Rate KPIs measure operational leakage (`9.85%` combined).

## 4. KPI definitions
- **Total Sales (Gross):** `=SUM(Total_Sales_INR)` → **₹ 15.58 Cr**
- **Total Profit:** `=SUM(Profit_INR)` → **₹ 3.32 Cr**
- **Total Orders:** `=COUNTA(Order_ID)` → **10,000**
- **Total Units Sold:** `=SUM(Quantity)` → **24,926**
- **Average Order Value (AOV):** `=Total Sales / Total Orders` → **₹ 15,579**
- **Profit Margin %:** `=Total Profit / Total Sales` → **21.29%**
- **Return Rate %:** `=Returned Orders / Total Orders` → **4.85%**
- **Cancellation Rate %:** `=Cancelled Orders / Total Orders` → **5.00%**

## 5. Dashboard preview
<img width="1180" height="820" alt="IMG_6718" src="https://github.com/user-attachments/assets/3b8c83d7-9222-45b4-ac15-507974cf01cf" />



## 6. Key findings
1. **Electronics Drives Nearly Four-Fifths of Revenue:** **Electronics & Mobiles** generates **₹ 12.36 Cr** (**79.3%** of total sales) and **₹ 2.63 Cr** in profit (**21.29%** margin), making overall business revenue heavily dependent on high-ticket electronics rather than high-frequency everyday categories like Pantry & Groceries (**₹ 15.25 Lakh**).
2. **Nearly 10% of Orders Fail Due to Returns and Cancellations:** Combined returns (**4.85%**, `485` orders) and cancellations (**5.00%**, `500` orders) represent **9.85%** of all orders, resulting in **₹ 1.56 Cr** of unrealized gross sales (`₹ 79.61 Lakh` returned + `₹ 76.88 Lakh` cancelled) where profit drops to zero.
3. **Top Three Metro States Generate Nearly Half of National Sales:** **Maharashtra** (**₹ 2.96 Cr**, `1,840` orders), **Karnataka** (**₹ 2.44 Cr**, `1,515` orders), and **Delhi** (**₹ 2.23 Cr**, `1,444` orders) account for **49.0%** of total revenue, showing strong urban demand concentration compared to tier-2 states.

## 7. Recommendations
1. **Reduce Electronics Return Leakage Through Pre-Shipment Verification:** Introduce stricter quality checks, clearer product specification guides, and unboxing/installation support for top Electronics SKUs—addressing the **4.85%** return rate that erodes profit in our largest revenue category (**79.3%** of sales).
2. **Pre-Position Fast-Moving Inventory in Top Metro Fulfillment Hubs:** Allocate higher stock buffers of top Electronics and Home & Kitchen items to **Maharashtra, Karnataka, and Delhi** fulfillment centers to shorten delivery times and cut the **5.00%** cancellation rate across our **49.0%** core revenue markets.
3. **Bundle High-Margin Accessories and Home Goods at Checkout:** Offer cross-sell bundles pairing **Home & Kitchen** (`₹ 1.80 Cr` sales) and **Beauty & Personal Care** items with Electronics orders to diversify revenue beyond single high-ticket purchases.

## 8. How to use the dashboard
- **Interactive Filter Cells (`Dashboard` tab):**
  - **Filter Year (`Cell I4`):** Type `All`, `2024`, `2025`, or `2026` to filter all 8 dynamic KPI cards by year.
  - **Filter Category (`Cell J4`):** Type `All`, `Electronics & Mobiles`, `Home & Kitchen`, `Apparel & Fashion`, `Beauty & Personal Care`, or `Pantry & Groceries` to isolate category-level KPIs.

## 9. Limitations
- **Data Scope:** The dataset covers 10 sampled Indian states over 32 months (`Jan 2024 – Aug 2026`) and does not include customer repeat-purchase IDs, marketing spend, or granular return reason codes (e.g., damaged vs. wrong item).

