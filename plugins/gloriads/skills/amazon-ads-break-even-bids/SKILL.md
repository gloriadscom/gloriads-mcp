---
name: amazon-ads-break-even-bids
description: "Compute the bid of every Amazon Ads keyword and product target from its own revenue per click and the target or break-even ACOS, then list the raises and cuts that matter, capped per step. Use for bid optimisation, break-even bids, what should I bid, bids too high or too low, or target ACOS bidding. Reads live data through the Gloriads connector, or works without an account on a Targeting report exported from the Amazon Ads console."
license: MIT
metadata:
  author: Gloriads
  version: "1.0.0"
---

# Bids from break-even and target ACOS

A bid is right when one click costs what it earns at the ACOS the advertiser chose:
**bid = target ACOS × revenue per click**, revenue per click = sales ÷ clicks.

## Before you start

- Read `references/gloriads-connector.md` when the Gloriads tools are in your tool list,
  and follow **A**.
- Otherwise read `references/amazon-console-csv.md`, ask for the report of **B**, and
  follow **B**.
- **Break-even ACOS** = profit per sale before ad spend ÷ price (price − cost of goods −
  Amazon fees, ÷ price). For a KDP book: royalty ÷ list price. **Target ACOS** is at or
  under it (lower to earn a profit, higher only on purpose, for a launch). Ask which one
  to bid to, per product if they differ.

## The method

1. Per target over 30 days: clicks, sales, orders, current bid, average CPC.
2. Enough data: orders ≥ 2 and clicks ≥ max(10, 1.5 ÷ CVR). Below it, borrow the revenue
   per click of its ad group (or campaign) and say so.
3. Ideal bid = target ACOS × sales ÷ clicks. The CPC paid is usually under the bid: when
   the average CPC is under 80 % of the bid, compare CPC (not bid) with the ideal.
4. Change only when the gap is over 10 %. Cap one step at +30 % and −50 %; never under
   the marketplace's minimum bid (0.02 in USD, GBP and EUR marketplaces for Sponsored
   Products).
5. No order and enough clicks: not a bid problem; see the `amazon-ads-wasted-spend`
   skill.
6. Placement adjustments multiply the bid (top of search +50 % pays up to 1.5 × the bid
   there): mention them when a campaign has any.

## A. With the Gloriads connector

1. `get_account`, `get_account_context` (each marketplace's and label's target ACOS),
   `list_products` (margin = break-even ACOS, phase, unit cost, per product). A
   campaign's own goal is in `list_campaigns` (its target ACOS and where it comes from):
   use the most specific one.
2. Per marketplace: `get_targets_report` with `days` 30, `states` ["ENABLED"],
   `min_clicks` 10, `sort` "spend". Each row has the own bid, the ad group default and
   the effective bid.
3. Apply the method. Propose the changes with `propose_bid_change` (`level` "target",
   or "ad_group" for default bids), one proposal per marketplace (connector reference).
   Cuts are approved in the chat by default, raises in Gloriads. Bids outside a
   campaign's own limits: `propose_bids_within_limits`.
4. The target ACOS the person settled on can be saved for the rules and Dayparting to
   aim at: `propose_target_acos` (marketplace, campaign or ad group), or a margin with
   `propose_product_business`.

## B. Without an account: a Targeting report

Ask for a Sponsored Products **Targeting** report, time unit **Summary**, last 30 days,
and the current bids (a bulk file from Campaign manager → Bulk operations, or the bids
typed in) if the report holds none.

1. Normalise the columns (reference). Sum per `Campaign Name` + `Ad Group Name` +
   `Targeting` + `Match Type`.
2. Apply the method.
3. Give a list per campaign and ad group: target, match type, current bid, new bid,
   change in %.

## The answer

1. The target ACOS used, per product or marketplace, and the window.
2. Raises: target, clicks, orders, ACOS, revenue per click, current bid, new bid.
3. Cuts: the same columns.
4. Targets left alone for lack of data, counted.
5. Expected effect: at the same clicks, the spend saved by the cuts; the raises are a
   bet on more clicks at target ACOS. Offer to prepare them (path A: as proposals).
