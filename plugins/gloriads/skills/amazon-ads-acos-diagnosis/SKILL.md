---
name: amazon-ads-acos-diagnosis
description: "Explain why Amazon Ads ACOS rose or sales fell between two periods: split the change into cost per click, conversion rate and order value, find the marketplace, ad type, product and targets behind it, and check what changed in the account at that date. Use for why did my ACOS go up, sales dropped, ROAS fell, spend jumped, or a sudden change in Amazon ads performance. Reads live data through the Gloriads connector, or works without an account on two Campaign or Targeting reports exported from the Amazon Ads console."
license: MIT
metadata:
  author: Gloriads
  version: "1.0.0"
---

# Why ACOS rose (or sales fell)

ACOS = CPC ÷ (conversion rate × average order value). Every change in ACOS is one of those
three moving, somewhere. Find which, then where, then why.

## Before you start

- Read `references/gloriads-connector.md` when the Gloriads tools are in your tool list,
  and follow **A**.
- Otherwise read `references/amazon-console-csv.md`, ask for the reports of **B**, and
  follow **B**.
- Agree on the two periods: the bad one, and a normal one of the same length just before
  (or the same dates last year for a seasonal business). Leave out the last 3 days
  (Amazon revises them) and, for sales, the attribution window still open (7 days for
  sellers, 14 for vendors and books).

## The method

1. **Which lever**: for each period, CPC = spend ÷ clicks, CVR = orders ÷ clicks, AOV =
   sales ÷ orders. The change in ACOS splits as the ratio of each: ACOS₂ ÷ ACOS₁ =
   (CPC₂ ÷ CPC₁) × (CVR₁ ÷ CVR₂) × (AOV₁ ÷ AOV₂). Say which factor carries most of it.
2. **Where**: the same split per marketplace, per ad type, then per product and per
   campaign. Rank by contribution: change in spend at constant ACOS versus change in
   ACOS at constant spend.
3. **When**: day by day, find the first day it moved.
4. **Why**, by lever:
   - CPC up: bids raised (by a rule, a person, dynamic bids), a placement adjustment,
     more competition (impression share down at the same bid), a season.
   - CVR down: a product out of stock or its price up, a lost Buy Box, new reviews,
     traffic from new broad or auto searches, a placement change (more product pages).
   - AOV down: a cheaper product took the sales, a promotion, fewer multi-unit orders.
   - Sales down at the same ACOS: budgets capped, a campaign paused, ads refused.

## A. With the Gloriads connector

1. `get_account`, `get_account_context`.
2. The short answer: `explain_acos_change` (`compare` "previous_period" or
   "same_period_last_year"): both periods, the marketplaces and ad types ranked by the
   ACOS points each moved, and a sentence to repeat.
3. `get_summary` for the bad period with the same `compare`, for CPC, conversion rate
   and order value; `get_timeline` (`granularity` "day") for the first day it moved.
4. What moved and what changed: `what_changed` (`days` 7 or 14): the campaigns whose
   spend moved most, and what rules, Dayparting and people changed; `list_activity`
   around the first day for the detail.
5. Where: `get_products_report` (`compare`, `sort` "spend"), `get_campaigns_report`,
   `get_targets_report` (`days` 7 or 14, `sort` "spend"), `get_impression_share` (`level`
   "campaigns", then "searches") for CPC and rank, `get_placements_report` (`compare`).
6. Causes outside the ads: `get_product_stock` for a product that stopped selling,
   `list_notifications` (ads refused, budgets reached), `get_budget_insights`.
7. If a fix follows, propose it (connector reference): `propose_bid_change`,
   `propose_state_change`, `propose_switch_products` (every ad of an out-of-stock
   product), or `propose_undo_operation` when a change in Activity caused it.

## B. Without an account: two periods of reports

Ask for two **Campaign** reports, time unit **Summary**, one per period (or one **Daily**
report covering both), and, to go deeper, two **Targeting** reports of the same periods.
What the advertiser changed (bids, budgets, prices, stock) in those weeks helps.

1. Normalise the columns (reference). Compute CPC, CVR and AOV per period, overall and
   per campaign.
2. Apply the method; with a Daily report, find the first day.
3. Targeting reports: the targets whose CPC or CVR moved most, weighted by spend.

## The answer

1. One sentence: what moved, by how much, mainly because of which lever, where.
2. The split: CPC, CVR, AOV in each period, and each one's share of the change.
3. Where: the marketplaces, ad types, products or campaigns that carry it.
4. Why: the cause the data supports, and what it does not prove.
5. What to do, in order, with the expected effect.
