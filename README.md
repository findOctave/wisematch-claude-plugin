<img src="assets/logo-blue.png" alt="WiseMatch" width="160">

# WiseMatch plugin for Claude

Find in-network licensed mental health providers (therapists and medication-management clinicians) by state, insurance, reason for care, language, and availability. Results come with upcoming openings and booking links. The plugin never books or cancels appointments in chat.

WiseMatch is owned by Octave Health Group.

## What's inside

| Path | Purpose |
| --- | --- |
| `.claude-plugin/plugin.json` | Plugin manifest |
| `.claude-plugin/marketplace.json` | Lets this repo be added as a plugin marketplace |
| `.mcp.json` | Connects the remote WiseMatch MCP server at `https://pluto.wisematch.com/mcp` |
| `skills/search-providers/SKILL.md` | Conversation flow for collecting filters, searching, and presenting results |
| `skills/search-providers/references/mcp-contract.json` | Snapshot of both tools' input schemas from `tools/list` |
The MCP server exposes two read-only tools: `search_providers` and `render_provider_results`.

## Install

### Claude Code

```
/plugin marketplace add <git-url-of-this-repo>
/plugin install wisematch@wisematch
```

For local development, point the marketplace at a checkout instead:

```
/plugin marketplace add /path/to/wisematch-claude-plugin
```

### Claude Desktop and claude.ai

Install the plugin from this marketplace where plugins are supported (Cowork), or add `https://pluto.wisematch.com/mcp` as a custom connector.

## How results are shown

- **Claude Desktop and claude.ai** render the provider results widget inline (MCP Apps, `ui://wisematch/provider-results/...`).
- **Claude Code** has no widget surface. The skill still calls `render_provider_results`, then shows a markdown table with each provider's name linked to booking, specialties, insurance, and next availability.

## Privacy

WiseMatch's privacy policy: [https://www.wisematch.com/privacy](https://www.wisematch.com/privacy)

## Keeping in sync

The skill is adapted from `pluto/pluto/mcp/chatgpt/skills/search-providers/SKILL.md` in the pluto repo, which is the upstream source. The Claude copy differs in its question-tool guidance, its rendering rules for hosts without widgets, and its host-rendering section. The skill never pins the widget URI; it reads `_meta.ui.resourceUri` from `tools/list`.

To refresh the contract snapshot, call `tools/list` on the server and replace `references/mcp-contract.json`. Then bump the plugin version in `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`.
