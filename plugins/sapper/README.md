# Sapper

Ask Claude whether Sapper watches a contract, what its bounty pot holds and how many findings were confirmed, and buy a one-off scan of a contract you control.

The plugin connects Claude Code to Sapper's hosted MCP server at `https://api.sapperagents.com/mcp` and adds the `check-contract` skill. If the server is unreachable, the skill tells you so and points you to [Sapper's status page](https://sapperagents.com/status) instead of guessing.

Install it inside Claude Code with

```
/plugin install sapper --marketplace sapper-agents/claude-plugin
```

or, on versions before 2.1.275, `/plugin marketplace add sapper-agents/claude-plugin` and then `/plugin install sapper@sapper-agents`.

Run `/sapper:check-contract 0x...`, or ask in plain words. Only buying a scan costs anything, and you pay and open the report on your own machine; Claude never handles your key.

Sapper can miss bugs and does not replace an audit. More at https://sapperagents.com/docs and https://github.com/sapper-agents/claude-plugin.
