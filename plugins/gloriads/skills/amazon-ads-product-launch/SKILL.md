---
name: amazon-ads-product-launch
description: "Plan the Amazon Ads launch of a new product or book: campaign structure (auto, exact, phrase or broad, product targeting), keywords and competitor ASINs, starting bids and budgets from the break-even ACOS, negatives, and the review schedule for the first four weeks. Use for launching a product on Amazon, a new ASIN, a new book on KDP, a launch campaign structure, or how to start advertising a product. Reads the account through the Gloriads connector, or works without an account from the product's details and a keyword list."
license: MIT
metadata:
  author: Gloriads
  version: "1.0.0"
---

# Product launch plan

A launch buys data: which searches convert, at what cost. The structure keeps each
learning in its own place so the winners can be scaled and the losers cut early.

## Before you start

- Read `references/gloriads-connector.md` when the Gloriads tools are in your tool list,
  and follow **A**.
- Otherwise read `references/amazon-console-csv.md` and follow **B**.
- Ask: the product (ASIN or SKU, title, price, marketplace), its break-even ACOS (margin
  before ad spend ÷ price; a KDP book: royalty ÷ list price), how long the launch may run
  above it, and the daily budget for the whole launch.

## The structure (Sponsored Products first)

| Campaign | Targeting | Starting bid | Budget share |
| --- | --- | --- | --- |
| Auto | the four auto groups (close, loose, substitutes, complements) | Amazon's suggested bid | 25 % |
| Exact | 10 to 25 most relevant keywords | suggested bid, up to +20 % for the top 5 | 35 % |
| Phrase or broad | 10 to 20 broader keywords, for discovery | 70 % of the exact bid | 20 % |
| Product targeting | 10 to 20 competitor ASINs (higher price or weaker reviews) and the best category | suggested bid | 20 % |

- Without a suggested bid: launch bid = launch ACOS × price × expected conversion rate.
  Use the category's conversion rate if the advertiser knows it, and say the bid rests
  on that assumption.
- Daily budget per campaign = its share of the launch budget, and at least 10 × its bid,
  so it can buy enough clicks to learn.
- Negatives from day one: the brand words of competitors the advertiser does not want,
  and words that do not fit (used, free, the wrong size or format).
- Sponsored Brands and Display come once the brand has 3 products or more and the exact
  campaign has sold: say when.
- Names that sort and read: `<product> | SP | <targeting> | <marketplace>`.

## Review schedule

- Day 3: no impressions on a campaign → bids up 20 %.
- Week 1: targets with clicks ≥ max(10, 1.5 ÷ CVR) and no order → bid down or paused.
- Week 2: first harvest (searches with 2 orders or more → exact) and first negatives:
  the `amazon-ads-search-term-harvest` and `amazon-ads-negative-ngrams` skills.
- Week 4: bids to target ACOS (`amazon-ads-break-even-bids`); end of the launch ACOS when
  the planned date comes.

## A. With the Gloriads connector

1. `get_account`, `get_account_context` (target ACOS, "never negate" lists),
   `list_products` (the product's margin, phase and unit cost if set; else offer
   `propose_product_business`).
2. Keywords and targets: `get_product_recommendations` (Amazon's ranked keywords with
   suggested bids, and the ASINs to target, for the product), `get_keyword_bid_suggestions`
   for the person's own keywords, `list_library_lists` and `get_library_list` for lists
   the account saved, `get_search_terms_report` (`contains` = the product's main words,
   `sort` "purchases", `days` 365) for searches that already sell similar products.
3. Budget: `forecast_campaign_performance` sizes a plan's spend against clicks (not
   served in the United States yet).
4. Templates: `list_campaign_templates`, then `get_campaign_template`: when one fits,
   `propose_apply_template` instead of the table above.
5. Propose (connector reference): `propose_create_sp_campaign` per campaign (`also_in`
   for other marketplaces), or the whole launch as one plan with
   `propose_bulk_launch_sp`. Gloriads creates everything paused; the person starts it.
6. After the first harvest: `propose_product_roles` and `propose_keep_structure_clean`
   keep winners in exact by themselves (approved in Gloriads).

## B. Without an account

Ask for: the product details above, 5 to 10 competitor ASINs, and a keyword list. Without
one, the free Gloriads Keyword Tool (no account) gives Amazon's own search suggestions for
a word, per marketplace: https://gloriads.com/free-tools/amazon-keyword-tool. The free
break-even ACOS calculator: https://gloriads.com/free-tools/break-even-acos-calculator.

1. Sort the keywords: exact (the product, plainly), discovery (broader), excluded.
2. Fill the structure with them, the competitor ASINs and the bids.
3. Give each campaign as the fields of the console's campaign builder (Campaign manager
   → Create campaign → Sponsored Products): name, targeting, daily budget, bidding
   strategy (Dynamic bids, down only, for a launch), ad group, keywords with match type
   and bid, negatives.

## The answer

1. The launch in three lines: budget, launch ACOS and until when, the four campaigns.
2. Each campaign: targeting list, bids, budget, negatives.
3. The review schedule with the date of each step.
4. Offer to prepare the campaigns (path A: proposals created paused).
