---
name: amazon-ads-client-report
description: "Write an agency's monthly Amazon Ads report for a client: results against the previous month and the goal, what drove them, the work done and its effect, and the plan for next month, in plain language a client reads in two minutes. Use for a client report, monthly PPC report, agency reporting, a performance recap or a report for my boss. Reads live data through the Gloriads connector, or works without an account on Campaign reports exported from the Amazon Ads console."
license: MIT
metadata:
  author: Gloriads
  version: "1.0.0"
---

# Monthly client report

A client wants three answers: did it work, why, and what happens next. Figures support
the answers; they are not the report.

## Before you start

- Read `references/gloriads-connector.md` when the Gloriads tools are in your tool list,
  and follow **A**.
- Otherwise read `references/amazon-console-csv.md`, ask for the reports of **B**, and
  follow **B**.
- Ask once: which client (advertiser and marketplaces), the month, the client's goal
  (target ACOS, ROAS, sales or new customers), the language and the agency's name.

## A. With the Gloriads connector

1. `get_account`, `list_marketplaces` (pick the client's `advertiser_id` and
   marketplaces), `get_account_context` (its target ACOS).
2. Results: `get_summary` with `start_date` and `end_date` of the month, `compare`
   "previous_period", then again with `compare` "same_period_last_year", filtered to the
   client's `marketplaces`.
3. The month's shape: `get_timeline` (`granularity` "day").
4. Drivers: `get_products_report` (`compare` "previous_period", `sort` "sales"),
   `get_campaigns_report` (`days` 30), and `get_placements_report` if a placement moved.
5. Work done: `list_activity` over the month (campaigns created, rules' changes,
   negatives, bids) and `list_activity_lines` for the larger operations.
6. The monthly e-mail: `list_client_reports` says whether Gloriads already sends this
   client a report (link, PDF and e-mail, under the agency's brand). If not, offer
   `propose_create_client_report` (monthly, its send day, 1 to 5 recipients: ask for
   the addresses, never guess one); to change one, `propose_update_client_report`. The
   narrative written here can go in the note of its next e-mail.

## B. Without an account: two Campaign reports

Ask for a **Campaign** report (Sponsored Products, and Sponsored Brands and Display if the
client runs them), time unit **Summary**, for the month, and the same for the month
before. A **Daily** report of the month adds its shape. What the agency did that month,
in a few lines, makes the "Work done" section.

1. Normalise the columns (reference). Sum per period; recompute ACOS, ROAS, CPC,
   conversion rate.
2. Per campaign: the change in spend and sales between the two months; the five that
   explain most of the change.

## Write it

- **Headline**: one sentence on the month against the goal ("Sales up 18 % at a 24 % ACOS,
  under the 28 % goal").
- **Results**: spend, sales, ACOS (or ROAS), orders, with the previous month and, when
  known, the same month last year. One currency per table.
- **Why**: two or three drivers, each a fact from the figures (a product, a campaign, a
  placement, a change in CPC or conversion, a season).
- **Work done**: what was changed and what it did, from the activity: "negated 140
  search terms that had spent 1,200 with no sale".
- **Next month**: three actions, each with the result it aims at.
- Plain words, no jargon without its meaning, no blame on Amazon without a figure.
- Format: Markdown by default; HTML or PDF when the assistant can create files and the
  agency asks, with the agency's name, never Gloriads', on the cover.
