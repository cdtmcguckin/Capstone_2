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
