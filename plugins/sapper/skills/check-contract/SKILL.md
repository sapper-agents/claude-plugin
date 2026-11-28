---
description: Check a smart contract with Sapper. Use when the user asks whether a contract is watched by Sapper, what its bounty pot holds, how many findings were confirmed, or wants a one-off security scan of a contract they control.
argument-hint: <contract address> [chain id]
---

Check a contract with Sapper's MCP tools. The request was: $ARGUMENTS

Take the contract address (0x and 40 hex characters) from the request. If the user named a chain, pass its chain ID as `chainId`; otherwise leave it out and the tools use Sapper's home chain, which they name in their answer.

If no `sapper_` tools are available, do not search for them. Tell the user that Sapper's MCP server is unreachable right now and that https://sapperagents.com/status shows its state. Explain that a "failed to connect" or "MCP endpoint not found" message from Claude Code for the `sapper` server means the same thing, and that the plugin is installed correctly. Then stop: do not guess at the contract's status and do not walk through buying a scan.

1. Call `sapper_status` with the address. Report the result in two or three plain sentences: whether Sapper watches it, the bounty pot (available, locked, paid) and bounty table, confirmed and settled findings, and the last scan. Do not speculate about bugs; Sapper's status never includes finding details.
2. If the contract is not watched and the user wants it checked, call `sapper_quote` and tell them the price, the ways to pay and what a one-off scan includes. A scan runs only for a contract whose owner, admin or default admin signs for it.
3. To buy, the user runs this on their own machine with the controlling wallet's key in `SAPPER_KEY`:
   - `npx @sapper-agents/mcp scan <contract>` pays and starts the scan in one step, or
   - `npx @sapper-agents/mcp prepare <contract>` prints arguments to pass to `sapper_scan` (including `payment`).

   `--lane` picks how to pay: `base` (USDC on Base), `elysium` (USDC on Elysium), `sapr` ($SAPR on Elysium, at Sapper's quote), `home` (the home chain's stablecoin) or `scan-time` (scan time earned by holding $SAPR). `scan --approve` also sends the one Permit2 approval an Elysium lane needs first.
   Never ask for, read or repeat a private key or seed phrase. Confirm the price with the user before calling `sapper_scan` with a payment.
4. Follow the scan with `sapper_scan_status`, using the order ID that `sapper_scan` or the `scan` command returned. When the report is ready, tell the user to open it locally with `npx @sapper-agents/mcp open <order ID>`. Only their key opens it, and Sapper cannot read it back to you.

Sapper can miss bugs and does not replace an audit. Say so if the user treats a clean result as a guarantee.
