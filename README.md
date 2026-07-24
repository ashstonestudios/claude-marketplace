# Ashstone Claude Code Marketplace

Ashstone Studios' Claude Code plugin marketplace. It distributes shared Claude Code
tooling to the team and keeps it up to date — no per-machine setup.

The repo is public so that any machine can fetch the catalog anonymously — it carries only
generic, non-sensitive tooling. Anything company-internal ships through the Hub (Work Kits)
under access control, never through this marketplace. The plugins are useless without an
Ashstone Hub account: the MCP server authenticates every user via OAuth.

Maintained by the AI team. In Claude Desktop and claude.ai the plugins install automatically
(served from Anthropic's servers via the org plugin directory). In Claude Code the marketplace
is pre-registered by the organization's managed settings and you install once from the catalog.

## Plugins

| Plugin | Purpose |
| --- | --- |
| [`ashstone-hub`](plugins/ashstone-hub) | Connects Ashstone Hub (MCP): documents, prompts, Work Kits, search. |

## Install in Claude Code

1. `/plugin` → **Discover** → find **Ashstone hub** → **Install**.
2. New session → `/mcp` → `ashstone-hub` → **Authenticate** → browser opens → Allow.
   The login is one-time per machine; the VS Code extension and future sessions reuse it.

If Discover finds nothing, the catalog fetch failed silently — usually git is missing on the
machine (the repo itself is public, no GitHub account needed). Either install git and register
the marketplace manually:

```
/plugin marketplace add ashstonestudios/claude-marketplace
/plugin install ashstone-hub@ashstone
```

…or skip the marketplace and connect the Hub MCP directly — no git and no token, the server
runs OAuth in the browser:

```
claude mcp add --scope user --transport http ashstone-hub https://hub.ashstonestudios.com/mcp
```

then new session → `/mcp` → `ashstone-hub` → **Authenticate**. (Remove this manual server
with `claude mcp remove ashstone-hub` if you later switch to the plugin — same name, the
manual entry shadows it.)

## Updates

Plugins carry an explicit version — you get an update when we bump it. Refresh the catalog
manually with `/plugin marketplace update ashstone`.

## Org rollout

Admin-console setup (plugin directory + managed settings) is in
[`MANAGED-SETTINGS.md`](MANAGED-SETTINGS.md).
