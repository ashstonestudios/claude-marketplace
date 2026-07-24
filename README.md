# Ashstone Claude Code Marketplace

Ashstone Studios' private Claude Code plugin marketplace. It distributes shared Claude Code
tooling to the team and keeps it up to date — no per-machine setup.

Maintained by the AI team. The organization's plugin directory serves this marketplace to
every member from Anthropic's servers — you need no git and no access to this repo. In
Claude Desktop and claude.ai the plugins install automatically; in Claude Code you install
them once from the catalog (below).

## Plugins

| Plugin | Purpose |
| --- | --- |
| [`ashstone-hub`](plugins/ashstone-hub) | Connects Ashstone Hub (MCP): documents, prompts, Work Kits, search. |

## Install in Claude Code

1. `/plugin` → find **Ashstone hub** in the organization catalog → **Install**.
2. New session → `/mcp` → `ashstone-hub` → **Authenticate** → browser opens → Allow.
   The login is one-time per machine; the VS Code extension and future sessions reuse it.

Fallback via git (needs git + membership in the `ashstonestudios` GitHub org):

```
/plugin marketplace add ashstonestudios/claude-marketplace
/plugin install ashstone-hub@ashstone
```

## Updates

Plugins carry an explicit version — you get an update when we bump it. The org directory
re-syncs on its own; a git-added catalog refreshes with `/plugin marketplace update ashstone`.

## Org rollout

Admin-console setup (plugin directory + managed settings) is in
[`MANAGED-SETTINGS.md`](MANAGED-SETTINGS.md).
