# Org rollout (managed settings)

To make every developer pick up this marketplace **automatically** with the plugin enabled —
no manual commands — add the block below to the organization's managed settings once.

## Where to paste it

**claude.ai → Admin Settings → Claude Code → Managed settings** (requires organization
owner/admin access). A JSON editor opens — **merge** this block into the existing JSON
(without overwriting other keys) and save.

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

- `extraKnownMarketplaces` — registers the marketplace for everyone automatically (no
  `/plugin marketplace add`).
- `enabledPlugins` — enables the plugin by default (no `/plugin install`).
- `deniedMcpServers` — blocks the claude.ai **connector** of the same Hub inside Claude Code
  only. Without it, Claude Code pulls the org connector in alongside the plugin (same URL),
  the connector wins the duplicate resolution while the plugin is hidden — and users see
  "claude.ai Ashstone Hub — needs authentication" instead of the working plugin. The connector
  itself stays untouched on claude.ai web/desktop/mobile.

Managed settings are delivered from the server at startup and refreshed hourly. After that a
new developer opens Claude Code → the marketplace is already registered and the plugin is
enabled. The first login is manual and one-time per machine: `/mcp` → `ashstone-hub` →
Authenticate (or `claude mcp login ashstone-hub` in the terminal) → browser opens → Allow.
The token is machine-wide: the VS Code extension and all future sessions reuse it. Note that
an already-open session does not pick the server up — start a new one.

## Org policy (`claudeMd`)

The live managed settings also carry a `claudeMd` key — a short org-wide CLAUDE.md delivered
to every Claude Code session (reply in the user's language, but write everything that lands in
files in English; no AI/`Co-Authored-By` attribution in commits). The authoritative value is
edited in the console's managed-settings editor, which keeps its own version history — it is
intentionally **not** mirrored here to avoid drift. See the console for the current text.

## Plan availability

`extraKnownMarketplaces` / `enabledPlugins` in managed settings are a Team/Enterprise feature
(we're on Team). The "Managed settings" editor is visible to the organization owner in the
admin console. If it isn't available, or force-enable doesn't take effect, use the fallback.

## Fallback (if managed settings aren't available)

Commit the same block into `.claude/settings.json` of the active theme repos. Then, on first
folder-trust, Claude Code prompts the developer to install the marketplace/plugin in one
click. Slightly less automatic, but almost frictionless.

## Updates and the private repo

- The repo is private; every developer has access through membership in the `ashstonestudios`
  GitHub org.
- The plugin carries an explicit version — an update ships only when we bump it.
- Background auto-update of a private repo over HTTPS can be flaky; refresh the catalog
  manually with `/plugin marketplace update ashstone`. If auto-update becomes important, we'll
  switch the source to SSH.
