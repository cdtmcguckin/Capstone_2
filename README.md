# Capstone_2
A marketing manager for EmporiUm has asked me to compare sales in the two territories.

This project analyzes sample sales data for both Oregon and Maryland sales at EmporiUm. By using Python, I can identify each territory managers and stores, tracks monthly in-store revenue, ranks store performance, finds top rewards customers, breaks down transactions and revenue by product category, and ends with a recommendation on where to focus marketing in the next quarter.

## About the Data

Store sales data from January 2022 to December 2025. This project looks at two sales territories:

- **Jim Heck:** Colorado (18 stores)
- **Shruti Reddy:** Maryland (9 stores)

## Files

| File | What it contains |
|---|---|
| `StoreSales.csv` | Every sale: date, store, rewards ID, product and amount |
| `StoreDetail.csv` | Store location, state, territory manager and region |
| `Products.csv` | Product names and their category |
| `ProductCategories.csv` | Category and subcategory names |
| `customer_list.csv` | Rewards program customers (names, emails, signup dates) |

## How the Files Connect

- `StoreSales` and `StoreDetail` share **Store ID**
- `StoreSales` and `Products` share **Prod Num**
- `Products` and `ProductCategories` share **CategoryID**
- `StoreSales` (**RewardsID**) and `customer_list` (**cust_id**) match rewards customers to their sales

https://1drv.ms/v/c/f8a88935d60f83bd/IQADAkMBfbPcS4l_dt7YT-t-AQcee3eCUjiw2REqXPwfv2U?e=9f3xoe
