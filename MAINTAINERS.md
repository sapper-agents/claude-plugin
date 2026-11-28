# Maintainers

This repository mirrors `integrations/claude-plugin` in Sapper's private monorepo, at the root so `claude plugin marketplace add sapper-agents/claude-plugin` finds `.claude-plugin/marketplace.json`. The MCP server the plugin connects to is part of Sapper's API, in the monorepo.

Last synced from monorepo commit `a092cbedc4a13ddfdff8726decb09cdaddfa164f`.

## What maps where

| Here | Monorepo |
|---|---|
| `.claude-plugin/`, `plugins/`, `LICENSE` | the same paths under `integrations/claude-plugin/` |
| `README.md` | `integrations/claude-plugin/README.md`, with this repository's availability note, install commands and layout added |
| `MAINTAINERS.md`, `.github/` | kept here |

## Syncing

```sh
git -C <monorepo> archive <commit> integrations/claude-plugin | tar -x --strip-components=2 -C .
git checkout -- README.md   # keep this repository's version, then merge any change by hand
claude plugin validate . && claude plugin validate plugins/sapper
```

A fix made here goes into `integrations/claude-plugin` in the same form, so the next sync carries it back. Raise `version` in `plugins/sapper/.claude-plugin/plugin.json` with every change users should pick up.
