---
name: amazon-ads-rules-audit
description: "Audit Amazon Ads automation rules against the account's real data: rules that never fire, rules too strict or too loose, rules that fight each other, rules that judge on incomplete sales, and the spend no rule covers, with a corrected version of each. Use for a rules audit, bid rules, automation not working, a rule that never triggers, or conflicting rules. Reads live data through the Gloriads connector, or works without an account on rules pasted as text and a Targeting report exported from the Amazon Ads console."
license: MIT
metadata:
  author: Gloriads
  version: "1.0.0"
---

# Rules audit

A rule is only as good as the rows it catches. Test each rule on the account's own last
30 days, then on the others.

## Before you start

- Read `references/gloriads-connector.md` when the Gloriads tools are in your tool list,
  and follow **A**.
- Otherwise read `references/amazon-console-csv.md`, ask for what **B** needs, and
  follow **B**.
- Ask once: the target ACOS, and what each rule is meant to do when its name does not
  say.

## The checks, for each rule

1. **Never fires**: no object matched in its recent runs (or, tested on the data, no row
   meets all its conditions). Name the condition that blocks it: the one no row passes.
2. **Too strict**: matches, but a threshold sits above almost every row (for example
   clicks ≥ 50 in 7 days when 95 % of targets get under 12). Propose the threshold that
   catches the rows it was written for.
3. **Too loose**: matches more than 30 % of the objects it reads, or acts on rows with
   under max(10, 1.5 ÷ CVR) clicks: decisions on noise.
4. **Judges on incomplete sales**: a window that ends today or yesterday, or shorter
   than the attribution window (7 days for sellers, 14 for vendors and books), when it
   cuts bids or pauses for lack of sales.
5. **Compounds**: runs more often than its window renews (hourly on a 14-day window)
   and changes by a percentage each time, with no cooldown or floor.
6. **Conflicts**: two rules that can act on the same object with opposite actions
   (raise and lower, pause and enable, negate and harvest), or change the same bid in
   the same run. Say which one wins.
7. **Gaps**: targets or search terms that spent without selling over 30 days and that no
   rule catches.

## A. With the Gloriads connector

1. `get_account`, `get_account_context`.
2. `list_rules` with `include_logic` true: each rule's IF / ELSE IF / ELSE, conditions,
   actions, schedule, on or off, and its last run. `get_rule` for one in full.
3. `list_rule_runs` per rule that is on: objects examined, matched and changed in its
   last 20 runs.
4. `get_rule_settings`: who wins when two rules disagree (safest, first, all), the last
   day of figures rules read, how many days new campaigns are left alone.
5. `list_strategies` and `list_dayparting_schedules`: rules turned on together, and the
   hours that pause campaigns or move bids, which can clash with a bid rule.
6. Test on Amazon's real figures: `test_rule` on a saved rule (`rule_id`) or a corrected
   one (`name` + `logic`), then `get_rule_test` with its `test_id` (a few minutes): how
   many objects it would change, and which. Nothing changes.
7. Propose the fixes (connector reference): `propose_rule_edit` (a rule that is on is
   approved in Gloriads), `propose_rule` for a new rule (saved off), `propose_rule_off`
   for one that does harm. The person turns rules on in Gloriads → Rules.

## B. Without an account: the rules and a report

Ask for:

- the rules, as text or a screenshot (from any tool, a spreadsheet, or Amazon's own
  budget and bid rules): conditions, actions, window, schedule, which campaigns;
- a Sponsored Products **Targeting** report, time unit **Summary**, over each rule's
  window (or 30 days), and a **Search term** report for search term rules.

1. Normalise the columns (reference).
2. Write each rule as a filter over the rows, then count the rows each condition keeps,
   alone and together.
3. Run the seven checks. For conflicts, apply every rule to every row and list the rows
   two rules change in opposite ways.

## The answer

1. Table: rule, what it is meant to do, rows matched (or runs that changed something),
   verdict (fine / never fires / too strict / too loose / incomplete sales / compounds /
   conflicts), the reason in one line.
2. For each rule to fix: the corrected conditions and actions, written out.
3. Conflicts: the pairs, the objects concerned, and which rule should win.
4. Gaps: the spend no rule catches, and a rule that would.
5. Offer to prepare the corrected rules (path A: saved switched off, for the person to
   test and turn on).
