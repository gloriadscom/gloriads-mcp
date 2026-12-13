---
name: amazon-ads-negative-ngrams
description: "Break Amazon Ads search terms into n-grams (single words and 2 or 3 word phrases), find the ones that cost without selling across many searches, and turn them into safe negative phrase keywords. Use for n-gram analysis, negative keyword research, words to exclude, or irrelevant traffic in auto and broad campaigns. Reads live data through the Gloriads connector, or works without an account on a Search term report exported from the Amazon Ads console."
license: MIT
metadata:
  author: Gloriads
  version: "1.0.0"
---

# Negative n-grams

One irrelevant word ("free", "used", "kids", a competitor's brand) can hide in hundreds of
searches that each spent too little to notice. Summed by n-gram, it shows.

## Before you start

- Read `references/gloriads-connector.md` when the Gloriads tools are in your tool list,
  and follow **A**.
- Otherwise read `references/amazon-console-csv.md`, ask for the report of **B**, and
  follow **B**.
- Ask once: the target ACOS, the brand words that must never be negated, and the words
  that describe the product (they must not be negated either).

## How to judge an n-gram

- An n-gram's figures are the sums over every search that holds it (a search counts once
  per n-gram, even when the word repeats).
- **Candidate**: no order, clicks ≥ max(10, 1.5 ÷ CVR) where CVR = the account's orders ÷
  clicks; or ACOS ≥ 2 × target with that many clicks.
- **Collateral check**, before any proposal: the sales of every search that holds the
  n-gram. If those searches sold, the n-gram is not a negative: a narrower 2 or 3 word
  n-gram may be.
- Prefer 2 and 3 word n-grams; a single word only when it is plainly irrelevant
  ("free", "pdf", "used", another brand) and passes the collateral check.
- Never: a "never negate" word, a word of the product's own title, a number or size
  alone.
- Negative phrase blocks every search containing the words in that order; negative exact
  blocks one search. Put the negative in each campaign where the n-gram spent (campaign
  level), or in the ad groups that served it.

## A. With the Gloriads connector

1. `get_account`, `get_account_context` (target ACOS, "never negate" words and ASINs).
2. Per marketplace: `get_search_terms_report` with `group_by` "ngram", `words` 1, then
   2, then 3, `days` 90 (30 for a large account), `without_sales` true, `min_clicks` = the
   threshold, `sort` "spend".
3. Collateral check: `get_search_terms_report` with `group_by` "search_term", `contains`
   = the n-gram, `sort` "sales": the searches that hold it and what they sold.
4. Find the campaigns where it spent (the search rows name their ad groups) and propose
   the negatives with `propose_add_negatives`: negative phrase, per ad group, or with
   only a `campaign_id` for every ad group of that campaign (connector reference).
5. A word that turned out to be the brand, an author or a series: offer
   `propose_add_never_negate`, so no rule or person ever negates it.

## B. Without an account: a Search term report

Ask for a Sponsored Products **Search term** report (and Sponsored Brands if used), time
unit **Summary**, the longest window the console allows (65 days).

1. Normalise the columns (reference). Lowercase each `Customer Search Term`, strip
   punctuation, skip ASIN terms.
2. For each term, list its distinct 1, 2 and 3 word n-grams. Sum clicks, spend, orders
   and sales per n-gram over the terms that hold it, and count those terms.
3. Apply "How to judge", collateral check included.
4. Give, per campaign, the negative phrase keywords to paste (Campaign manager →
   the campaign → Negative targeting → add negative keywords → Negative phrase).

## The answer

1. Table: n-gram, number of searches, clicks, spend, orders, sales of the searches that
   hold it, verdict (negative phrase / negative exact / keep, with the reason).
2. Per campaign, the negatives to add.
3. Spend over the window that these negatives would have blocked.
4. Offer to prepare them (path A: as proposals to approve).
