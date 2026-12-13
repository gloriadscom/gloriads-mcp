---
name: amazon-ads-amc-journeys
description: "Answer shopper journey questions with Amazon Marketing Cloud (AMC): which ad types sell together, how long shoppers take to buy, which keywords open journeys, how many buyers are new to the brand, reach and frequency, then turn the answer into audiences for the campaigns. Use for AMC, Amazon Marketing Cloud, path to purchase, time to conversion, new to brand, ad overlap, AMC SQL or AMC audiences. Reads live data through the Gloriads connector, or works without an account on queries run in the advertiser's own AMC workspace."
license: MIT
metadata:
  author: Gloriads
  version: "1.0.0"
---

# Shopper journeys with Amazon Marketing Cloud

AMC joins every ad a shopper saw or clicked to what they bought, across ad types. Ask it
a precise question, aggregate enough for AMC to show the answer, then put the answer to
work as an audience.

## Before you start

- Read `references/gloriads-connector.md` when the Gloriads tools are in your tool list,
  and follow **A**.
- Otherwise read `references/amazon-console-csv.md` and follow **B**.
- Agree on the question, the marketplace and the window (30, 90 or 365 days; longer
  windows take longer and show more).

## Writing AMC SQL

- Read the table's columns before writing (`sponsored_ads_traffic` for impressions and
  clicks, `amazon_attributed_events_by_conversion_time` for attributed purchases,
  `conversions` for every purchase): names differ from the console reports.
- Aggregate: AMC hides any group with too few shoppers (its cells come back empty). Group
  by ad type, campaign or week, not by a rare keyword.
- Never `SELECT *`, never `ORDER BY` outside a window function, never `GETDATE()`, and
  never a shopper identifier (`user_id`) in the final `SELECT`: use it only to join and
  count (`COUNT(DISTINCT user_id)`).
- Typical questions: shoppers who saw Sponsored Brands AND Sponsored Products against one
  type only (purchase rate of each group); days from first ad to purchase; keywords whose
  clicks come before purchases made through other ads; new-to-brand buyers per campaign;
  reach and frequency per week.

## A. With the Gloriads connector

1. `get_account`, `list_marketplaces`, then `list_amc_audiences` with the marketplace:
   its AMC workspace must say `ready`. An AI never opens a workspace (Amazon creates it
   for good): if it is not ready, the person opens it in Gloriads → Shopper journeys.
2. Ready-made answers first: `get_shopper_journeys` (`days` "30", "90" or "365"): the
   path to purchase across ad types, time to purchase, keywords that open journeys, new
   customers.
3. Anything else: `list_amc_workflows` (saved queries), `list_amc_tables` and
   `get_amc_table` (the columns), then `run_amc_query` (`sql`, or a saved
   `workflow_id`) and `get_amc_query_result` with its `query_id` until it succeeds. Five
   runs per marketplace per day; the same question within 7 days answers from the kept
   result. A query worth keeping: `propose_amc_workflow`.
4. Put it to work (connector reference): `propose_create_audience` (`source` "gloriads":
   cart abandoners, shoppers who clicked or saw the ads without buying, buyers, a
   look-alike; Amazon needs 2,000 people at least), then, once `ready`,
   `propose_amc_audience_boost` (raise Sponsored Products or Brands bids for those
   shoppers) or `propose_amc_audience_targets` (target them in Sponsored Display).
   These are approved in Gloriads by default.

## B. Without Gloriads: the advertiser's own AMC workspace

The advertiser needs access to an AMC workspace (Amazon Marketing Cloud, in the Amazon
Ads console). Then:

1. Write the SQL for their question, following "Writing AMC SQL", and give it to them to
   paste in the AMC query editor, with the window to pick.
2. Ask for the result exported as CSV, read it, and say which rows AMC hid (empty cells).
3. Give the audience to build from the answer (who, which window, which campaigns) and
   where it goes: a bid boost on Sponsored Products or Brands, or a target in Sponsored
   Display.

## The answer

1. The question in one line, then the answer with its figures, window and marketplace.
2. The SQL used (path A: or the ready-made analysis) so it can be run again.
3. What AMC hid, and what that does and does not change.
4. The audience to build and where to use it, with the expected effect; offer to prepare
   it (path A: as proposals).
