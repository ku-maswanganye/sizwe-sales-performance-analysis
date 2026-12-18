## 💰 Profitability measures

**Total GL Transactions**:
```dax
Total GL Transactions =
COUNTROWS(fact_gl_transactions)
```
**Total GL Accounts**:
```dax
Total GL Accounts =
DISTINCTCOUNT(fact_gl_transactions[account_code])
```
**Total Active GL Accounts **:
```dax
Total Active GL Accounts =
CALCULATE(
    DISTINCTCOUNT(dim_chart_of_accounts[account_code]),
    dim_chart_of_accounts[is_active] = TRUE()
)
```
**Total GL Expenses**:
```dax
Total GL Expenses =
CALCULATE(
    [Total Debits] - [Total Credits],
    dim_chart_of_accounts[account_type] = "expense"
)
```
**Total GL Revenue**:
```dax
Total GL Revenue =
CALCULATE(
    [Total Credits] - [Total Debits],
    dim_chart_of_accounts[account_type] = "revenue"
)
```
**Toatl GL Assets**:
```dax
Total GL Assets =
CALCULATE(
    [Total Debits] - [Total Credits],
    dim_chart_of_accounts[account_type] = "asset"
)
```
**Total GL Liabilities**:
```dax
Total GL Liabilities =
CALCULATE(
    [Total Credits] - [Total Debits],
    dim_chart_of_accounts[account_type] = "liability"
)
```
**Total GL Equity**:
```dax
Total GL Equity =
CALCULATE(
    [Total Credits] - [Total Debits],
    dim_chart_of_accounts[account_type] = "equity"
)
```
**Total GL Cost of Sales**:
```dax
Total GL Cost of Sales =
CALCULATE(
    [Total Debits] - [Total Credits],
    dim_chart_of_accounts[reporting_line] = "cost of sales"
)
```
**Total GL Cost of Sales**:
```dax
Total GL Cost of Sales =
CALCULATE(
    [Total Debits] - [Total Credits],
    dim_chart_of_accounts[reporting_line] = "Cost of Sales"
)
```
**Total GL Operating Expenses**:
```dax
Total GL Operating Expenses =
CALCULATE(
    [Total Debits] - [Total Credits],
    dim_chart_of_accounts[reporting_line] = "Operating Expenses"
)
```
**Total GL Finance Costs**:
```dax
Total GL Finance Costs =
CALCULATE(
    [Total Debits] - [Total Credits],
    dim_chart_of_accounts[account_code] = "7000"
)
```
**Total GL Foreign Exchange Gain/Loss**:
```dax
Total GL Foreign Exchange Gain/Loss =
CALCULATE(
    [Total Credits] - [Total Debits],
    dim_chart_of_accounts[account_code] = "7100"
)
```
**Total GL Profit Before Tax**:
```dax
Total GL Profit Before Tax =
[Total GL Revenue]
    - [Total GL Cost of Sales]
    - [Total GL Operating Expenses]
    - [Total GL Finance Costs]
    + [Total GL Foreign Exchange Gain/Loss]
```
**Total GL Profit Margin %**:
```dax
Total GL Profit Margin % =
DIVIDE(
    [Total GL Profit Before Tax],
    [Total GL Revenue],
    0
)
```
**Total GL Gross Profit**:
```dax
Total GL Gross Profit =
[Total GL Revenue] - [Total GL Cost of Sales]
```
**Total GL Gross Profit Margin %**:
```dax
Total GL Gross Profit Margin % =
DIVIDE(
    [Total GL Gross Profit],
    [Total GL Revenue],
    0
)
```
**Total GL Operating Profit**:
```dax
Total GL Operating Profit =
[Total GL Gross Profit] - [Total GL Operating Expenses]
```
**Total GL Operating Profit Margin %**:
```dax
Total GL Operating Profit Margin % =
DIVIDE(
    [Total GL Operating Profit],
    [Total GL Revenue],
    0
)
```
**Operating Expenses % of Revenue**:
```dax
Operating Expenses % of Revenue =
DIVIDE(
    [Total GL Operating Expenses],
    [Total GL Revenue],
    0
)
```
**Finance Costs % of Revenue**:
```dax
Finance Costs % of Revenue =
DIVIDE(
    [Total GL Finance Costs],
    [Total GL Revenue],
    0
)
```
**Foreign Exchange Impact % of Revenue**:
```dax
Foreign Exchange Impact % of Revenue =
DIVIDE(
    [Total GL Foreign Exchange Gain/Loss],
    [Total GL Revenue],
    0
)
```
**Total GL Profit Before Tax Margin % **:
```dax
Total GL Profit Before Tax Margin % =
DIVIDE(
    [Total GL Profit Before Tax],
    [Total GL Revenue],
    0
)
```
**GL Revenue FY2024**:
```dax
GL Revenue FY2024 =
CALCULATE(
    [Total GL Revenue],
    dim_date[Financial_Year] = "FY2024"
)
```
**GL Revenue FY2025**:
```dax
GL Revenue FY2025 =
CALCULATE(
    [Total GL Revenue],
    dim_date[Financial_Year] = "FY2025"
)
```
**GL Revenue Growth %**:
```dax
GL Revenue Growth % =
DIVIDE(
    [GL Revenue FY2025] - [GL Revenue FY2024],
    [GL Revenue FY2024],
    0
)
```
**GL Cost of Sales FY2024**:
```dax
GL Cost of Sales FY2024 =
CALCULATE(
    [Total GL Cost of Sales],
    dim_date[Financial_Year] = "FY2024"
)
```
**GL Cost of Sales FY2025**:
```dax
GL Cost of Sales FY2025 =
CALCULATE(
    [Total GL Cost of Sales],
    dim_date[Financial_Year] = "FY2025"
)
```
**GL Cost of Sales Growth %**:
```dax
GL Cost of Sales Growth % =
DIVIDE(
    [GL Cost of Sales FY2025] - [GL Cost of Sales FY2024],
    [GL Cost of Sales FY2024],
    0
)
```
**GL Gross Profit FY2024**:
```dax
GL Gross Profit FY2024 =
CALCULATE(
    [Total GL Gross Profit],
    dim_date[Financial_Year] = "FY2024"
)
```
**GL Gross Profit FY2025**:
```dax
GL Gross Profit FY2025 =
CALCULATE(
    [Total GL Gross Profit],
    dim_date[Financial_Year] = "FY2025"
)
```
**GL Gross Profit Margin FY2024**:
```dax
GL Gross Profit Margin FY2024 =
DIVIDE(
    [GL Gross Profit FY2024],
    [GL Revenue FY2024],
    0
)
```
**GL Gross Porfit Margin FY2025**:
```dax
GL Gross Profit Margin FY2025 =
DIVIDE(
    [GL Gross Profit FY2025],
    [GL Revenue FY2025],
    0
)
```
**GL Operating Expenses FY2024**:
```dax
GL Operating Expenses FY2024 =
CALCULATE(
    [Total GL Operating Expenses],
    dim_date[Financial_Year] = "FY2024"
)
```
**GL Operating Expenses FY2025**:
```DAX
GL Operating Expenses FY2025 =
CALCULATE(
    [Total GL Operating Expenses],
    dim_date[Financial_Year] = "FY2025"
)
```
**GL Operating Expenses Growth %**:
```dax
GL Operating Expenses Growth % =
DIVIDE(
    [GL Operating Expenses FY2025] - [GL Operating Expenses FY2024],
    [GL Operating Expenses FY2024],
    0
)
```
**GL Operating Profit FY2024**:
```dax
GL Operating Profit FY2024 =
CALCULATE(
    [Total GL Operating Profit],
    dim_date[Financial_Year] = "FY2024"
)
```
**GL Operating Profit FY2025**
```dax
GL Operating Profit FY2024 =
CALCULATE(
    [Total GL Operating Profit],
    dim_date[Financial_Year] = "FY2024"
)
```
**GL Operating Profit Margin % FY2024**:
```dax
GL Operating Profit Margin FY2024 =
DIVIDE(
    [GL Operating Profit FY2024],
    [GL Revenue FY2024],
    0
)
```
**GL Operating Profit Margin % FY2025**:
```dax
GL Operating Profit Margin FY2025 =
DIVIDE(
    [GL Operating Profit FY2025],
    [GL Revenue FY2025],
    0
)
```
**GL Finance Costs FY2024**:
```dax
GL Finance Costs FY2024 =
CALCULATE(
    [Total GL Finance Costs],
    dim_date[Financial_Year] = "FY2024"
)
```
**GL Finance Costs FY2025**:
```dax
GL Finance Costs FY2025 =
CALCULATE(
    [Total GL Finance Costs],
    dim_date[Financial_Year] = "FY2025"
)
```
**GL Finance Costs Growth %**:
```dax
GL Finance Costs Growth % =
DIVIDE(
    [GL Finance Costs FY2025] - [GL Finance Costs FY2024],
    [GL Finance Costs FY2024],
    0
)
```
**GL Foreign Exchange FY2024**:
```dax
GL Foreign Exchange FY2024 =
CALCULATE(
    [Total GL Foreign Exchange Gain/Loss],
    dim_date[Financial_Year] = "FY2024"
)
```
**GL Foreign Exchange FY2025**
```dax
GL Foreign Exchange FY2025 =
CALCULATE(
    [Total GL Foreign Exchange Gain/Loss],
    dim_date[Financial_Year] = "FY2025"
)
```
