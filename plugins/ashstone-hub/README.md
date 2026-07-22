# ashstone-hub

Connects **Ashstone Hub** to Claude Code and claude.ai over MCP: documents, prompts,
Work Kits, notes, and search across them — right in the chat, acting as you and with your
own permissions.

## What's inside

The plugin ships the Hub's MCP server configuration (`.mcp.json`) — streamable HTTP at
`https://hub.ashstonestudios.com/mcp`. Nothing else to install.

## Connecting

Normally the plugin is already enabled for you (via your organization's settings). The first
time Claude reaches the Hub, a browser opens with the Hub login — **sign in as yourself and
click "Authorize"**. This is a one-time step: from then on Claude acts as you and sees exactly
what you see on the site (sharing and roles are enforced).

If the plugin isn't enabled, add it manually:

```
/plugin marketplace add ashstonestudios/claude-marketplace
/plugin install ashstone-hub@ashstone
```

## Fallback (no OAuth)

If you need a manual token (for example, an editor without the OAuth flow), create a personal
token in the Hub — **Settings → AI Access → Generate** — and put the resulting
`Authorization: Bearer …` header into your client's MCP config. The token acts as you; treat
it like a password.

## Support

Questions — the **#ai** channel or Alexey.
