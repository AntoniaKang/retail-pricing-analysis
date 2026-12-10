# Requirements

## Context

This analysis uses UCI Online Retail II: transactions from a UK online
wholesaler between December 2009 and December 2011, around 1 million rows.
Most customers are trade buyers, so the commercial questions resemble those
of any B2B distributor.

Stakeholders below are assumed for the purposes of this project. No client
commissioned the work.

## Who this is for

- **Pricing manager**, who sets list prices and volume discount tiers
- **Sales team**, who negotiate with trade accounts and need to know where
  discretion exists
- **Commercial lead**, who decides which products and customers to prioritise

## Questions

| # | Question | Answered in |
|---|---|---|
| 1 | Which products drive revenue, and which are growing or declining? | `02` |
| 2 | Where does revenue growth actually come from? | `03` |
| 3 | How concentrated is revenue across customers? | `04` |
| 4 | What volume discounts are given, and are they applied consistently? | `05` |
| 5 | Do high-value customers receive better pricing? | `05` |
| 6 | How much volume is needed to offset a price change? | `06` |

## Metrics

| Question | Metric |
|---|---|
| Product performance | Monthly revenue, revenue by stock code, year-on-year change |
| Growth source | Revenue bridge: price, volume, new products, discontinuations |
| Customer value | RFM scores, revenue share by percentile and segment |
| Discounting | Median unit price by quantity band, measured within each product |
| Customer pricing | Price index against comparable orders, same product and band |
| Price change impact | Volume uplift required at 30%, 40% and 50% margin assumptions |

## Out of scope

- **Cost and true margin.** The dataset has no cost data, so margin scenarios
  use assumed rates and are labelled as assumptions throughout.
- **Competitor pricing, marketing spend, stock availability.** None are in the data.
- **Causal claims.** The analysis describes patterns. Two attempts to estimate
  price elasticity are documented in `06` and neither produced a usable figure,
  so no elasticity is reported.

## Definitions

- **Revenue:** quantity multiplied by unit price, before tax and shipping.
- **Valid transaction:** a row surviving the five exclusion rules in `01`.
- **Order line:** one product on one invoice, aggregated across scan lines.
- **Trade order:** an order line carrying a customer ID. Lines without one
  show roughly twice the unit price at a median quantity of 1 and are treated
  as a separate retail channel.
- **Realised price:** revenue divided by quantity, weighted by volume.
