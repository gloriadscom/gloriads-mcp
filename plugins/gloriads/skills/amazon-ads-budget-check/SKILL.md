---
name: amazon-ads-budget-check
description: "Find the Amazon Ads campaigns that run out of daily budget, what that costs in missed sales, which ones deserve more budget and which should get less, and whether the month will over or under spend. Use for out of budget campaigns, budget recommendations, missed sales, budget pacing or where to move budget. Reads live data through the Gloriads connector, or works without an account on Budget or Campaign reports exported from the Amazon Ads console."
license: MIT
metadata:
  author: Gloriads
  version: "1.0.0"
---

# Budgets: capped campaigns and monthly pace

A campaign that stops at 3 p.m. misses every evening shopper. Raise the budget of the
capped campaigns that sell at target; take it from those that do not.

## Before you start

- Read `references/gloriads-connector.md` when the Gloriads tools are in your tool list,
  and follow **A**.
- Otherwise read `references/amazon-console-csv.md`, ask for the reports of **B**, and
  follow **B**.
- Ask once: the target ACOS, and the monthly budget per marketplace if there is one.

## How to judge

- **Capped**: in budget under 90 % of the time (Amazon's time in budget), or daily spend
  at 95 % of the budget or more on 3 days a week or more.
- **Raise**: capped and ACOS ≤ target. New budget = Amazon's recommendation when it has
  one, else the budget × (1 ÷ share of the day in budget), capped at 2 × the current
  budget per step.
- **Do not raise**: capped and ACOS over target. The fix is the bids (see
  `amazon-ads-break-even-bids`), not the budget.
- **Lower**: spends under 50 % of its budget every day: no harm, but the room can move
  to a capped winner when the account has a total to respect.
- Monthly pace = spend so far ÷ days gone × days in the month, against the monthly budget.

## A. With the Gloriads connector

1. `get_account`, `get_account_context` (target ACOS, monthly budgets).
2. `get_budget_insights` (`ran_out_only` true, `sort` "missed_sales"): per Sponsored
   Products and Sponsored Brands campaign, last week's time in budget, Amazon's low and
   high estimates of missed sales and clicks, the current and recommended budget.
3. ACOS of those campaigns: `get_campaigns_report` (`days` 30) per marketplace; each
   one's target ACOS is its goal in `list_campaigns`.
4. The month: `list_budgets` (monthly budget, spend so far, pace, whether Gloriads
   pauses at the cap) and `list_portfolios` (caps shared by several campaigns: a
   capped portfolio stops its campaigns whatever their daily budget).
5. Propose (connector reference): `propose_budget_change` for daily budgets (a raise
   needs `change.limit`, the most a budget may reach: ask the person; raises are
   approved in Gloriads by default), `propose_monthly_budget` or
   `propose_portfolio_change` when the cap is the month's or the portfolio's.

## B. Without an account

Ask for, from the Amazon Ads console:

- sellers and vendors: a Sponsored Products **Budget** report, time unit **Summary**, last
  30 days (it holds the time in budget, missed sales and the recommended budget);
- KDP authors (no Budget report) and Sponsored Brands: a **Campaign** report, time unit
  **Daily**, last 30 days.

1. Normalise the columns (reference).
2. Budget report: apply "How to judge" with `Average Time in Budget`, `Estimated Missed
   Sales Range Min` and `Max`, `Recommended Budget`.
3. Campaign report: per campaign, count the days spend reached 95 % of `Budget`; ACOS
   over the 30 days.
4. Give the list of new daily budgets to type in Campaign manager.

## The answer

1. Capped campaigns that sell at target: time in budget, missed sales (low to high),
   ACOS, current and new budget.
2. Capped campaigns over target: the reason not to raise, and the bid fix instead.
3. Budget to take back, if the account has a total to respect.
4. The month: spend so far, projected end of month, against the monthly budget.
5. Offer to prepare the changes (path A: as proposals to approve).
