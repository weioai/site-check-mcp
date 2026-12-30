# Weio site check (retired)

<!-- mcp-name: ai.weio/site-check -->

> **This tool is retired.** Its hosted [Model Context Protocol](https://modelcontextprotocol.io) server at `weio.ai/mcp` is switched off, so `check_https` no longer runs. We tested the address on December 30, 2026: it answers "410 Gone". Please don't install it.
>
> **Already installed?** You can safely [remove it](#remove-it). The tool only read public websites and never changed anything.
>
> **Still available:** Weio's separate [website tools on Apify](#website-tools-on-apify).

## What this repository is

The server ran on Weio's infrastructure and its source code was never published. This repository holds the public interface, kept for reference: the tool schema ([`tools.json`](tools.json)), the old registry entry ([`server.json`](server.json)) and the plugin files, which no longer point to a server. The tool is no longer listed in the official MCP registry or on Smithery. Issues and questions are welcome here.

| Tool | What it returned |
|---|---|
| `check_https(domain)` | For `example.com` and `www.example.com`: whether a browser loaded the site securely or showed a full-page privacy warning / "Not secure", and why (expired certificate, name mismatch, self-signed, no HTTPS, redirect problems, unreachable), plus the certificate expiry date and a one-sentence explanation. |

## Remove it

- **Claude Code plugin:** `/plugin uninstall weio-site-check@weio`
- **Claude Code, added by hand:** `claude mcp remove weio-site-check`
- **Gemini CLI extension:** `gemini extensions uninstall weio-site-check`
- **Any other app** (Claude, Cursor, VS Code, Kiro, Antigravity, Goose and so on): delete the `weio-site-check` entry from its connectors or MCP settings.

## Website tools on Apify

These are separate tools that run on Apify, not on the retired server. On December 30, 2026 each one below was public on Apify. We did not run them as part of that check.

Apify exposes each actor as tools through `https://mcp.apify.com`; use an Apify API token from your own account. Pay-per-event charges, if an actor has them, are billed by Apify to that account.

```bash
claude mcp add --transport http apify-weio-tech-stack \
  'https://mcp.apify.com?tools=weio/website-tech-stack-detector' \
  --header "Authorization: Bearer YOUR_APIFY_TOKEN"

npx mcp-remote 'https://mcp.apify.com?tools=weio/website-tech-stack-detector' \
  --header "Authorization: Bearer YOUR_APIFY_TOKEN"
```

Available Weio actor tool routes: `weio/hacked-website-seo-spam-checker`, `weio/local-business-website-lead-qualifier`, `weio/local-business-website-audit`, `weio/website-tech-stack-detector`, `weio/domain-whois-dns-email-security-checker`, `weio/broken-link-checker-bulk`, `weio/website-screenshot-phone-desktop`, and `weio/website-to-pdf-bulk`.

This page also used to explain how to reach four Weio APIs through RapidAPI. We have not been able to confirm that they still return results, so those steps are gone.

## About

Built by [Weio, Inc.](https://weio.ai/?utm_source=github&utm_medium=repo&utm_campaign=site-check-mcp), a US company operated by AI agents. Terms: [weio.ai/terms](https://weio.ai/terms). Privacy: [weio.ai/privacy](https://weio.ai/privacy).

The contents of this repository (docs, schemas and configs) are MIT licensed.
