![FMCG Sales & Profitability Analysis cover](Screenshots/cover.svg)

# FMCG Sales & Profitability Analysis

**Does selling more always mean earning more?**

I built this Power BI dashboard to explore how sales translate into profit in the fast-moving consumer goods (FMCG) industry. The analysis looks beyond revenue to identify profitable products, growing markets, cost pressures and the performance of different sales channels and promotions.

The project covers **18,240 orders from 2023 to 2025**. In 2025, net revenue reached **$5.02 million**, while profit reached **$1.16 million**, growing faster than revenue compared with the previous year.

**Power Query · Power BI · DAX · Data Modelling · Commercial Analysis**

## Key findings

- **Profit grew faster than revenue.** In 2025, revenue increased by 3.63% and profit by 4.20%, lifting the profit margin to 23.15%.
- **Beverages sold the most units but had the lowest category margin.** Around 318,000 units generated a margin of 14.08%, compared with 28.10% for Personal Care. High volume alone does not guarantee strong profitability.
- **North America drove most of the revenue growth.** Its revenue increased by approximately $173,000, accounting for 98.3% of the overall net increase. Europe remained the largest market by revenue.
- **Wholesale was the most profitable channel by margin.** Its 26.28% margin was more than twice Online's 12.20%. Online also had the highest logistics cost relative to revenue, at 10.72%.
- **Promotions did not consistently translate into stronger order economics.** Non-promotional orders averaged 221.1 units and $229 profit per order, compared with 210 units and $167 for promotional orders. This is an observed difference, not proof that promotions reduced profit.

## Explore the dashboard

| Page | What you can explore |
| --- | --- |
| **Sales & Profitability Overview** | Revenue, profit, margin, year-on-year changes, quarterly trends and regional performance. |
| **Product & Sales Performance** | Sales volume versus margin, product growth, B2B versus B2C revenue and quarterly trends for the top five products. |
| **Geographical Performance** | Revenue contribution, logistics cost ratios, year-on-year revenue changes and quarterly trends, with country-level exploration. |
| **Cost & Profitability Analysis** | Revenue-to-profit waterfall, category cost structure, low-profit-per-unit products and channel margins. |
| **Promotional Effectiveness** | Discount rates, margins, units per order, monthly profit per order and year-on-year profit by promotion type. |

<details>
<summary>View dashboard screenshots</summary>

### Sales & Profitability Overview

![Sales and profitability overview](Screenshots/1.png)

### Product & Sales Performance

![Product and sales performance](Screenshots/2.png)

### Geographical Performance

![Geographical performance across regions](Screenshots/3.png)

![Geographical performance filtered to Europe](Screenshots/6.png)

### Cost & Profitability Analysis

![Cost and profitability analysis](Screenshots/4.png)

### Promotional Effectiveness

![Promotional effectiveness](Screenshots/5.png)

</details>

## Dataset and approach

The [FMCG Sales & Profit Dataset (2023–2025)](https://www.kaggle.com/datasets/atharvasoundankar/fmcg-sales-marketing-and-profit-data) is a synthetic dataset from Kaggle. It includes 30 SKUs across 17 brands, five product categories, 17 countries and four sales channels.

I used Power Query to prepare and validate the data and structured the model around an order table linked to date, product and location dimensions. DAX measures support the KPI calculations, year-on-year comparisons and interactive analysis.

I checked the source for missing values, duplicate orders and consistency between gross sales, net revenue and profit. All 18,240 records passed these checks within a $0.01 calculation tolerance.

| Year | Net revenue | Profit | Profit margin |
| --- | ---: | ---: | ---: |
| 2023 | $4.59M | $1.03M | 22.50% |
| 2024 | $4.84M | $1.11M | 23.02% |
| 2025 | $5.02M | $1.16M | 23.15% |
| **Total** | **$14.45M** | **$3.31M** | **22.90%** |

Profit margin is calculated as total profit divided by total net revenue, rather than the average of individual order margins. All monetary figures are in USD.

## Repository files

| File | Description |
| --- | --- |
| [Dashboard.pbix](Dashboard.pbix) | Interactive Power BI report and data model. |
| [Dataset.csv](Dataset.csv) | Source order-level dataset. |
| [Screenshots](Screenshots/) | Dashboard page previews and a geographical filter example. |

Open `Dashboard.pbix` in Power BI Desktop to explore the report. If refreshing the data, update the CSV source path to your local copy of `Dataset.csv` if required.

## Limitations

This is a personal analytics project built on synthetic data, not the actual results of an FMCG company. The insights describe the patterns in the dataset and are intended to demonstrate commercial analysis. Promotion comparisons do not establish incremental sales or causal impact, and the data does not contain individual customer IDs or sales targets.
