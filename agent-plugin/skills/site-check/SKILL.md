---
name: site-check
description: Retired. The Weio site check tool (check_https) is switched off. Use only when the user asks for the Weio site check, to say that it is retired and can be uninstalled.
---

# Weio site check (retired)

The hosted `weio-site-check` MCP server is switched off, so its `check_https` tool no longer runs. Do not call it and do not retry it. Tell the user that it is retired and that the plugin can be uninstalled.

## Fixing common HTTPS problems

- Expired or mismatched certificate: renew or reissue it at the host or CDN (for example, turn on automatic certificates).
- No http-to-https redirect: add a permanent (301) redirect at the host, CDN or web server.
- `www` and the bare domain differ: make sure both names are on the certificate and both redirect to one canonical https address.
