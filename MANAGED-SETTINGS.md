# Org rollout

The marketplace is distributed through the claude.ai admin console's **plugin directory** —
Anthropic clones and syncs this GitHub repo **server-side** and serves the plugins from its
own infrastructure. Members need **no git, no GitHub account and no access to this repo**.

## Primary path: the console plugin directory

**claude.ai → Admin Settings → Libraries & Access → Plugins** (organization owner/admin):

1. **Add plugins** → GitHub marketplace → `ashstonestudios/claude-marketplace`.
2. Keep **Sync automatically** enabled (the directory re-syncs when a version bump lands on
   the default branch; **Re-sync** forces it manually).
3. Set the plugin's **User access** to **Installed by default** (members can disable it) or
   **Required** (they can't).

How it reaches each surface:

- **Claude Desktop / claude.ai web** — the plugin auto-installs on the member's next session.
- **Claude Code (CLI / VS Code)** — the org directory does NOT auto-install; each member
  installs once: `/plugin` → find **Ashstone hub** in the organization catalog → **Install**
  (one click, no git involved). Then the one-time login: new session → `/mcp` →
  `ashstone-hub` → **Authenticate** → browser opens → Allow. The token is machine-wide:
  the VS Code extension and all future sessions reuse it. An already-open session does not
  pick up newly delivered plugins — start a new one.

## Managed settings (Admin Settings → Claude Code → Managed settings)

The managed-settings JSON now carries only two things — do **not** re-add the marketplace
there (see "Legacy path" below):

```json
{
  "channelsEnabled": true,
  "deniedMcpServers": [{ "serverName": "claude.ai Ashstone Hub" }]
}
```

- `deniedMcpServers` — blocks the claude.ai **connector** of the same Hub inside Claude Code
  only. Without it, Claude Code pulls the org connector in alongside the plugin (same URL),
  the connector wins the duplicate resolution while the plugin is hidden — and users see
  "claude.ai Ashstone Hub — needs authentication" instead of the working plugin. The connector
  itself stays untouched on claude.ai web/desktop/mobile.

### Org policy (`claudeMd`)

The live managed settings also carry a `claudeMd` key — a short org-wide CLAUDE.md delivered
to every Claude Code session (reply in the user's language, but write everything that lands in
files in English; no AI/`Co-Authored-By` attribution in commits). The authoritative value is
edited in the console's managed-settings editor, which keeps its own version history — it is
intentionally **not** mirrored here to avoid drift. See the console for the current text.

## Legacy path: `extraKnownMarketplaces` (do not use)

Registering this repo via `extraKnownMarketplaces` + `enabledPlugins` in managed settings
makes **each client clone the repo itself over git**. For a private repo that requires git
installed, GitHub credentials cached and membership in the GitHub org on every machine — and
when any of those is missing the fetch fails **silently**: `/plugin` and `/mcp` just show
nothing. This hit most Windows machines in practice. It also duplicates the marketplace when
the console directory is active. Keep the marketplace out of managed settings; the console
directory is the single distribution channel.

## Updates and the repo

- The repo stays private; the console directory makes that invisible to members — only the
  admins who edit the marketplace need GitHub access.
- A plugin update ships when we bump its `version` and merge to the default branch; the
  directory picks it up on sync.
