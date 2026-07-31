# Can Tax plugin for Claude

Track Canadian taxes from Claude — income, expenses, RRSP/TFSA contributions,
rental properties, and receipts.

This plugin bundles the hosted **Can Tax** MCP connector together with skills
that teach Claude how to use it correctly: resolving tax years, respecting
user-defined categories, handling foreign-currency amounts, and reviewing bulk
imports before they're written.

## What's inside

| Component | Path | Purpose |
| --- | --- | --- |
| MCP connector | `.mcp.json` | Remote server at `https://mcp.cantax.fyi/mcp` |
| Usage skill | `skills/can-tax/SKILL.md` | How to work with tax years, categories, currency, bulk imports |
| Setup skill | `SETUP.md` | OAuth connection and troubleshooting |

The connector exposes 37 tools across tax years, income, expenses, categories,
investments, rental properties, receipts, and reporting. Read-only tools are
annotated `readOnlyHint`; update, delete, and bulk-import tools are annotated
`destructiveHint` and always prompt before running.

## Requirements

A free Can Tax account at <https://cantax.fyi> (Google sign-in). No API key —
the connector uses OAuth 2.0 and prompts on first use.

## Install

From the Claude plugin directory, or directly:

```bash
claude plugin install can-tax
```

## Privacy

Tax data is scoped to your authenticated account and stored in Google Cloud
Firestore. The connector reads and writes tax records only; it does not move
money, file returns, or contact the CRA. Full policy:
<https://cantax.fyi/privacy>

## Links

- Documentation — <https://cantax.fyi/docs>
- Privacy policy — <https://cantax.fyi/privacy>
- Terms — <https://cantax.fyi/terms>
- Support — dale@dalenguyen.me

## License

MIT — see [LICENSE](LICENSE).

The MCP server itself is closed-source; this repository contains the plugin
bundle only.
