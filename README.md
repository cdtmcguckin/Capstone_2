# Capstone_2
A marketing manager for EmporiUm has asked me to compare sales in the two territories.

This project analyzes sample sales data for both Oregon and Maryland sales at EmporiUm. By using Python, I can identify each territory managers and stores, tracks monthly in-store revenue, ranks store performance, finds top rewards customers, breaks down transactions and revenue by product category, and ends with a recommendation on where to focus marketing in the next quarter.

| Territory Manager | State | Region | Stores |
|---|---|---|---|
| Jim Heck | Colorado | West | 18 (IDs 701-718) |
| Shruti Reddy | Maryland | Northeast | 9 (IDs 731-739) |

For these two states the data has **135,964 transactions** and **$17.86M in revenue**.

## Files

| File | Rows | Delimiter | Description |
|---|---|---|---|
| `StoreSales.csv` | 335,129 | comma | One row per transaction (all 111 stores) |
| `StoreDetail.csv` | 111 | comma | One row per store, with location, state, territory manager, region and region director |
| `Products.csv` | 669 | comma | One row per product, with its category and subcategory |
| `ProductCategories.csv` | 52 | comma | Category and subcategory lookup (6 categories) |
| `customer_list.csv` | 521 | pipe (`\|`) | Rewards program customers |

## Columns

**StoreSales.csv:** `Transaction Date` (text, M/D/YYYY), `Store ID`, `RewardsID` (blank for non-rewards sales), `Prod Num`, `Sale Amount`

**StoreDetail.csv:** `Store Location`, `State`, `Store ID`, `Territory Manager`, `Region`, `Region Director`

**Products.csv:** `Prod Num`, `Product`, `CategoryID`, `SubcategoryID`

**ProductCategories.csv:** `CategoryID`, `Category`, `SubcategoryID`, `Subcategory`

**customer_list.csv:** `cust_id`, `date` (signup date), `time`, `name`, `email`, `phone`, `sms-opt-out ` (Y/N)

Product categories: Technology & Accessories, Textbooks, Apparel and Merchandise, Art Supplies, Books (General), Stationery and Supplies.

## How the files connect

```
StoreSales.Store ID   -> StoreDetail.Store ID
StoreSales.Prod Num   -> Products.Prod Num
Products.CategoryID   -> ProductCategories.CategoryID
StoreSales.RewardsID  -> customer_list.cust_id
```

Every store ID and product number in the sales data matches its lookup table, with no unmatched records.

## Data notes

- **Customer file format:** `customer_list.csv` is pipe-delimited, so read it with `sep="|"`. The last column name has a trailing space (`"sms-opt-out "`).
- **RewardsID type:** It loads as a decimal (like `357.0`) because many rows are blank. Convert it to a whole number before matching to `cust_id`.
- **Rewards coverage:** Only about 10% of transactions have a `RewardsID` (34,943 of 335,129 across all stores; 14,206 in Colorado and Maryland). Customer-level analysis covers only those sales.
- **Dates:** `Transaction Date` loads as text, so convert it with `pd.to_datetime()` before grouping by month or year.
- **Categories file:** Each category repeats on several rows (one per subcategory), and one `SubcategoryID` appears twice. Merge on `CategoryID` only, after `.drop_duplicates()` on `CategoryID` and `Category`, to avoid duplicating sales rows.
- **Customers have no state:** `customer_list.csv` has no location, so customers can only be placed in a territory by where they shopped. All 521 customers shopped in both territories.
- **Duplicate customers:** 7 email addresses appear twice under different IDs (for example, Walter White is ID 11 and 452). Signups run from January 2023 to July 2024, with none in 2025.
- **North Harford (Store 736):** It accounts for about $8.7M, roughly 76% of Maryland revenue and about 15 times the next-best Maryland store. Check this before drawing conclusions about Maryland.
- **Repeated monthly totals:** Several months have identical totals (for example, August 2023 and July 2024), and 2023 and 2024 look nearly identical overall. This may mean copied records, and it has not been confirmed.
