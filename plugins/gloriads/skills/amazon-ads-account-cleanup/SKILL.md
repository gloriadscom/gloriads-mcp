---
name: amazon-ads-account-cleanup
description: "Clean up an Amazon Ads account: campaigns, ad groups and targets that no longer serve, spend without selling or duplicate each other, names that follow no convention, products advertised while out of stock, then what to pause, rename, regroup or archive for good, in that order. Use for an account cleanup, too many campaigns, a messy account, old paused campaigns, archiving campaigns or a naming convention. Reads live data through the Gloriads connector, or works without an account on a Campaign report and the bulk file exported from the Amazon Ads console."
license: MIT
metadata:
  author: Gloriads
  version: "1.0.0"
---

# Account cleanup

An account that grew for years hides its spend in hundreds of dead or overlapping
campaigns. Sort everything into keep, pause, rename or regroup, and archive, and archive
last: Amazon never undoes an archive.

## Before you start

- Read `references/gloriads-connector.md` when the Gloriads tools are in your tool list,
  and follow **A**.
- Otherwise read `references/amazon-console-csv.md`, ask for the files of **B**, and
  follow **B**.
- Ask once: the target ACOS, the naming convention the advertiser wants (offer
  `<product> | <ad type> | <targeting> | <marketplace>` if they have none), and whether
  anything must stay untouched (a seasonal campaign, a test).

## How to sort

| Verdict | When |
| --- | --- |
| **Keep** | Sold over the last 60 days at or near target ACOS |
| **Pause** | Enabled, spent over the last 30 days with no order and clicks ≥ max(10, 1.5 ÷ CVR); or its product is out of stock |
| **Fix** | Two campaigns or more of the same product bid on the same searches (one should keep each search, the others exclude it) |
| **Rename or regroup** | A name outside the convention; campaigns that belong in one portfolio or under one label |
| **Archive** | Paused or ended for 90 days or more with no impression since, or no longer used and the advertiser agrees. Only after the pause is clear, never to stop spend |

- A paused campaign keeps its history and can come back; an archived one cannot, and
  takes its ad groups, ads and targets with it. Archive only what the advertiser
  confirms, list by list.
- Never archive a campaign a rule or a Dayparting schedule still drives without saying
  which one.

## A. With the Gloriads connector

1. `get_account`, `get_account_context` (target ACOS, labels), `audit_account`
   (what is already flagged).
2. Per marketplace: `list_campaigns` (state, targeting, budget, labels) and
   `get_campaigns_report` with `days` 60, then 30: campaigns with activity, and
   `meta.campaigns_without_activity` for those with none.
3. Waste: `find_wasted_spend` (`days` 30) and `get_targets_report` (`without_sales` true)
   for targets to pause inside campaigns worth keeping.
4. Overlap: `list_products` (each product's campaign roles) and
   `get_search_terms_report` (`group_by` "search_term") for searches served by several
   campaigns of one product.
5. Stock: `get_product_stock` for the products of campaigns that stopped selling.
6. Structure: `list_portfolios`, `list_labels`.
7. Propose, in this order (connector reference): `propose_state_change` (pauses) and
   `propose_switch_products` (out-of-stock products); `propose_fix_structure` per
   product that competes with itself; `propose_campaign_rename`,
   `propose_campaign_labels`, `propose_campaign_settings` (portfolio, end date);
   `propose_archive` last, for the list the advertiser confirmed. An archive is always
   approved by the person in Gloriads, at the link the proposal gives.

## B. Without an account: a Campaign report and the bulk file

Ask for, from the Amazon Ads console:

- a **Campaign** report (Sponsored Products, and Brands and Display if used), time unit
  **Summary**, last 60 days;
- the bulk file: **Campaigns → Bulk operations → Download campaigns**. It holds every
  campaign, ad group, keyword and target with its state.

1. Normalise the columns (reference). Join the report's figures to the bulk file's
   campaign rows by campaign name.
2. Apply "How to sort". Overlap: in a Search term report, if given, the same search
   served by two campaigns of the same product.
3. Give the result as lists: to pause, to rename (old name → new name), to archive.
   The advertiser applies them in the bulk file they downloaded: on each row to change,
   set **Operation** to `Update` (new **State** or **Campaign Name**) or `Archive`,
   delete the rows that do not change, and upload it (Bulk operations → Upload
   campaigns).

## The answer

1. The account in one line: campaigns kept, to pause, to fix, to rename, to archive,
   and the spend of the last 30 days on what would be paused.
2. One table per verdict: campaign, marketplace, state, spend and orders (30 and 60
   days), the reason.
3. The new names, old → new.
4. The archive list on its own, with what each campaign takes with it, for the
   advertiser to confirm.
5. Offer to prepare it (path A: as proposals; archives approved in Gloriads).
