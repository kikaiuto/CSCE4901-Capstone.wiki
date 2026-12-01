Written Monday 2026-11-30. Which Sprint 3 tasks have a backend endpoint behind them today, and which are still built on fixtures.

## Endpoints the frontend uses

| Endpoint | Returns | Used by |
| --- | --- | --- |
| `GET /api/inventory/products/{id}/health` | `quantity` (available, meaning on hand minus committed), `safety_stock_threshold`, `status` (`HEALTHY`, `LOW_STOCK`, `OUT_OF_STOCK`), `suggested_restock_quantity` | S-05 Available tile, status, reorder hint |
| `GET /api/home/dashboard/inventory` | `total_products`, `on_hand_units`, `available_units`, `inventory_value`, `low_stock_products`, `out_of_stock_products` | S-02 Home inventory row |

`/health` is a snapshot of today. It has no history, so it cannot draw the stock chart by itself.

## Sprint 3 tasks against the backend

| Task | Backend today | Frontend today |
| --- | --- | --- |
| S3-INV-01 stock chart from the ledger | `InventoryService.get_ledger` exists in the contract, but no HTTP route | Chart and ledger table read a fixture shaped exactly like `LedgerRow`, labelled "Sample data" |
| S3-INV-02 safety line, forecast band, stockout window | Safety line: live from `/health`. Forecast: the `forecasting` addon has no endpoint | Safety line live, forecast band on its fixture |
| S3-INV-03 open documents list | No endpoint | Fixture |
| S3-AIX-01 Home work queue | No queue endpoint from any track | Fixture |
| S-02 metric strip | Inventory KPIs only | Live inventory row added; revenue, margin, orders, receivables still on fixtures |

## What would unblock the rest

1. **Inventory:** `GET /api/inventory/products/{id}/ledger` over the existing `get_ledger`. On the frontend the swap is one hook, `addons/inventory/hooks/useStockHistory.ts`.
2. **Forecasting:** any forecast endpoint for one product, so the S-05 band can leave its fixture. If it does not land by Dec 3, carry list item 2 applies: a flat reorder line instead of the band.
3. **Every track:** queue rows for S3-AIX-01 (Confirm, Reorder, Receive, Fix).

## Fixed in PR #33

- `/health` returned a 500 when a product was over-committed (available below zero). It now returns `OUT_OF_STOCK`.
- The frontend role matrix showed three roles screens the backend refuses. It now matches the backend read guards: Accounting has no Inventory access, the Inventory role has no Sales access, and Purchasing has no Accounting access. If any of these should have access, widen the backend guard first.

## Merge order

1. PR #32, Sprint 2 frontend
2. PR #33, this work

Both target `main`. Merge #32 first.
