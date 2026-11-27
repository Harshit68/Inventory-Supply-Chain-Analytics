# Project 5: Inventory & Supply Chain Analytics

**Goal:** monitor stock movements, flag products that need reordering, and measure how suppliers perform on delivery lead time.

**Data (2023–2024):**

| Table | Contents | Rows |
|---|---|---|
| InventoryTransactions | Stock movements (`In` / `Out`) by product and date | 5,000 |
| PurchaseOrders | Order date, delivery date, quantity, supplier, product | 1,500 |
| Products | Category, unit cost, reorder level | 15 |
| Suppliers | Supplier and lead-time target (days) | 8 |
| Calendar | Date table | |

`PurchaseOrders` and `InventoryTransactions` relate many-to-one to `Products`, and `PurchaseOrders` to `Suppliers`.

## DAX highlights
```dax
Inventory In  = CALCULATE ( SUM ( InventoryTransactions[Quantity] ), InventoryTransactions[Movement Type] = "In" )
Inventory Out = CALCULATE ( SUM ( InventoryTransactions[Quantity] ), InventoryTransactions[Movement Type] = "Out" )

Lead Time = DATEDIFF ( PurchaseOrders[Order Date], PurchaseOrders[Delivery Date], DAY )   -- calculated column
Average Lead Time = AVERAGE ( PurchaseOrders[Lead Time] )

Inventory Consumption Value = [Inventory Out] * MAX ( Products[Unit Cost] )
Product Rank = RANKX ( ALL ( Products ), [Inventory Consumption Value], , DESC )
```
The model also includes measures for current inventory, inventory value, stockout and low-stock product counts, inventory turnover ratio and days inventory outstanding (DIO), plus a calculated **Stock Status** column (Out of Stock / Low Stock / Healthy Stock) compared against each product's reorder level.

## Dashboard
KPI cards; Product Stock Levels; Inventory Trend by month; Reorder Alert Table; Supplier Performance (average lead time by supplier); Category Inventory Value (treemap); Stock Status Distribution (donut).

## Key findings
- Purchase-order lead time averages **10.9 days** across 1,500 orders (range 2 to 20 days).

## Files
- `Inventory_Supply_Chain_Analytics.pbix`
