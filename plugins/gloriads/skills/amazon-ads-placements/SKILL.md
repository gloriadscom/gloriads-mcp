---
name: amazon-ads-placements
description: "Compare Amazon Sponsored Products results by placement (top of search, rest of search, product pages, off Amazon) and set each campaign's placement bid adjustments from the revenue per click of each placement at the target ACOS. Use for placement optimisation, top of search bid adjustment, product page placements, or where do my ads sell best. Reads live data through the Gloriads connector, or works without an account on a Placement report exported from the Amazon Ads console."
license: MIT
metadata:
  author: Gloriads
  version: "1.0.0"
---

# Placements and their bid adjustments

The same click is worth more on one placement than another. A placement adjustment
(0 to 900 %) raises the bid there: it should follow what a click there earns.

## Before you start

- Read `references/gloriads-connector.md` when the Gloriads tools are in your tool list,
  and follow **A**.
- Otherwise read `references/amazon-console-csv.md`, ask for the report of **B**, and
  follow **B**.
- Ask once: the target ACOS per marketplace or product.

## The method, per campaign

1. Per placement over 30 to 60 days: clicks, spend, sales, orders, CPC, ACOS, revenue per
   click (RPC = sales ÷ clicks).
2. A placement needs 20 clicks or more to be judged; below, leave its adjustment as is.
3. Ideal CPC there = target ACOS × RPC. The base bid serves the placement with the lowest
   ideal CPC; each other placement's adjustment = its ideal CPC ÷ that lowest one − 1,
   in %, rounded to 5 %, capped at 900 %.
4. Move by steps: at most +50 points or −50 % of the current adjustment at a time.
5. A placement whose ACOS is over target with RPC lower than the others: adjustment to
   0 %, and if it is the base placement, a lower base bid (see `amazon-ads-break-even-bids`).
6. Dynamic bids "up and down" can add up to 100 % on top of search on their own: with
   that strategy, keep the top of search adjustment lower, and say so.
7. Off Amazon (other sites, apps) has no adjustment: if it spends without selling, say
   it, and that the lever is the targets' bids or the campaign's bidding strategy.

## A. With the Gloriads connector

1. `get_account`, `get_account_context` (target ACOS).
2. The account's picture: `get_placements_report` with `range` "last_30_days" (or
   "last_60_days"), `compare` "previous_period": each ad type's figures by placement,
   and Sponsored Products' spend and sales off Amazon per marketplace, in USD.
3. Each campaign's placements: `request_custom_report` with `group_by` "placement"
   (one row per campaign and placement), `time_unit` "summary", the last 30 to 60 days,
   then `get_custom_report` with its `report_id` (a few minutes; 3 such reports per
   account per day). Campaign names: `list_campaigns`.
4. Apply the method, then `propose_placement_change` per marketplace (connector
   reference): `top_of_search`, `product_page`, `rest_of_search` (and `home_page` for
   Sponsored Brands), a percentage or a move in points. Its preview shows each
   campaign's current and new adjustments. A lower base bid: `propose_bid_change`.

## B. Without an account: a Placement report

Ask for a Sponsored Products **Placement** report, time unit **Summary**, last 30 or 60
days (the console keeps 90), and each campaign's current placement adjustments (Campaign
manager → the campaign → Bid adjustments) if the advertiser knows them.

1. Normalise the columns (reference). One row per `Campaign Name` + `Placement`; note
   each campaign's `Bidding strategy`.
2. Apply the method per campaign.
3. Give, per campaign: placement, clicks, ACOS, RPC, current adjustment, new adjustment.

## The answer

1. The account by placement: share of spend, ACOS, RPC, conversion rate per placement.
2. Per campaign, the new adjustments and the reason in one line.
3. What stays unchanged for lack of clicks.
4. Offer to prepare them (path A: as proposals to approve).
