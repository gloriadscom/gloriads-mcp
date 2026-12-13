---
name: amazon-ads-wasted-spend
description: "Find the Amazon Ads keywords, product targets and customer search terms that spend without selling, or sell far above target ACOS, and the fix for each: negative, lower bid or pause. Use for wasted ad spend, clicks without sales, bleeding keywords, money leaking or which search terms to negate. Reads live data through the Gloriads connector, or works without an account on Search term and Targeting reports exported from the Amazon Ads console."
license: MIT
metadata:
  author: Gloriads
  version: "1.0.0"
---

# Wasted spend: what costs without selling

Two lists, each with its fix: what spent and never sold, and what sells at an ACOS the
advertiser cannot afford.

## Before you start

- Read `references/gloriads-connector.md` when the Gloriads tools are in your tool list,
  and follow **A**.
- Otherwise read `references/amazon-console-csv.md`, ask for the reports of **B**, and
  follow **B**.
- Ask once: the target ACOS (or the break-even ACOS: margin before ad spend ÷ price),
  and the brand words that must never be negated.

## Thresholds

- CVR = orders ÷ clicks over the window, for the account (or the campaign when it has
  200 clicks or more).
- **Spent without selling**: no order, and clicks ≥ max(10, 1.5 ÷ CVR), or spend ≥
  target ACOS × average order value (the cost of one order at target).
- **Too expensive**: orders ≥ 1 and ACOS ≥ 1.5 × target, with clicks over the same
  threshold.
- Leave out terms whose last click is under 14 days old if they have fewer than 2 × the
  click threshold: their orders may still come in.

## A. With the Gloriads connector

1. `get_account`, `get_account_context` (target ACOS per marketplace, the "never
   negate" words and ASINs).
2. The total first: `find_wasted_spend` (`days` 30, `min_clicks` "10"): what targets
   with clicks and no sale cost, its share of spend, and the biggest per advertiser.
3. Every target: `get_targets_report` per marketplace that spent, with `days` 30,
   `without_sales` true, `min_clicks` = the threshold, `sort` "spend". Too expensive:
   the same with `sort` "acos", rows over 1.5 × target with enough clicks.
4. Every search term: `get_search_terms_report` with `group_by` "search_term", `days`
   30 (90 when the account is small), `without_sales` true, `min_clicks` = the
   threshold, `sort` "spend". Each row says where a negative would go.
5. Fixes, as proposals (connector reference):
   - a search term with no order: `propose_add_negatives`, a negative exact keyword in
     the ad group the report names (an ASIN: a negative ASIN);
   - a keyword or target with no order: `propose_bid_change` down to 50 % of its
     current CPC, or `propose_state_change` to pause it when clicks ≥ 3 ÷ CVR;
   - too expensive: `propose_bid_change` to the bid that hits target ACOS (target ACOS
     × sales ÷ clicks), never a cut of more than 50 % in one step.
   Gloriads leaves out any negative a "never negate" list protects and names it in the
   preview: repeat that to the person.

## B. Without an account: Search term and Targeting reports

Ask for, from the Amazon Ads console: a Sponsored Products **Search term** report and a
**Targeting** report, time unit **Summary**, last 30 days (60 for a small account).
Sponsored Brands search terms can be added the same way.

1. Normalise the columns (reference). Sum per `Customer Search Term` + `Campaign Name` +
   `Ad Group Name`, then per search term alone for the overview.
2. Apply the thresholds. Mark ASIN terms apart.
3. Targeting report: same thresholds per `Targeting` + `Match Type` + ad group.
4. Give the fixes as lists the advertiser pastes in the console: per ad group, the
   negative exact keywords (Campaign manager → the ad group → Negative targeting → Add
   keywords → Negative exact) and the negative ASINs; per target, the new bid or
   "pause".

## The answer

1. Total wasted over the window (spend with no order) and its share of total spend.
2. **Spent without selling**: table of term or target, campaign, ad group, clicks, spend,
   fix. The 20 largest; say how many more.
3. **Too expensive**: table with ACOS, orders, current bid or CPC, new bid.
4. What a fix saves: the spend of the fixed rows over the window, per month.
5. Offer to prepare the fixes (path A: as proposals to approve).

Do not negate a term that sold in another ad group or a term the advertiser names as a
brand; for repeated words across many terms, use the `amazon-ads-negative-ngrams` skill.
