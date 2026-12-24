# Gloriads MCP server — Amazon Ads for AI agents

[![MCP Badge](https://lobehub.com/badge/mcp/gloriadscom-gloriads-mcp)](https://lobehub.com/mcp/gloriadscom-gloriads-mcp)

[Gloriads](https://gloriads.com) is an Amazon Ads automation platform that creates, monitors and optimizes Sponsored Products, Sponsored Brands, Sponsored Display and Streaming TV campaigns for 3P sellers, 1P vendors, brands, authors and agencies, by rules you control or through your own AI agent, such as Claude or ChatGPT, with your approval.

Its **remote MCP server** lets your AI assistant (Claude, ChatGPT, Gemini, Grok, Claude Code, Codex, Cursor, VS Code or any MCP client) **read your whole Amazon Ads account** and, when you allow it, **propose changes that you approve**: nothing changes until you say yes, every change is logged and can be undone in one click.

| | |
| --- | --- |
| Endpoint | `https://gloriads.com/api/mcp` |
| Transport | Streamable HTTP |
| Official MCP Registry | `com.gloriads/amazon-ads` |
| Access | Read-only by default. Switch a connection to **Read and write** in Gloriads and your AI proposes changes for you to approve |
| Sign-in | OAuth (claude.ai, ChatGPT, Gemini, Grok, Claude Code, Gemini CLI) or an API key in `Authorization: Bearer <key>` |
| Price | Included in every Gloriads plan and in the free trial |
| Overview | https://gloriads.com/amazon-ads-mcp |

Full guide: https://gloriads.com/docs/api/connect-an-ai-assistant

## Connect in one click

- **Claude** (claude.ai, Claude Desktop): Gloriads is in [Claude's connector directory](https://claude.ai/directory/gloriads). Click **Connect**, sign in to Gloriads, click **Allow**.
- **ChatGPT**: Gloriads is in [ChatGPT's plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6b1a7b7e64488191b4ed1970745a49de) (shown to signed-in ChatGPT users). Click **Connect**, sign in to Gloriads, click **Allow**.
- **Claude Code**: install the Gloriads plugin, the connector and the skills in one go:

  ```text
  /plugin marketplace add gloriadscom/gloriads-mcp
  /plugin install gloriads@gloriads
  ```

  Then `/mcp` → **gloriads** → **Authenticate**: sign in to Gloriads and click **Allow**.

- **Grok Build, Grok Bot and Cursor**: the same plugin, with two rules (read first, change only by approved proposal; the guardrails on bids, budgets, negatives and archives) and an `amazon-ads-manager` subagent. Add it from the Plugins marketplace (search "Gloriads"), or as a team marketplace from this repository (`.cursor-plugin/marketplace.json`). Sign in to Gloriads and click **Allow** when the gloriads server asks.

Every other client: see [Connect it by hand](#connect-it-by-hand).

## What you can ask

- "How did my ads do last month, and in which marketplace did I spend the most?"
- "Is my ACOS better than the month before? Why did it go up last week?"
- "Which keywords and search terms spent money without a single sale this month?"
- "Which words in my search terms cost the most without selling? Make them negatives."
- "Which search terms should become exact keywords, and at what bid?"
- "What should I bid on each keyword to stay at a 25% ACOS?"
- "Which campaigns run out of budget, and how much do they miss?"
- "Is top of search worth its bid adjustment on my best campaigns?"
- "Which of my rules never fire, and which ones fight each other?"
- "What did my rules change this week, bid by bid?"
- "Pause the keywords that spent more than $50 without a sale in the last 30 days."
- "Which campaigns have been paused for months with no impressions? Prepare their archive."
- "Do shoppers who see my Sponsored Brands ads buy more often? Build an audience from it."
- "Plan the launch of my new product on Amazon US."
- "Write this month's report for my client."

## Changes by proposal: the AI agent that cannot burn your money

A connection is **read-only** until its owner switches it to **Read and write** in Gloriads (AI agents page, or Settings → API). Then:

1. Your AI calls a `propose_…` tool. Gloriads previews the change with the same code as its own screens: the lines, before → after, and why.
2. You approve it, in the chat or with the **Apply** button in Gloriads. You choose, per kind of change, where approval happens: by default, lowering bids, pausing and negatives can be approved in the chat; raises and new campaigns in Gloriads.
3. Gloriads applies it through its single write path: it rereads Amazon, logs every line in **Activity** ("By AI agent"), and you can undo it in one click.

Guardrails Gloriads enforces whatever the AI asks: an archive, which Amazon never undoes, is always approved by you in Gloriads, never by a yes in the chat; new campaigns are created paused; a negative never holds one of your "never negate" words or ASINs; each proposal is capped in lines and in how much a bid or budget can rise; and turning on a rule, a strategy or dayparting stays a decision you make in Gloriads.

## Skills

Fourteen ready-made skills turn your assistant into an Amazon Ads analyst. They run live with the connector, and they also work **without a Gloriads account**, on a report exported from the Amazon Ads console. Free, no e-mail, MIT licensed: https://gloriads.com/amazon-ads-mcp/skills

| Skill | What it does |
| --- | --- |
| `amazon-ads-weekly-audit` | The last 7 days against the 7 before, what leaks, what to scale, the five fixes worth the most |
| `amazon-ads-wasted-spend` | Keywords, targets and search terms that spend without selling, with the fix for each |
| `amazon-ads-negative-ngrams` | Words and 2–3 word phrases that cost without selling across many searches, as safe negatives |
| `amazon-ads-search-term-harvest` | Searches that already sell, moved to exact match with a bid and the negative that stops the overlap |
| `amazon-ads-break-even-bids` | Every bid from its revenue per click and your target or break-even ACOS |
| `amazon-ads-placements` | Top of search, rest of search and product pages, and each campaign's placement adjustments |
| `amazon-ads-budget-check` | Campaigns out of budget, the sales they miss, where a raise pays, the month's pace |
| `amazon-ads-portfolio-budgets` | Monthly budgets and portfolio caps: the month's pace and a split by product line or client |
| `amazon-ads-acos-diagnosis` | Why ACOS rose or sales fell: CPC, conversion or order value, where, and what changed |
| `amazon-ads-rules-audit` | Rules that never fire, are too strict or too loose, fight each other, and the spend no rule covers |
| `amazon-ads-account-cleanup` | Dead, wasteful and overlapping campaigns: what to pause, fix, rename, and archive last |
| `amazon-ads-product-launch` | Campaigns, keywords, competitor ASINs, bids and budgets for a launch, and its review schedule |
| `amazon-ads-amc-journeys` | Amazon Marketing Cloud questions (paths, time to purchase, new to brand) and the audiences they lead to |
| `amazon-ads-client-report` | An agency's monthly client report in plain language |

The skills live in [`plugins/gloriads/skills/`](plugins/gloriads/skills/). Install them with the Claude Code or the Grok/Cursor plugin above, or download them as ZIPs for claude.ai, ChatGPT and Codex from https://gloriads.com/amazon-ads-mcp/skills.

## Connect it by hand

### claude.ai and Claude Desktop

Customize → Connectors → Add → **Add custom connector**: name `Gloriads`, URL `https://gloriads.com/api/mcp`, then **Connect**, sign in to Gloriads and click **Allow**. No key to copy.

### ChatGPT (developer mode)

Settings → turn on developer mode → Plugins → **New plugin**: name `Gloriads`, Server URL `https://gloriads.com/api/mcp`, Authentication **OAuth**, then sign in to Gloriads and click **Allow**.

### Gemini

On gemini.google.com: Settings → **Connected Apps** → Custom apps → **Add a custom app**, paste `https://gloriads.com/api/mcp`, click **Next**, then sign in to Gloriads and click **Allow**. It then works in the Gemini mobile app too.

### Grok

On grok.com: **Connect apps** → **Add a custom connector**: name `Gloriads`, Server URL `https://gloriads.com/api/mcp`, Headers empty, then **Add MCP**, sign in to Gloriads and click **Allow**. Grok's free plan is enough.

### Gemini CLI

This repository is a Gemini CLI extension (`gemini-extension.json`):

```bash
gemini extensions install https://github.com/gloriadscom/gloriads-mcp
```

The first call opens Gloriads in your browser (or run `/mcp auth gloriads`): sign in and click **Allow**. No key to copy.

### Claude Code with an API key

Create a key in Gloriads (Settings → API → Create a key), then:

```bash
claude mcp add --transport http gloriads https://gloriads.com/api/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

### Cursor

Put your key in the `GLORIADS_API_KEY` environment variable, then use [`examples/cursor-mcp.json`](examples/cursor-mcp.json) as `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project).

### VS Code

Use [`examples/vscode-mcp.json`](examples/vscode-mcp.json) as your user MCP configuration or `.vscode/mcp.json`. VS Code asks for the key once and remembers it.

## Tools

Read tools (every connection):

| Area | Tools |
| --- | --- |
| Account | `get_account`, `get_account_context`, `audit_account`, `list_marketplaces`, `list_notifications`, `get_ad_type_access` |
| Performance | `get_summary`, `get_timeline`, `explain_acos_change`, `what_changed`, `get_campaigns_report`, `get_products_report`, `get_placements_report`, `get_impression_share`, `get_hourly_report`, `get_budget_insights` |
| Keywords and search terms | `get_targets_report`, `get_search_terms_report`, `find_wasted_spend`, `get_keyword_bid_suggestions`, `get_product_recommendations` |
| Custom reports | `list_custom_reports`, `get_custom_report` |
| Structure | `list_campaigns`, `list_ad_groups`, `list_targets`, `list_ads`, `list_labels`, `list_portfolios`, `list_products` |
| Products | `get_product_stock`, `check_product_eligibility` |
| Templates and lists | `list_campaign_templates`, `get_campaign_template`, `list_library_lists`, `get_library_list`, `get_never_negate_lists` |
| Budgets and billing | `list_budgets`, `list_invoices`, `list_billing_profiles`, `get_billing_alerts`, `list_amazon_ad_offers`, `list_amazon_ad_credits` |
| Automation | `list_rules`, `get_rule`, `get_rule_settings`, `list_rule_runs`, `list_strategies`, `list_rule_templates`, `list_dayparting_schedules` |
| Activity | `list_activity`, `get_activity`, `list_activity_lines` |
| Amazon Marketing Cloud and audiences | `get_shopper_journeys`, `list_amc_audiences`, `list_amc_workflows`, `get_amc_workflow`, `list_amc_tables`, `get_amc_table`, `get_amc_query_result`, `list_audiences`, `list_audience_categories` |
| Beyond Sponsored ads | `get_streaming_tv_report`, `get_attribution_report` |
| Agencies and developers | `list_client_reports`, `list_test_accounts` |

Tools that read or ask Amazon without changing anything: `run_amc_query` (an Amazon Marketing Cloud query), `request_custom_report`, `test_rule` and `get_rule_test`, `forecast_campaign_performance`, `refresh_amazon_data`, `read_dsp_data`.

Write tools (connections switched to Read and write), each one a preview that waits for your approval, as described above:

| To | Tools |
| --- | --- |
| Pause or turn back on | `propose_state_change`, `propose_switch_products` |
| Bids, budgets, placements | `propose_bid_change`, `propose_bids_within_limits`, `propose_budget_change`, `propose_monthly_budget`, `propose_portfolio`, `propose_portfolio_change`, `propose_placement_change` |
| Keywords, targets, negatives, products | `propose_add_targets`, `propose_add_negatives`, `propose_add_products`, `propose_fix_structure`, `propose_add_never_negate` |
| Create (always paused) | `propose_create_sp_campaign`, `propose_create_sb_campaign`, `propose_create_display_campaign`, `propose_create_streaming_tv_campaign`, `propose_bulk_launch_sp`, `propose_apply_template`, `propose_copy_campaigns` |
| Settings | `propose_campaign_rename`, `propose_campaign_settings`, `propose_target_acos`, `propose_campaign_labels`, `propose_product_business` |
| Automations (saved off, turned on by you) | `propose_rule`, `propose_rule_edit`, `propose_rule_off`, `propose_strategy`, `propose_dayparting_schedule` |
| Amazon Marketing Cloud audiences | `propose_create_audience`, `propose_amc_audience_boost`, `propose_amc_audience_targets` |
| Archive (approved in Gloriads only) and undo | `propose_archive`, `propose_undo_operation` |
| Client reports | `propose_create_client_report`, `propose_update_client_report` |
| Proposals | `get_proposal`, `list_proposals`, `approve_proposal`, `cancel_proposal` |

## Try it without an account

The public demo key printed on the [API reference](https://gloriads.com/api-reference) works here too. It reads only the demo account's synthetic figures, at 60 requests per minute (5,000 a day).

## Limits

60 requests per minute and 10,000 per day per Gloriads account, shared with the REST API (`https://gloriads.com/api/v1`). Errors: https://gloriads.com/docs/api/errors

## Links

- Website: https://gloriads.com
- Amazon Ads MCP overview: https://gloriads.com/amazon-ads-mcp
- Skills: https://gloriads.com/amazon-ads-mcp/skills
- Pricing: https://gloriads.com/pricing
- API reference: https://gloriads.com/api-reference
- Glama: https://glama.ai/mcp/connectors/com.gloriads/amazon-ads
- Contact: https://gloriads.com/contact

This repository holds the server's public description, connection examples, and the Gloriads plugin for Claude Code (connector + skills). The server itself is hosted by Gloriads; there is nothing to install for it.

© GLORIADS LLC. Gloriads is an independent product, not affiliated with Amazon.
