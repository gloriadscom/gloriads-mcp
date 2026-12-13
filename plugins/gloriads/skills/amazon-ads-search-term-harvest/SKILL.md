---
name: amazon-ads-search-term-harvest
description: "Harvest the customer search terms that already sell in auto, broad and phrase campaigns into exact match keywords (and ASINs into product targets), with a starting bid each and the negative that stops the source campaign competing. Use for search term harvesting, keyword harvesting, moving winners to exact, or which search terms to add as keywords. Reads live data through the Gloriads connector, or works without an account on a Search term report exported from the Amazon Ads console."
license: MIT
metadata:
  author: Gloriads
  version: "1.0.0"
---

# Search term harvest: winners to exact match

Searches that sold through an auto, broad or phrase target become exact keywords with
their own bid; the source ad group gets a negative exact so the two do not bid against
each other.

## Before you start

- Read `references/gloriads-connector.md` when the Gloriads tools are in your tool list,
  and follow **A**.
- Otherwise read `references/amazon-console-csv.md`, ask for the report of **B**, and
  follow **B**.
- Ask once: the target ACOS per marketplace, and where harvested keywords go (an existing
  manual exact campaign per product, or a new one, created paused).

## What qualifies

- Orders ≥ 2 over the window (≥ 3 for a term with more than 30 clicks), and ACOS ≤
  target (≤ 1.2 × target when it has 5 orders or more: exact match usually lowers it).
- Not already an exact keyword of the same product's ad groups.
- An ASIN "search term" (B0…, or an ISBN-10 for books) becomes a product target, not a
  keyword.
- Starting bid = target ACOS × (sales ÷ clicks) of the term, never above 1.3 × its
  current average CPC.
- Leave out terms that hold a competitor's brand unless the advertiser asks for them.

## A. With the Gloriads connector

1. `get_account`, `get_account_context` (target ACOS), `list_products` (each product's
   campaign roles: auto, broad, phrase, exact, product, and whether « Keep the structure
   clean » is on).
2. Per marketplace: `get_search_terms_report` with `group_by` "search_term", `days` 90
   (30 for a large account), `sort` "purchases". Keep the rows that qualify; each row
   says whether it is already an exact keyword and which ad groups served it.
3. Find the destination: the product's exact campaign (`list_products` roles), or
   `list_campaigns` with `targeting` "manual" and `list_ad_groups`. Check the starting
   bids against Amazon's: `get_keyword_bid_suggestions` (up to 300 keywords).
4. Propose (connector reference): `propose_add_targets` for the exact keywords (and the
   ASINs as product targets) with their bids in the destination ad groups, then
   `propose_add_negatives` for a negative exact of each term in its source ad groups.
5. One product whose campaigns compete for the same searches: `propose_fix_structure`
   does both halves at once. With « Keep the structure clean » on, Gloriads already
   moves winners to exact by itself: say so instead of proposing them twice
   (`propose_product_roles`, then `propose_keep_structure_clean`, turns it on, approved
   in Gloriads).

## B. Without an account: a Search term report

Ask for a Sponsored Products **Search term** report, time unit **Summary**, last 65 days
(the console's longest).

1. Normalise the columns (reference). Sum per `Customer Search Term` + `Campaign Name` +
   `Ad Group Name`.
2. Already exact: a row with `Match Type` EXACT whose `Targeting` equals the term.
3. Apply "What qualifies" per term (summed over its rows), then list where it came from.
4. Give two lists to paste: the exact keywords with their bids, per destination ad
   group; the negative exact keywords, per source ad group.

## The answer

1. Table: search term, orders, sales, ACOS, clicks, current CPC, source campaign and ad
   group, new bid.
2. Product targets (ASINs) apart, with their bid.
3. The negatives for the source ad groups.
4. Offer to prepare them (path A: as proposals to approve; campaigns created paused).
