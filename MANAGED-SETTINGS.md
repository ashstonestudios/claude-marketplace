# Org rollout

Two delivery channels, one per surface — both stay active:

| Surface | Channel | Result |
| --- | --- | --- |
| Claude Desktop / claude.ai web | Console **plugin directory** | auto-installs, no git needed |
| Claude Code (CLI / VS Code) | **Managed settings** marketplace block | catalog pre-registered; one-time `/plugin` install |

The console plugin directory does **not** reach Claude Code — the CLI neither auto-installs
from it nor shows it in `/plugin` Discover (verified in production, July 2026). Keep both
channels configured.

## Channel 1: console plugin directory (Desktop / web)

**claude.ai → Admin Settings → Libraries & Access → Plugins** (organization owner/admin):

1. **Add plugins** → GitHub marketplace → `ashstonestudios/claude-marketplace`.
2. Keep **Sync automatically** enabled (re-syncs when a version bump lands on the default
   branch; **Re-sync** forces it manually). Anthropic clones the repo server-side — members
   need no git or GitHub access on this surface.
3. Set the plugin's **User access** to **Installed by default** (members can disable it) or
   **Required** (they can't).

## Channel 2: managed settings (Claude Code)

**claude.ai → Admin Settings → Claude Code → Managed settings** — merge this block into the
existing JSON (without overwriting other keys):

```json
{
  "extraKnownMarketplaces": {
    "ashstone": {
      "source": { "source": "github", "repo": "ashstonestudios/claude-marketplace" }
    }
  },
  "enabledPlugins": { "ashstone-hub@ashstone": true },
  "deniedMcpServers": [{ "serverName": "claude.ai Ashstone Hub" }]
}
```

- `extraKnownMarketplaces` — registers the marketplace on every Claude Code client at startup.
  The client then fetches the repo **itself over git**. The repo is public, so no GitHub
  account or credentials are needed — but the machine does need **git installed**; without it
  the fetch fails **silently** — `/plugin` and `/mcp` just show nothing (typical on fresh
  Windows machines; see "Machines without git" below).
- `enabledPlugins` — marks the plugin enabled by default. In practice current CLI builds
  still require the one-time manual install: `/plugin` → **Ashstone hub** → **Install**,
  then new session → `/mcp` → `ashstone-hub` → **Authenticate** (browser opens → Allow).
  The OAuth login is one-time per machine; the VS Code extension reuses it.
- `deniedMcpServers` — blocks the claude.ai **connector** of the same Hub inside Claude Code
  only. Without it, Claude Code pulls the org connector in alongside the plugin (same URL),
  the connector wins the duplicate resolution while the plugin is hidden — and users see
  "claude.ai Ashstone Hub — needs authentication" instead of the working plugin. The connector
  itself stays untouched on claude.ai web/desktop/mobile.

An already-open session picks up none of this — start a new one.

### Org policy (`claudeMd`)

The live managed settings also carry a `claudeMd` key — a short org-wide CLAUDE.md delivered
to every Claude Code session (reply in the user's language, but write everything that lands in
files in English; no AI/`Co-Authored-By` attribution in commits). The authoritative value is
edited in the console's managed-settings editor, which keeps its own version history — it is
intentionally **not** mirrored here to avoid drift. See the console for the current text.

## Machines without git

On a machine without git the Claude Code marketplace path is dead (the fetch fails silently).
Either install [Git for Windows](https://git-scm.com/downloads/win), or connect the Hub MCP
directly — no token needed, the server runs OAuth:

```
claude mcp add --scope user --transport http ashstone-hub https://hub.ashstonestudios.com/mcp
```

then new session → `/mcp` → `ashstone-hub` → **Authenticate**. Full instructions live in the
Hub guide "Подключите хаб к AI-ассистенту".

## Public repo policy

The repo is **public** (since 2026-07-24) so any machine can clone it anonymously. Therefore
it carries only generic, non-sensitive tooling: no client names, no internal processes, no
Work Kit content. Anything company-internal ships through the Hub (Work Kits) under access
control — never through this marketplace.

## Updates

- A plugin update ships when we bump its `version` and merge to the default branch. The
  console directory re-syncs on its own; Claude Code refreshes with
  `/plugin marketplace update ashstone`.
