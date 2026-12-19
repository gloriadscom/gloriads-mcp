# Gloriads plugin for Claude Code

Amazon Ads in Claude Code, in one install:

- **The Gloriads MCP connector** (`https://gloriads.com/api/mcp`): Claude reads every
  marketplace and ad type of your Gloriads account (results, campaigns, keywords, search
  terms, placements, budgets, rules, Activity) and, once you switch the connection to
  "Read and write" in Gloriads, proposes changes that you approve.
- **14 Amazon Ads skills**: weekly audit, wasted spend, negative n-grams, search term
  harvest, break-even bids, placements, budget check, monthly and portfolio budgets,
  ACOS diagnosis, rules audit, account cleanup, product launch, AMC shopper journeys,
  client report. Each one also works without a Gloriads account, on a report exported
  from the Amazon Ads console (the AMC one, on queries run in your own AMC workspace).

## Install

```text
/plugin marketplace add gloriadscom/gloriads-mcp
/plugin install gloriads@gloriads
```

Then run `/mcp`, pick **gloriads** and **Authenticate**: Gloriads opens in your browser,
sign in and click **Allow**. No key to copy. With an API key instead (Settings → API in
Gloriads), see https://gloriads.com/docs/api/connect-an-ai-assistant.

### Grok Build, Grok Bot and Cursor

The same folder is a Grok Build / Cursor plugin (`.cursor-plugin/plugin.json`): the
connector, the skills, two rules (`rules/use-gloriads.mdc`, always on: read the account
first, change only through a proposal you approve; `rules/amazon-ads-guardrails.mdc`:
bids, budgets, negatives, new campaigns, archives) and the `amazon-ads-manager` subagent.
Add **Gloriads** from the Plugins marketplace, then sign in to Gloriads and click **Allow**
when the gloriads server asks.

## Use

Ask in plain words ("audit my Amazon ads for this week", "which search terms should I
negate?"), or type `/gloriads:` to pick a skill. Without a Gloriads account, attach the
report the skill asks for.

Every skill: https://gloriads.com/amazon-ads-mcp/skills. The connector:
https://gloriads.com/amazon-ads-mcp.

MIT License. Gloriads is an independent product, not affiliated with Amazon.
