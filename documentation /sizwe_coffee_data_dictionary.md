## Sizwe Coffee — Data Dictionary
Generated from `generate_sizwe.py` (seed 20260809).
Period covered: 1 July 2023 – 30 June 2025.
All amounts in ZAR. Every table ties back to the Sizwe Coffee fact file.

Tables
|Table |	Rows | Columns
| --- | --- | ---
|`sizwe_ar_ledger.csv` |	48,144 |	8 
|`sizwe_chart_of_accounts.csv` |	43 |	5 
|`sizwe_cost_centres.csv` |	13 |	4 
|`sizwe_customers.csv` |	1,400	| 9 
|`sizwe_gl_transactions.csv` |	102,003 |	10 
|`sizwe_products.csv` |	23 |	7 
|`sizwe_rep_visits.csv` |	9,400 |	5 
|`sizwe_reps.csv` |	18 |	5
|`sizwe_sales_lines.csv` |	168,172	| 8
|`sizwe_sales_orders.csv`	| 48,144 | 7
|`sizwe_trade_promotions.csv` |	640	| 7

---
Columns

---
sizwe_ar_ledger
|Column	| Type | Example
| --- | --- | ---
|`customer_id` |	str |	C-00645
|`invoice_no` |	str |	INV-100001
|`invoice_date` |	str |	2023-07-01
|`due_date` | str |	2023-07-31
|`invoice_amount` |	float64 |	12330.29
|`amount_settled`	| float64 |	12330.29
|`settlement_date` |	str |	2023-07-02
|`payment_terms` |	int64	| 30

---

sizwe_chart_of_accounts
|Column |	Type |	Example
| --- | --- | ---
|`account_code` |	int64	1000
|`account_name` | str |	Bank
|`account_type`	| str |	Asset
|`reporting_line`	|str | Current Assets
|`is_active` | bool	| True

---

sizwe_cost_centres
|Column	| Type |	Example
| --- | --- | ---
|`cost_centre` |	str |	CC-100
|`description` |	str	| Executive and Admin
|`function` |	str |	Executive
|`headcount` |	int64 |	31

---

sizwe_customers
|Column	| Type | Example
| --- | --- | ---
|`customer_id` |	str |	C-00001
|`trading_name` | str |	Halvane Retail Group
|`channel` |str	| Wholesale
|`segment` | str |Grocery Chain
|`province`	| str |	Western Cape
|`credit_limit` |	int64 |	6000000
|`payment_terms` |	int64	| 60
|`onboarded_date` |	str | 2016-03-14
|`rep_id` |	str |	R-001

---

sizwe_gl_transactions
|Column	| Type | Example
| --- | --- | ---
|`transaction_id` |	str	| GL-0000001
|`transaction_date` |	str	| 2023-07-01
|`period` |	str |	2023-07
|`account_code` |	int64	| 1100
|`cost_centre` | str | CC-410
|`description` | str | Sales invoiced
|`debit` | float64 | 543959.48
|`credit` | float64	| 0.0
|`journal_ref` | str | SJ-20230701-S
|`source_module` | str | Sales

sizwe_products
|Column	| Type |	Example
| --- | --- | ---
|`sku` | str |	SZ-001
|`product_name`	| str |	House Blend 250g
|`product_line` |	str |	House Blend
|`pack_size` |	str |	250g
|`list_price` |	float64	| 62.91
|`unit_cost` | float64 |	35.78
|is_active` |	bool | True

---

sizwe_rep_visits
|Colum | Type	| Example
| --- | --- | ---
|`visit_id` |	str |	VS-000001
|`rep_id` |	str	| R-014
|`customer_id` | str | C-00203
|`visit_date`| str | 2024-10-26
|`outcome` | str | Follow-up required

sizwe_reps
|Column |	Type | Example
| --- | --- | ---
|`rep_id` |	str |	R-001
|`rep_name` |	str |	Kagiso Mkhize
|`territory` | str | Gauteng North
|`hire_date` | str | 2021-02-23
|`target_monthly` |	int64	| 2000000

sizwe_sales_lines
|Column	| Type |	Example
| --- | --- | ---
|`order_id` |	str |	SO-000001
|`line_no` | int64 |	1
|`sku` | str |	SZ-021
|`units` | int64 |	2765
|`unit_price` | float64	| 60.05
|`discount_pct` | float64	| 0.08
|`line_revenue` |	float64	| 152751.12
|`cogs` |	float64	| 92956.82

sizwe_sales_orders
|Column	| Type | Example
| --- | --- | ---
|`order_id` |	str |	SO-000001
|`customer_id` | str | C-00001
|`order_date`	| str |	2023-07-02
|`delivery_date` | str | 2023-07-06
|`rep_id` |	str	| R-001
|`channel` | str	| Wholesale
|`status` |	str |	Delivered

sizwe_trade_promotions
|Column |	Type | Example
| --- | --- | ---
|`promo_id` |	str	| PR-00001
|`customer_id` |	str |	C-00061
|`sku` |	str |	SZ-013
|`start_date` |	str	| 2023-12-29
|`end_date` |	str	| 2024-02-09
|`mechanic` |	str	| Volume rebate
|`cost`	| float64 |	12222.0
