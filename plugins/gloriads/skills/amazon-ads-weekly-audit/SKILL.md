---
name: amazon-ads-weekly-audit
description: "Run a weekly audit of an Amazon Ads account: last 7 days against the 7 before, what moved and why, wasted spend, searches to harvest, campaigns out of budget, and the five fixes to make first. Use for a weekly review, a Monday check, an account health check or how are my ads doing this week. Reads live data through the Gloriads connector, or works without an account on Campaign and Search term reports exported from the Amazon Ads console."
license: MIT
metadata:
  author: Gloriads
  version: "1.0.0"
---

# Weekly Amazon Ads audit

One page the advertiser can act on in ten minutes: the week in four figures, what moved,
what leaks, what to scale, and five fixes in order of money at stake.

## Before you start

- Read `references/gloriads-connector.md` when the Gloriads tools are in your tool list,
  and follow **A**.
- Otherwise read `references/amazon-console-csv.md`, ask for the files of **B**, and
  follow **B**.
- Ask once, then reuse: the target ACOS (or break-even ACOS) per marketplace, if the
  account does not state one, and the brand words that must never be negated.

## A. With the Gloriads connector

1. `get_account`, then `get_account_context` (target ACOS, monthly budgets, labels,
   "never negate" lists).
2. What needs attention: `audit_account`. Its findings (connection, ads refused,
   failed operations, wasted spend, budgets over pace) open the report.
3. The week: `get_summary` with `range` "last_7_days", `compare` "previous_period", and
   the advertiser's `timezone`: spend, sales, ACOS, ROAS, orders, CPC, conversion rate,
   per marketplace and per ad type. If ACOS moved, `explain_acos_change`.
4. Where it moved: `what_changed` (`days` 7): the campaigns whose spend rose or fell
   most, and what rules, Dayparting and people changed. `get_campaigns_report` (`days`
   7) per marketplace for every campaign's figures.
5. What leaks: `find_wasted_spend` (`days` 30), then `get_search_terms_report`
   (`group_by` "ngram", `without_sales` true) for the words behind it.
6. What to scale: `get_search_terms_report` (`days` 30, `sort` "purchases") for searches
   with 2 orders or more at or under target ACOS that are not yet an exact keyword.
7. Budgets: `get_budget_insights` (`ran_out_only` true) and `list_budgets`.
8. Propose the five fixes (connector reference): `propose_state_change` (pause),
   `propose_bid_change`, `propose_add_negatives`, `propose_add_targets`,
   `propose_budget_change`. Never apply without the person's yes.

## B. Without an account: two reports

Ask for, from the Amazon Ads console (Sponsored Products, and Sponsored Brands if used):

- a **Campaign** report, time unit **Daily**, last 14 days (this week and the one before);
- a **Search term** report, time unit **Summary**, last 30 days.

1. Campaign report: split the days into the last 7 and the 7 before. Sum spend, sales,
   orders, clicks, impressions per period; recompute ACOS, ROAS, CPC, conversion rate.
   Rank campaigns by the change in spend and in sales.
2. Search term report: wasted rows (no order, clicks over the threshold) and harvest
   rows (2 orders or more, ACOS at or under target, match type not EXACT).
3. Budgets: a campaign whose daily spend reached 95 % of its budget on 3 days or more of
   the week is capped; a Budget report, if given, adds the estimated missed sales.

## Thresholds

- Conversion rate (CVR) = orders ÷ clicks of the account over 30 days.
- Enough clicks to judge a keyword or search term: max(10, 1.5 ÷ CVR). At 8 % CVR that is
  19 clicks.
- Wasted: no order and clicks over that threshold, or spend over (target ACOS × average
  order value) with no order.
- Do not judge on the last 3 days (Amazon revises them) or on 7 days alone for a target
  with fewer than 10 clicks.

## The answer

1. **The week**: spend, sales, ACOS, orders, each with its change, per marketplace.
   Currency and dates stated.
2. **What moved**: the two or three products, campaigns or days that explain the change,
   with the reason the figures show (CPC up, conversion down, a budget cap, a change in
   Activity).
3. **Leaks**: the top wasted targets and search terms, with spend and clicks.
4. **To scale**: searches to add as exact keywords; capped campaigns that sell at target.
5. **Five fixes, in order of money at stake**: object, current value, new value, why,
   and the expected effect in the account's currency. Then offer to prepare them
   (path A: as proposals).
