# Enterprise Financial Planning & Analysis Intelligence Dashboard
An Interactive Power BI Solution for Executive Financial Reporting, Profitability Analysis, Budget Forecasting, Variance Analysis, and Scenario Planning.

## Dashboard Design and Preview

<img width="1920" height="1080" alt="Executive_Financial_Overview" src="https://github.com/user-attachments/assets/ca1acdcb-98b2-4c62-a68a-fafcd1b34a37" />

The report uses a consistent midnight-blue executive design, teal financial KPIs, amber planning metrics, contrasting variance indicators and page navigation.

### All Dashboard Pages
- 01 | Executive Financial Overview | Enterprise KPIs and financial performance
- 02 | Interactive Profit & Loss | Monthly and annual income statement reporting
- 03 | Budget & Forecast Variance | Financial variance analysis and waterfall charts
- 04 | Business Unit Performance | Revenue contribution, profitability and margins
- 05 | Historical Financial Trends | Year-over-year growth, rolling revenue and CAGR
- 06 | Operating Expense & Cost Management | Expense distribution and cost ratios
- 07 | Profitability & Margin Analysis | Gross margins, operating margins and profit drivers
- 08 | Financial Scenario & Sensitivity | Interactive revenue and expense what-if analysis

<img width="1920" height="2160" alt="Enterprise_FPA_Report_Previews" src="https://github.com/user-attachments/assets/c05e3546-b222-4cdc-97f1-501a651bc49b" />

## Key Financial Insights
<img width="685" height="692" alt="revenue-and-profit-comparison-chart" src="https://github.com/user-attachments/assets/6353243d-5c45-4693-bef4-b6487371f28d" />

The report identifies a **$124.8 million** forecast revenue shortfall against the 2023 budget, partially offset by lower forecast operating expenses and cost of goods sold.

## Semantic Model

<img width="1883" height="971" alt="semantic-model" src="https://github.com/user-attachments/assets/aac7281a-8ceb-4066-9b6d-bb2450cf340d" />

## Foundational DAX Calculations
### Financial Amount
Financial Amount =
SUM(FactFinancials[Amount])

### Total Revenue
Total Revenue =
CALCULATE(
    [Financial Amount],
    DimAccount[Account Category] = "Revenue"
)

### Cost of Goods Sold
Cost of Goods Sold =
-CALCULATE(
    [Financial Amount],
    DimAccount[Account Category] = "COGS"
)

### Gross Profit
Gross Profit =
[Total Revenue] - [Cost of Goods Sold]

### Operating Expenses
Operating Expenses =
-CALCULATE(
    [Financial Amount],
    DimAccount[Account Category] = "Operating Expense"
)

### Gross Margin %
Gross Margin % =
DIVIDE([Gross Profit], [Total Revenue])

### Budget Revenue
Budget Revenue =
CALCULATE(
    [Total Revenue],
    DimScenario[Scenario] = "Budget"
)

### Forecast Revenue
Forecast Revenue =
CALCULATE(
    [Total Revenue],
    DimScenario[Scenario] = "Forecast"
)

### Forecast Variance
Revenue Forecast Variance =
IF(
    NOT ISBLANK([Budget Revenue]) &&
    NOT ISBLANK([Forecast Revenue]),
    [Forecast Revenue] - [Budget Revenue]
)


### Forecast Variance %
Revenue Forecast Variance % =
DIVIDE(
    [Revenue Forecast Variance],
    [Budget Revenue]
)


### Connect with me!!

[LinkedIn](https://www.linkedin.com/in/andre-king-mfa-19b397104)

[GitHub](https://github.com/AKPPD2783)

[Email](mailto:dwayne10000@gmail.com)

---

If you found this project interesting, feel free to explore my other data analytics projects!
