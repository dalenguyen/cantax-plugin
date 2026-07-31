---
name: can-tax-setup
description: Use when the Can Tax plugin has just been installed, when Can Tax tools fail with an authentication or authorization error, or when the user asks how to connect, sign in to, or disconnect Can Tax.
---

# Connecting Can Tax

The plugin talks to the hosted Can Tax MCP server at
`https://mcp.cantax.fyi/mcp`. There is nothing to install locally and no API key
to paste — authentication is OAuth, handled on first use.

## First connection

1. The user needs a Can Tax account. Free sign-up at <https://cantax.fyi> with
   Google sign-in.
2. On the first Can Tax tool call, Claude prompts to authorize the server. The
   browser opens the Can Tax consent screen.
3. After approving, the tools work. Confirm with `whoami`, which returns the
   signed-in uid, email, and display name.

## If tools fail with an auth error

The access token has expired or was revoked. Reconnect the `can-tax` server
(`/mcp` in Claude Code) to redo the OAuth flow. Do not suggest editing config
files or setting a `CANTAX_API_KEY` environment variable — the current server
does not use static API keys.

## Verifying the connection

`whoami` is the cheapest read-only check. If it returns a uid, the connection is
healthy and the failure is elsewhere.

## Disconnecting

Revoke access from Can Tax account settings at <https://cantax.fyi>, or remove
the plugin. Revoking access does not delete tax data.
