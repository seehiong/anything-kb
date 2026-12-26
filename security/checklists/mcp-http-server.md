---
type: Checklist
title: Review an MCP server that uses HTTP
description: Checks for an MCP server that runs on the user's own computer and uses Streamable HTTP, before it is published.
tags: [mcp, streamable-http, checklist, review, origin, dns-rebinding, localhost, authentication, path-traversal]
status: stable
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-26" }
sources:
  - id: mcp-transports
    title: "Model Context Protocol specification 2026-07-28, Streamable HTTP, Security & Endpoint"
    resource: https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http
  - id: owasp-a01
    title: "OWASP Top 10:2025, A01 Broken Access Control"
    author: OWASP Top 10 Team
    resource: https://top10.owasp.org/2025/A01_2025-Broken_Access_Control
verified:
  - {"by": "human:seehiong", "at": "2026-12-26", "x-anything-mcp-content": "sha256:ae3372025ba6185611412d194e2055268297fb802c708812075b1d81a822d004"}
stale_after: "2027-06-26"
---

# Review an MCP server that uses HTTP

Listening on `127.0.0.1` is not enough by itself. Without the protections below, a website can use DNS rebinding to talk to a local MCP server through the user's browser.[^mcp-transports]

This page is for a server that one person runs on their own computer. A hosted server, or one with several users, needs more: HTTPS, token checks, and permissions for each user and tool. For those, start with the specification's [Authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) page.

## From the MCP specification

These are summaries, not quotes. For the exact wording, follow the source.

| Check | Level | How to test |
| --- | --- | --- |
| The `Origin` header is validated on every connection. If it is present and invalid, the answer is 403 | MUST | Send `Origin: https://example.com`, then `Origin: null`. Both should get a 403. Decide what happens when there is no `Origin` |
| A local server listens only on `127.0.0.1`, not `0.0.0.0` | SHOULD | Look at the listening address with `ss -ltn` |
| Connections are authenticated | SHOULD | Call a tool with no credentials |

All three are from the "Security & Endpoint" section.[^mcp-transports] They are the same in the 2025-11-25 version. The section doesn't mention the `Host` header, or other pages served beside the MCP endpoint. Those are in our own checks.

## Our own checks

These are ours, not from a standard. The first four apply the ideas in [A01:2025 Broken Access Control](/security/owasp-top10-2025/a01-broken-access-control.md).[^owasp-a01]

1. **Every route is covered.** Status pages, file downloads and browser pages refuse a foreign `Host`, and a foreign `Origin` if one is sent, just as `/mcp` does. Opening a page in a browser often sends no `Origin`, so the `Host` check matters.
2. **Paths stay inside their folder.** Try `../`, an absolute path, URL-encoded dots and a symlink in every parameter that names a file.
3. **URLs from a caller are limited.** If a tool fetches a URL, check that it can't reach internal addresses (SSRF).
4. **Tools have the least access they need.** A read-only tool must not change the data it serves. Marking it read-only doesn't enforce that, so check the code.
5. **Content is treated as data.** Text from documents or tool results can attack in three ways. Escape it in web pages, and never run it as a command. Neither stops it from giving the model instructions, so don't let it trigger anything risky without the user's approval.
6. **Recordings hold no secrets.** Look through logs and example recordings for keys, private paths and prompts before publishing them.
7. **Errors say little.** An error must not return a stack trace or a full local path.

## Report a finding

Give the file and line, the request that shows the problem, and the check it fails. Say whether that check is a MUST, a SHOULD or one of ours. If you couldn't test something, say so.

[^mcp-transports]: Model Context Protocol specification, version 2026-07-28, Streamable HTTP, "Security & Endpoint".
[^owasp-a01]: OWASP Top 10:2025, A01, by the OWASP Top 10 Team, licensed [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
