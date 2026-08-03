# Olist E-Commerce Operations Intelligence

Operational analysis of the Olist Brazilian marketplace dataset — 99,441 delivered
orders, 96,096 customers, 3,095 active sellers, R$15.4M in revenue across 2017–2018.

The question I wanted answered: late delivery is obviously bad, but *how* bad, and
what is it actually worth fixing?

## What the delivery analysis found

Late delivery doesn't just annoy customers, it collapses the review score:

| | On time | Late | Change |
|---|---:|---:|---:|
| Average review | 4.29 | 2.57 | −1.72 |
| 1-star rate | 6.6% | 46.2% | +39.6 pts |
| 5-star rate | 62.4% | 22.2% | −40.2 pts |

A late order is roughly **seven times** more likely to draw a 1-star review. Only
7.4% of orders arrive late, so this is a small tail doing a large amount of damage
to the seller ratings the marketplace runs on.

Delivery time is also long-tailed — median 10 days, but the 95th percentile is 29.
The average hides the orders that actually generate complaints.

## Revenue concentration

Revenue is heavily concentrated geographically. São Paulo alone is 40.2% of
revenue; the top three states are 67.2%. That concentration is worth knowing before
anyone plans regional logistics spend.

## Seller scorecard

I scored all sellers with ≥10 orders on a weighted composite — review score 30%,
delivery speed 25%, late rate 25%, order volume 10%, revenue 10% — and tiered them:

| Tier | Sellers | Share | Avg review | Avg late % |
|---|---:|---:|---:|---:|
| Top performer | 201 | 16.2% | 4.45 | 3.2% |
| Good | 895 | 72.4% | 4.15 | 7.5% |
| Below average | 125 | 10.1% | 3.78 | 14.2% |
| At risk | 16 | 1.3% | 2.85 | 28.7% |

The 16 at-risk sellers run a 28.7% late rate — nearly four times the marketplace
average. That's a short, actionable list rather than a platform-wide problem.

## Scenario model

The workbook carries a 145-formula scenario model so the operating assumptions can
be moved and the revenue effect read off directly. Taking repeat rate from 3.0% to
6.0%, average order value from R$140 to R$150, and the late rate from 7.4% to 4.0%
projects **R$1.9M in additional revenue, a 12.3% uplift**.

The repeat rate is the lever worth arguing about. At 3.0% it is strikingly low for a
marketplace this size, and the delivery findings above suggest why.

## What's here

```
sql/olist_queries.sql    10 queries: the 8-table master join, monthly revenue,
                         category and payment breakdowns, state concentration,
                         delivery-vs-review impact, repeat customers, seller scorecard
workbook/                Excel workbook — executive dashboard, state analysis,
                         delivery performance, seller scorecard, scenario model
```

## Stack

SQL (SQLite) for extraction and validation, Python for cleaning and analysis,
Excel for the scenario model, Power BI for the dashboard layer.

## Data

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
— 9 relational tables covering orders, customers, order items, products, sellers,
reviews, payments, geolocation, and category translations. Raw data is not committed;
download it from Kaggle and load it into SQLite to run the queries.
