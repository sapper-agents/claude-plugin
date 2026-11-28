# Sapper for Claude Code

Ask Claude whether Sapper watches a contract, what its bounty pot holds and how many findings were confirmed, and buy a one-off scan of a contract you control.

**Availability.** The plugin talks to Sapper's hosted MCP server, which is not open yet: it opens with Sapper's Elysium release. Until then the plugin installs, `claude mcp list` reports that it failed to connect to `sapper` because the MCP endpoint was not found, and the skill tells you the server is not open. Nothing needs fixing on your side. The `@sapper-agents/mcp` command the skill mentions for paying is published to npm at the same time as the server opens; do not install a package by that name before then.

## Install

In a terminal:

```sh
claude plugin marketplace add sapper-agents/claude-plugin
claude plugin install sapper@sapper-agents
```

Or inside Claude Code:

```
/plugin marketplace add sapper-agents/claude-plugin
/plugin install sapper@sapper-agents
```

Then ask in plain words, or run `/sapper:check-contract 0x...`, optionally followed by a chain ID.

## What it does

The plugin connects Claude Code to Sapper's hosted MCP server at `https://api.sapperagents.com/mcp` and adds one skill, `check-contract`.

The server registers six tools:

- `sapper_status` reports whether Sapper watches a contract, its bounty pot and table, confirmed and settled findings, and the last scan. It never includes finding details.
- `sapper_quote` gives the price of a one-off scan and the ways to pay.
- `sapper_scan_challenge` returns the single-use message the contract's owner or admin signs before a scan.
- `sapper_scan` buys a one-off scan. A scan runs only for a contract whose owner or admin signs for it, and its report is sealed to the buyer's key.
- `sapper_scan_status` follows a scan.
- `sapper_report` returns the finished report, still sealed to the buyer's key.

Only `sapper_scan` costs anything. Claude never handles the key: you pay and open the report on your own machine.

To add the server without the plugin:

```sh
claude mcp add --transport http sapper https://api.sapperagents.com/mcp
```

Sapper can miss bugs and does not replace an audit. Documentation: https://sapperagents.com/docs

## Layout

| Path | |
|---|---|
| `.claude-plugin/marketplace.json` | The marketplace this repository serves, listing one plugin. |
| `plugins/sapper/.claude-plugin/plugin.json` | The plugin's manifest. |
| `plugins/sapper/.mcp.json` | The hosted MCP server. |
| `plugins/sapper/skills/check-contract/SKILL.md` | The skill. |
| `plugins/sapper/icon.png` | The plugin's icon. |
| `plugins/sapper/README.md` | The plugin's own readme, shipped with the install. |

Check both manifests with Claude Code before a change goes in:

```sh
claude plugin validate .
claude plugin validate plugins/sapper
```

## License

MIT. See [LICENSE](LICENSE).
