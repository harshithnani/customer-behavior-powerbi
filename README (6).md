# Customer Behavior Analysis: Power BI Dashboard

An interactive Power BI dashboard that analyses customer data to understand who the customers are, how they buy and which segments are most valuable.

> Portfolio project using [describe source: e.g. a public Kaggle dataset]. It contains no real customer data.

## Preview
![Dashboard overview](screenshots/dashboard_overview.png)

## Business questions answered
- Who are the customers (age, gender, location, income group)?
- Which segments spend the most, and how often do they buy?
- What do customers buy, and how do they pay?
- Where are the opportunities to grow revenue or retain customers?

## Key features
- KPI cards: total customers, total spend, average spend per customer, average order value
- Segment breakdown charts (age group, gender, region, category preference)
- Spending and frequency comparison between segments
- Slicers for the main customer attributes
- Custom layout, colour theme and navigation

## Key insights
<!-- Replace with your real findings, for example: -->
- [Insight 1: e.g. the 25-34 age group contributes N% of total spend]
- [Insight 2: e.g. one segment buys more often but spends less per order]
- [Recommendation: e.g. target the high-value segment with a loyalty offer]

## Data quality notes
<!-- Keep only what is true for your dataset. -->
- [e.g. missing values in column X and how they were handled]
- [e.g. duplicate customers removed / flags that could not be verified]

## Tools used
Power BI Desktop, DAX, Power Query

## DAX measures
```DAX
Total Customers = DISTINCTCOUNT(Customers[Customer_ID])

Total Spend = SUM(Customers[Total_Spend])

Avg Spend per Customer = DIVIDE([Total Spend], [Total Customers])
```
<!-- Replace with your real measures and column names -->

## Repository contents
| File / folder | Description |
|---|---|
| `Customer_Behavior_Dashboard.pbix` | Power BI report file |
| `Customer_Behavior_Dashboard.pdf` | PDF export for quick viewing |
| `data/` | Dataset used (or a link to the source) |
| `screenshots/` | Dashboard images |

## How to open
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Open the `.pbix` file. If asked, point the data source to the file in `data/`.

## Author
[Your name] · [LinkedIn link]
