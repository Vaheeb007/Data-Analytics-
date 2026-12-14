# Contoso Sales Data Analysis - Power BI Dashboard

An interactive 7-page Power BI report analysing Contoso sales across channels, continents, product categories and manufacturers. It combines KPI tracking, discount analysis, AI visuals (Key Influencers, Decomposition Tree) and custom DAX measures.

## Dashboard Preview

| Sales Trend & KPI Analysis | Product & Discount Analysis |
|---|---|
| ![Sales Trend](images/02-sales-trend-kpi.png) | ![Product and Discount](images/03-product-discount.png) |

| Product Analysis | KPI Analysis |
|---|---|
| ![Product Analysis](images/04-product-analysis.png) | ![KPI Analysis](images/05-kpi-analysis.png) |

## Business Questions Answered

- How do sales change month by month, and which months perform best?
- Which product categories and manufacturers drive the most revenue?
- Does the discount rate differ across product categories?
- Which regions, countries and sub-categories contribute most to sales?
- What factors push the average sale amount up?

## Report Pages

| # | Page | What it shows |
|---|------|---------------|
| 1 | Sales Overview | Landing page with navigation buttons to every report page |
| 2 | Sales Trend & KPI Analysis | Total sales, quantity and discount cards, monthly sales trend, slicers for continent, year and channel, and a smart narrative |
| 3 | Tooltip Page | Custom tooltip: sales quantity by discount amount |
| 4 | Product & Discount Analysis | Category table with conditional-format icons and sparklines, sales by manufacturer |
| 5 | Tooltip Page 2 | Custom tooltip: total cost by channel and continent |
| 6 | Product Analysis | Key Influencers visual, category-wise sales and average cost |
| 7 | KPI Analysis | DAX KPI tables and a Decomposition Tree (continent > country > category > sub-category > brand) |

## Key Insights

- **Total sales across all channels: $8.34bn** on 36.9M units, with $126.7M in discounts.
- **Computers ($3.21bn) and Cameras & camcorders ($2.56bn)** together make up about 69% of sales.
- **Cell phones sell the most units (13.5M) but rank fourth in revenue ($0.89bn)**, which points to a low average selling price.
- **Fabrikam, Inc. is the top manufacturer at $1.87bn**, ahead of Contoso, Ltd ($1.50bn) and Adventure Works ($1.09bn). Key Influencers also shows Fabrikam as the factor that raises average sale amount the most (about +$4.3K).
- **North America contributes about 59% of sales ($4.93bn)**, followed by Asia ($1.79bn) and Europe ($1.62bn).
- **The discount rate is a flat 3.51% in every category**, so discounting does not differentiate categories in this dataset.
- **Seasonality (Reseller channel view):** July is the strongest month at about $103M, 34.8% above January, the weakest at about $76M. Sales trend downward from mid-year into the new year.
- **Highest average cost per order line:** TV and Video ($2,137), followed by Cameras and camcorders ($1,904).

## Power BI Features Used

- Multi-page report with navigation buttons and bookmarks
- Slicers (continent, year, channel, manufacturer, product)
- Custom tooltip pages
- Key Influencers and Decomposition Tree AI visuals
- Smart narrative
- Conditional formatting with icons and sparklines
- DAX measures: average per category, max and min per product, running total, YTD, and sales weighted by unit cost

## Tools

Power BI Desktop, DAX, Power Query

## Repository Structure

```
├── report/     Power BI file (.pbix)
├── docs/       PDF export of the full report
├── images/     Screenshots of report pages
└── README.md
```

## How to Open

1. Download the `.pbix` file from the `report/` folder (about 50 MB).
2. Open it in Power BI Desktop (free from the Microsoft Store).
3. Use the buttons on the first page to move between pages.

A PDF version is in `docs/` if you only want to view the report.

## Author

**Syed Vaheeb**
GitHub: [Vaheeb007](https://github.com/Vaheeb007)
LinkedIn:  [Vaheeb Syed]( https://www.linkedin.com/in/vaheeb-syed-aa4472288/)
