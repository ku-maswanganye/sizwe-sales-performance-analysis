## Sizwe Coffee — Data Dictionary
Generated from `generate\_sizwe.py` (seed 20260809).
Period covered: 1 July 2023 – 30 June 2025.
All amounts in ZAR. Every table ties back to the Sizwe Coffee fact file.

Tables
Table	Rows	Columns
`sizwe\_ar\_ledger.csv`	48,144	8
`sizwe\_chart\_of\_accounts.csv`	43	5
`sizwe\_cost\_centres.csv`	13	4
`sizwe\_customers.csv`	1,400	9
`sizwe\_gl\_transactions.csv`	102,003	10
`sizwe\_products.csv`	23	7
`sizwe\_rep\_visits.csv`	9,400	5
`sizwe\_reps.csv`	18	5
`sizwe\_sales\_lines.csv`	168,172	8
`sizwe\_sales\_orders.csv`	48,144	7
`sizwe\_trade\_promotions.csv`	640	7

---
Columns
sizwe_ar_ledger
Column	Type	Example
`customer\_id`	str	C-00645
`invoice\_no`	str	INV-100001
`invoice\_date`	str	2023-07-01
`due\_date`	str	2023-07-31
`invoice\_amount`	float64	12330.29
`amount\_settled`	float64	12330.29
`settlement\_date`	str	2023-07-02
`payment\_terms`	int64	30
sizwe_chart_of_accounts
Column	Type	Example
`account\_code`	int64	1000
`account\_name`	str	Bank
`account\_type`	str	Asset
`reporting\_line`	str	Current Assets
`is\_active`	bool	True
sizwe_cost_centres
Column	Type	Example
`cost\_centre`	str	CC-100
`description`	str	Executive and Admin
`function`	str	Executive
`headcount`	int64	31
sizwe_customers
Column	Type	Example
`customer\_id`	str	C-00001
`trading\_name`	str	Halvane Retail Group
`channel`	str	Wholesale
`segment`	str	Grocery Chain
`province`	str	Western Cape
`credit\_limit`	int64	6000000
`payment\_terms`	int64	60
`onboarded\_date`	str	2016-03-14
`rep\_id`	str	R-001
sizwe_gl_transactions
Column	Type	Example
`transaction\_id`	str	GL-0000001
`transaction\_date`	str	2023-07-01
`period`	str	2023-07
`account\_code`	int64	1100
`cost\_centre`	str	CC-410
`description`	str	Sales invoiced
`debit`	float64	543959.48
`credit`	float64	0.0
`journal\_ref`	str	SJ-20230701-S
`source\_module`	str	Sales
sizwe_products
Column	Type	Example
`sku`	str	SZ-001
`product\_name`	str	House Blend 250g
`product\_line`	str	House Blend
`pack\_size`	str	250g
`list\_price`	float64	62.91
`unit\_cost`	float64	35.78
`is\_active`	bool	True
sizwe_rep_visits
Column	Type	Example
`visit\_id`	str	VS-000001
`rep\_id`	str	R-014
`customer\_id`	str	C-00203
`visit\_date`	str	2024-10-26
`outcome`	str	Follow-up required
sizwe_reps
Column	Type	Example
`rep\_id`	str	R-001
`rep\_name`	str	Kagiso Mkhize
`territory`	str	Gauteng North
`hire\_date`	str	2021-02-23
`target\_monthly`	int64	2000000
sizwe_sales_lines
Column	Type	Example
`order\_id`	str	SO-000001
`line\_no`	int64	1
`sku`	str	SZ-021
`units`	int64	2765
`unit\_price`	float64	60.05
`discount\_pct`	float64	0.08
`line\_revenue`	float64	152751.12
`cogs`	float64	92956.82
sizwe_sales_orders
Column	Type	Example
`order\_id`	str	SO-000001
`customer\_id`	str	C-00001
`order\_date`	str	2023-07-02
`delivery\_date`	str	2023-07-06
`rep\_id`	str	R-001
`channel`	str	Wholesale
`status`	str	Delivered
sizwe_trade_promotions
Column	Type	Example
`promo\_id`	str	PR-00001
`customer\_id`	str	C-00061
`sku`	str	SZ-013
`start\_date`	str	2023-12-29
`end\_date`	str	2024-02-09
`mechanic`	str	Volume rebate
`cost`	float64	12222.0
