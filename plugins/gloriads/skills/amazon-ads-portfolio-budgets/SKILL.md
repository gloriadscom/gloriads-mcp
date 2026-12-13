---
name: amazon-ads-portfolio-budgets
description: "Plan and pace Amazon Ads spend over the month: a monthly budget per marketplace, portfolios that cap what a group of campaigns spends together, where each euro or dollar goes by product line or client, and whether the month will land on budget. Use for monthly budgets, budget pacing, portfolio budgets, a spending cap, overspending, or splitting budget between products or clients. Reads live data through the Gloriads connector, or works without an account on a daily Campaign report exported from the Amazon Ads console."
license: MIT
metadata:
  author: Gloriads
  version: "1.0.0"
---

# Monthly and portfolio budgets

Daily budgets decide how a campaign spends one day; the month is decided by caps above
them: a monthly budget per marketplace, and portfolios that group campaigns under one
cap. Set them from what each group sells, then watch the pace.

## Before you start

- Read `references/gloriads-connector.md` when the Gloriads tools are in your tool list,
  and follow **A**.
- Otherwise read `references/amazon-console-csv.md`, ask for the report of **B**, and
  follow **B**.
- Ask once: the month's total per marketplace (or per client), the target ACOS, and how
  the advertiser groups campaigns (product line, brand, client, launch or evergreen).

## The method

1. **Pace**: spend so far ÷ days gone × days in the month, against the month's budget.
   Over 105 %: the month will overspend; under 90 %: money left on the table if the
   campaigns sell at target.
2. **Split**: give each group the share of the month its sales earn at target ACOS (its
   sales over the last 30 days × target ACOS, scaled to the month's total), then adjust
   for launches and seasons the advertiser names.
3. **Caps**: one portfolio per group with a monthly cap (or a date range for a promotion);
   a campaign belongs to one portfolio at most. A group that keeps hitting its cap while
   selling at target deserves more; one under target gets its cap lowered, not raised.
4. **Daily budgets** stay above what a campaign spends on a normal day, so the cap, not
   the daily budget, stops spend (see `amazon-ads-budget-check` for capped campaigns).

## A. With the Gloriads connector

1. `get_account`, `get_account_context` (each marketplace's monthly budget this month,
   spent and pace, target ACOS, labels).
2. `list_budgets`: per marketplace, the monthly budget, spend so far, projected end of
   month, pace (under, on track, over, reached), and whether Gloriads pauses the
   campaigns at the cap (they come back on the 1st).
3. `list_portfolios` per marketplace: each cap, its period, Amazon's delivery status
   (a cap reached) and its campaigns. `get_campaigns_report` (`days` 30) gives each
   campaign's spend and sales to sum per portfolio or label.
4. Propose (connector reference): `propose_monthly_budget` (setting or lowering a budget,
   or turning the pause on, is approved in the chat; raising or removing it in
   Gloriads); `propose_portfolio` for a new group with its cap and campaigns;
   `propose_portfolio_change` to change a cap, rename or pause one;
   `propose_campaign_settings` to move campaigns between portfolios; `propose_budget_change`
   when a daily budget sits below a normal day.

## B. Without an account: a daily Campaign report

Ask for a **Campaign** report (Sponsored Products, Brands and Display if used), time unit
**Daily**, from the first day of the month (or the last 30 days for a split). It has the
`Portfolio name` of each campaign.

1. Normalise the columns (reference). Sum spend and sales per day, per portfolio and per
   marketplace.
2. Apply "The method": pace per marketplace and per portfolio, then the split.
3. Give the caps to set in the console: Campaign manager → Portfolios → the portfolio →
   Budget cap (monthly, or a date range), and the campaigns to move into each.

## The answer

1. The month so far: spend, budget, projected end of month, per marketplace.
2. Per portfolio or group: spend, sales, ACOS over 30 days, current cap, proposed cap.
3. Campaigns to move, and daily budgets that would stop a campaign before its cap.
4. Offer to prepare the changes (path A: as proposals).
