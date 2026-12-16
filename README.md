# Retail Pricing and Volume Discount Analysis

Commercial analysis of two years of transaction data from a UK online wholesaler,
covering sales performance, customer segmentation, price break structure and
scenario modelling for price changes.

**Data:** [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii),
1,067,371 transactions, December 2009 to December 2011.
**Tools:** Python (pandas, matplotlib), Google Colab, Power BI.

---

## The question

A pricing manager at a B2B distributor needs to know four things: which products
and customers drive revenue, what discounts are actually being given, whether
those discounts reach the right customers, and what a price change would cost.
This analysis answers them from transaction data alone.

The dataset is a giftware wholesaler. It stands in for any B2B distributor with
trade accounts and volume-based pricing, so the methods transfer even though the
products do not.

---

## Headline findings

**1. Revenue growth of 2.4% hides a 14% decline in the existing product range.**
A revenue bridge splits the year-on-year change into price, volume, new products
and discontinuations. 655 new products contributed £1.96m, almost exactly covering
a £1.75m shortfall from falling volumes, mild price erosion and delisted lines.
The business is running on new product introductions.

**2. Demand weakened with no pricing response.** Existing products lost 12% of
volume while realised prices fell only 1.7%. Price was not the cause of the
decline, and nothing in the data suggests prices were adjusted to defend it.

**3. 86% of order lines receive no volume discount at all.** Measured within each
product, discounts start only at 48 units. Below that, three quarters of products
charge the same price whether a customer buys 2 units or 23. A cross-product view
suggests a 71% discount ladder, but that figure is product mix: expensive items
sell in small quantities and cheap items in bulk. The real maximum discount is 15.2%.

**4. Price ignores customer value entirely.** Comparing like with like, same
product and same quantity band, every customer segment pays a median price index
of exactly 1.000. A customer who orders every month pays what a customer who
lapsed a year ago pays. 91.4% of order lines sit at a single standardised price
per product and band.

**5. Revenue is highly concentrated, and so is the risk.** 58 accounts, the top
1%, generate 31% of revenue. The top 20% generate 76.7%. Two export markets are
effectively single accounts: one customer accounts for 96% of Netherlands revenue
and two customers for 92% of Ireland.

---

## Recommendations

**Introduce a consistent 3 to 5% break at 12-23 and 24-47 units.** Scenario
modelling shows a customer typically ordering 12 units needs to reach 14 for the
discount to pay for itself, and the conclusion holds at 30%, 40% and 50% margin
assumptions. Today those customers have no price reason to consolidate orders.

**Move from per-order to annual volume pricing.** Average order value barely
separates customers: £341 for the best accounts against £340 for lapsed ones.
Purchase frequency separates them sharply, 9 orders a year against 1. A discount
keyed to single-order size cannot distinguish between the two.

**Review the 15.2% discount in the 96+ band.** At a 40% margin it requires 60%
more volume to break even. The data cannot show whether those orders are caused
by the discount or would happen anyway, which makes it a candidate for a
controlled test.

**Set a minimum order quantity or small-order charge.** Order lines of 1 to 5
units are 48.5% of all lines and 19% of revenue. Picking and invoicing cost
scales with lines, so this band carries disproportionate cost to serve.

**Reactivate the 437 lapsed high-value accounts.** They represent £1.29m, have
been inactive for a median of 365 days, and place orders the same size as the
best current customers.

---

## Charts

![Monthly revenue](outputs/monthly_revenue.png)
![Revenue bridge](outputs/revenue_bridge.png)
![Customer segments](outputs/customer_segments.png)
![Price ladder](outputs/price_ladder.png)
![Cost of discounting](outputs/discount_cost.png)

---

## Dashboard

A three-page Power BI dashboard built on a star schema of the cleaned data,
with DAX measures and cross-filtering across pages.

**Sales overview** — monthly revenue, top products and KPIs, filterable by
year, channel and country.

![Sales overview](outputs/dashboard_sales.png)

**Price breaks** — median unit price and order volume by quantity band.
Selecting a single product shows its own ladder, which is far flatter than
the cross-product view, and selecting a customer segment shows that price
does not move with customer value.

![Price breaks](outputs/dashboard_pricing.png)

**Customer segments** — revenue and headcount by RFM segment, with an RFM
scatter sized by customer value.

![Customer segments](outputs/dashboard_customers.png)

The model file is `dashboard/retail_pricing_dashboard.pbix`. It reads the
four CSV exports produced by `07_export_for_powerbi`.

---

## Method

| Notebook | Contents |
|---|---|
| `01_cleaning` | Five documented exclusion rules, 2.8% of rows removed |
| `02_sales_analysis` | Monthly trend, top products, growth and decline, country mix |
| `03_forecast_variance` | Seasonal naive forecast, variance analysis, revenue bridge |
| `04_customer_segmentation` | RFM scoring, seven segments, revenue concentration |
| `05_price_breaks` | Quantity bands, within-product discounts, price by segment |
| `06_scenario_modelling` | Volume needed to offset price cuts, elasticity attempt |

Three decisions shaped the analysis and are worth stating:

**Cancelled orders needed matching, not just deleting.** Dropping invoices
prefixed with C removes the cancellation line but leaves the original order
behind, so a cancelled sale still counts as revenue. Two such orders ranked in
the top five products. Matching cancellations to their originals on customer,
product, quantity and price removed a further £567k.

**Product descriptions changed mid-period.** 13% of stock codes carry more than
one description, including a range-wide rename from SPOTTY to RETROSPOT. Grouping
on description showed a 100% decline in one range and 417% growth in another.
Both were the same products. All growth analysis uses stock code.

**Orders without a customer ID are a separate channel.** They carry roughly twice
the unit price at a median quantity of 1, consistent with retail or web sales.
They are included in revenue totals and excluded from discount analysis, where
they would inflate the apparent volume discount by conflating it with channel
pricing.

---

## Limitations and assumptions

**No cost data.** The dataset records price and quantity only, so gross margin is
assumed at 30%, 40% and 50% and every margin figure is labelled as an assumption.
The scenario results are stable across all three, so the recommendations do not
depend on knowing the true margin.

**Price elasticity could not be estimated.** Two attempts are documented in
notebook 06. The first compared each product's median price across years and
produced implausible 67% price falls, which turned out to be order-size mix.
Controlling for quantity band fixed the price measurement but not the elasticity:
37% of cases still showed volume moving with price. No elasticity figure is
reported.

**Cancellation matching is a proxy.** The data has no order linkage ID, so
cancellations are matched on four fields. 36% of cancellation lines matched an
original within the period.

**Duplicate lines were kept.** 3.25% of rows are exact duplicates, consistent
with one line per item scanned. Removing them would reduce total revenue by 2.3%.

**Price data contains errors.** A small number of lines show roughly 10x
anomalies, concentrated in small orders, including a £649.50 unit price on a
£5.95 product. Medians are reported throughout because means are distorted by
these.

**December 2011 covers 9 days.** It is excluded from all year-on-year comparisons
and marked on charts rather than dropped.

**Customer coverage.** 23% of rows carry no customer ID, representing 13.7% of
revenue. Segmentation covers the remaining 86.3%.

---

## Reproducing

1. Download `online_retail_II.xlsx` from the UCI link above.
2. Open any notebook in Google Colab and run the first cell, which uploads the
   file and rebuilds the cleaned dataset.
3. Each notebook runs standalone and repeats the cleaning, so they can be run in
   any order.

Raw data is not included in this repository. See `data/README.md`.
