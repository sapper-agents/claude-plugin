---
description: Check a smart contract with Sapper. Use when the user asks whether a contract is watched by Sapper, what its bounty pot holds, how many findings were confirmed, or wants a one-off security scan of a contract they control.
argument-hint: <contract address>
---

Check the contract $ARGUMENTS with Sapper's MCP tools.

If the Sapper tools are not available, tell the user that Sapper's MCP server opens with its Elysium release, link https://sapperagents.com/status, and do not guess at the contract's status.

1. Call `sapper_status` with the address. Report the result in two or three plain sentences: whether Sapper watches it, the bounty pot (available, locked, paid) and bounty table, confirmed and settled findings, and the last scan. Do not speculate about bugs; Sapper's status never includes finding details.
2. If the contract is not watched and the user wants it checked, call `sapper_quote` and tell them the price, the ways to pay and what a one-off scan includes. A scan runs only for a contract whose owner, admin or default admin signs for it.
3. To buy, the user runs this on their own machine with the controlling wallet's key in `SAPPER_KEY`:
   - `npx @sapper-agents/mcp scan <contract>` pays and starts the scan in one step, or
   - `npx @sapper-agents/mcp prepare <contract>` prints arguments to pass to `sapper_scan` (including `payment`).
   `--lane` picks how to pay (`base`, `elysium`, `sapr`, `home` or `scan-time`); `scan --approve` also sends the one Permit2 approval a lane on Elysium needs first.
   Never ask for, read or repeat a private key or seed phrase. Confirm the price with the user before calling `sapper_scan` with a payment.
4. Follow a scan with `sapper_scan_status`. When the report is ready, tell the user to open it locally with `npx @sapper-agents/mcp open <order>`. Only their key opens it, and Sapper cannot read it back to you.

Sapper can miss bugs and does not replace an audit. Say so if the user treats a clean result as a guarantee.
