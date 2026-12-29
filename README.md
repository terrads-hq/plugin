# Terrads for your coding agent

Make ad creatives for your brand's products from your coding agent, such as Claude Code or Cursor, or any MCP client. This repository is a plugin (Claude Code and Cursor) and an Agent Skill for the Terrads MCP server: the plugin signs in at `https://mcp.terrads.com/mcp`, and clients that send an API key connect to `https://terrads.com/api/mcp`.

The plugin signs in with your Terrads account in the browser, and connects without a plan: you can set up your brand and make your first image ad, which is free. Ads after that use credits, from a plan or a credit pack. Other agents use an API key, included with every Terrads plan and credit pack, from **Settings → Integrations → API keys** at terrads.com (shown once, when created).

## Install

**Claude Code plugin** (recommended — no API key needed). In a session:

```text
/plugin marketplace add terrads-hq/plugin
/plugin install terrads@terrads
```

or from a terminal:

```text
claude plugin marketplace add terrads-hq/plugin
claude plugin install terrads@terrads
```

Enable the plugin when asked. Then run `/mcp`, pick `terrads` and choose to sign in: your browser opens Terrads, you sign in, pick the team and select **Allow**. The plugin connects the `terrads` MCP server and installs the `terrads` skill.

**Cursor plugin** (no API key needed). Install [Terrads from the Cursor marketplace](https://cursor.com/marketplace/cursor/terrads), or search for it under **Customize** in Cursor's sidebar. When Cursor asks you to sign in, your browser opens Terrads, you pick the team and select **Allow**. This connects the server only; to add the skill, run the command below.

**Skill only**, for agents that manage their own MCP connections:

```text
npx skills add terrads-hq/plugin
```

Then connect the MCP server in your client with an API key, following https://terrads.com/docs/mcp. In Claude Code, the plugin already carries the skill, so install one or the other.

## What it does to your account

- Making ads spends your team's credits. For an image run, the skill asks `quote_run` for the exact price, agrees it with you and passes it as `maxCredits`. A video run is free to create and is charged when you approve its plan, at a price you agree first. If the price has gone above what you agreed, nothing is charged and the agent asks again.
- Results land in your team's library at terrads.com, next to the runs made in the app.
- A connection acts for the whole team you picked. Anything the agent creates, cancels or approves is visible to your team, and disconnecting it in **Settings → Integrations** (or revoking the key) stops it at once.

## How it signs in

The plugin connects to `https://mcp.terrads.com/mcp` and signs in with your Terrads account in the browser, the same sign-in claude.ai and ChatGPT use. Claude Code keeps the sign-in in the macOS keychain, or in its own credentials store where there is no supported keychain, and renews it on its own. This repository contains no key and no place to put one.

## Updating

In Claude Code: `/plugin marketplace update terrads`, then `/plugin update terrads@terrads`. Skill-only installs: `npx skills update`.

Updating from 1.2 to 1.3 changes how the plugin connects: it no longer uses the API key you entered. After updating, run `/mcp`, pick `terrads` and sign in once in the browser.

## Privacy and terms

https://terrads.com/privacy · https://terrads.com/terms

## License

MIT — see `LICENSE`.
