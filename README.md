# Ashstone Claude Code Marketplace

Ashstone Studios' private Claude Code plugin marketplace. It distributes shared Claude Code
tooling to the team and keeps it up to date — no per-machine setup.

Maintained by the AI team. You normally receive it **automatically** (via the organization's
managed settings): on first Claude Code launch the marketplace is already registered and the
relevant plugins are enabled.

## Plugins

| Plugin | Purpose |
| --- | --- |
| [`ashstone-hub`](plugins/ashstone-hub) | Connects Ashstone Hub (MCP): documents, prompts, Work Kits, search. |

## Manual install (if it didn't arrive automatically)

```
/plugin marketplace add ashstonestudios/claude-marketplace
/plugin install ashstone-hub@ashstone
```

## Updates

Plugins carry an explicit version — you get an update when we bump it. Refresh the catalog
manually with `/plugin marketplace update ashstone`.

## Org rollout

The admin-console block is in [`MANAGED-SETTINGS.md`](MANAGED-SETTINGS.md).
