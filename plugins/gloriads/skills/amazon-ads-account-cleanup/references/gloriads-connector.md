# Working with the Gloriads connector

Gloriads (https://gloriads.com) runs Amazon Ads (Sponsored Products, Sponsored Brands,
Sponsored Display, Streaming TV) by rules. Its remote MCP server is
`https://gloriads.com/api/mcp`. When its tools are in your tool list (`get_account`,
`list_marketplaces`, `get_summary`…), read the account live instead of asking for files.

## Connect it

- claude.ai, Claude Desktop: Claude's connector directory (search "Gloriads"), or
  Customize → Connectors → Add custom connector → `https://gloriads.com/api/mcp`.
- ChatGPT: the Gloriads plugin in ChatGPT's plugin directory → Connect.
- Claude Code: the `gloriads` plugin (`/plugin marketplace add gloriadscom/gloriads-mcp`,
  then `/plugin install gloriads@gloriads`), then `/mcp` → gloriads → Authenticate.
- Gemini, Grok, Cursor, VS Code and others: https://gloriads.com/docs/api/connect-an-ai-assistant

If a Gloriads tool answers 401 or "not connected", tell the person to reconnect it (in
Claude Code: `/mcp`). If `get_account` says no Amazon Ads account is connected, the
connection to Amazon is made in Gloriads (https://gloriads.com/app); stop there.

## Read first, every conversation

1. `get_account`: subscription, Amazon Ads connection, and how fresh the figures are
   (`performance_data.last_date`, `synced_at`, `is_syncing`). Say how fresh they are.
2. `get_account_context`: in one call, each marketplace's currency, time zone, target
   ACOS and monthly budget, the labels and their target ACOS, the "never negate" words
   and ASINs (never propose them as negatives) and the settings every rule follows.
3. `list_marketplaces`: one row per advertiser and country, with its `id` (the
   `marketplace_id` other tools take).

## Answers in one call

| Question | Tool |
| --- | --- |
| What needs attention now? | `audit_account` (findings, the most serious first, each with its fix and link) |
| What costs without selling? | `find_wasted_spend` (7, 14 or 30 days) |
| What moved, and what did Gloriads change? | `what_changed` (7 or 14 days against the days before) |
| Why did ACOS move? | `explain_acos_change` |
| Every campaign with its figures | `get_campaigns_report` (1, 7, 14, 30 or 60 days, one marketplace) |
| Every keyword and target, every search term | `get_targets_report`, `get_search_terms_report` |
| Something no tool answers at once | `request_custom_report`, then `get_custom_report` (3 per account per day: try the others first) |

## Rules for every answer

- Never estimate or invent a figure. If a tool fails or returns nothing, say so.
- Give the period (first and last day), the time zone and the currency of each figure.
  Totals (`get_summary`, `get_timeline`, `get_products_report`) are in the account's
  currency; campaign, target and search term amounts are in each marketplace's own
  currency. Never add amounts of two currencies.
- `meta.status` "preparing" or `meta.figures_status` "waiting": Amazon is still
  preparing it. Call again shortly, or tell the person to ask again in a moment.
- A result with `next_cursor` is partial: fetch the next page when the answer needs it,
  or say the list shown is partial (`meta.truncated` too).
- Amazon revises the last 2 to 3 days for a while: do not judge a target on them alone.
- After a change made in the Amazon Ads console, `refresh_amazon_data` reads the
  marketplace again.
- Lead with the answer, then the few figures that support it, then the proposed fixes.

## Changing the account: propose, never apply on your own

A Gloriads connection is read-only unless its owner turned on "Read and write" in
Gloriads (AI agents page, https://gloriads.com/app/ai-agents, or Settings → API); only
then do the write tools appear in your tool list. A `propose_` tool never changes
anything by itself: Gloriads rereads Amazon, previews the change with the same code as
its own screens, and keeps the proposal 24 hours.

| To | Tool |
| --- | --- |
| Pause or turn back on campaigns, ad groups, targets | `propose_state_change` |
| Pause every ad of a product (out of stock) | `propose_switch_products` |
| Change bids | `propose_bid_change`, `propose_bids_within_limits` |
| Change daily budgets | `propose_budget_change` (a raise needs `change.limit`, the most a budget may reach: ask the person) |
| Monthly and portfolio budgets | `propose_monthly_budget`, `propose_portfolio`, `propose_portfolio_change` |
| Placement adjustments | `propose_placement_change` |
| Add negatives | `propose_add_negatives` |
| Add keywords and product targets | `propose_add_targets` |
| Advertise products | `propose_add_products` |
| Fix a product's overlapping campaigns | `propose_fix_structure`, `propose_product_roles`, `propose_keep_structure_clean` |
| Create campaigns (always paused) | `propose_create_sp_campaign`, `propose_create_sb_campaign`, `propose_create_display_campaign`, `propose_create_streaming_tv_campaign`, `propose_bulk_launch_sp`, `propose_apply_template`, `propose_copy_campaigns` |
| Rename, dates, bid strategy, portfolio | `propose_campaign_rename`, `propose_ad_group_rename`, `propose_campaign_settings` |
| Target ACOS, labels, product data | `propose_target_acos`, `propose_campaign_labels`, `propose_label_change`, `propose_product_business` |
| Protect brand words | `propose_add_never_negate` |
| Rules | `propose_rule` (saved off), `propose_rule_edit`, `propose_rule_off`; `test_rule` then `get_rule_test` to see what a rule would do |
| Archive (for good) | `propose_archive` |
| Undo an operation | `propose_undo_operation` |
| Client reports | `propose_create_client_report`, `propose_update_client_report` |
| Read or drop proposals | `get_proposal`, `list_proposals` (`status` "proposed"), `cancel_proposal` |

1. Call the tool that matches the change. Show the person the summary and the lines
   (object, before → after, why), then follow `approval.how` of the response.
2. `approval.channel` "chat": call `approve_proposal` only after the person says yes to
   THIS proposal, in this conversation. `approval.channel` "app": give them
   `approval.url`, where they click Apply in Gloriads.
3. `get_proposal` says when it is `applied`; every line is in Gloriads → Activity,
   "By AI agent", and can be undone there (or with `propose_undo_operation`).

What Gloriads enforces, whatever is asked (say why, never work around it):

- An archive is for good at Amazon: `propose_archive` is always approved by the person
  in Gloriads, never by a yes in the chat. To stop spend, pause instead.
- Campaigns are always created paused; the person starts them.
- A negative never holds one of the advertiser's "never negate" words or ASINs.
- Each proposal is capped in lines, and in how much one bid or budget may rise (50 %
  per line by default).
- Automations are switched on by the person in Gloriads: a rule or a strategy is saved
  off, a Dayparting schedule is created off, « Keep the structure clean » and changes to
  a rule that is on are approved in Gloriads.

No tool fits, or the connection is read-only: give the exact change (object, current
value, new value) and where to make it in Gloriads. Never describe a change as done
unless `get_proposal` says `applied`.
