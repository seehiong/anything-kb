---
type: Security Risk
title: "A01:2025 Broken Access Control"
description: Users can act outside their permissions. What to look for in a review, and how to prevent it.
resource: https://top10.owasp.org/2025/A01_2025-Broken_Access_Control
tags: [owasp, owasp-top-10, a01, access-control, authorization, idor, csrf, ssrf, cors, jwt]
status: stable
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-26" }
sources:
  - id: owasp-a01
    title: "OWASP Top 10:2025, A01 Broken Access Control"
    author: OWASP Top 10 Team
    resource: https://top10.owasp.org/2025/A01_2025-Broken_Access_Control
verified:
  - {"by": "human:seehiong", "at": "2026-12-26"}
  - {"by": "human:seehiong", "at": "2026-12-26", "x-anything-mcp-content": "sha256:a2c1aecaa20e571e475a2173f312b36c75732b3ea39c0a89a9280927a3ff5900"}
stale_after: "2027-12-26"
---

# A01:2025 Broken Access Control

Access control keeps each user within their permissions. When it fails, people can read, change or delete data that isn't theirs, or use functions meant for someone else. It is first in the 2025 list.[^owasp-a01]

Server-side request forgery (SSRF, CWE-918) is mapped to this category in 2025.[^owasp-a01] The 2021 list had it separately, as A10.

## Look for

These are the common forms OWASP lists, reworded as review questions.[^owasp-a01]

- **Open by default.** Is anything reachable by everyone that should need a role or permission?
- **Checks that can be bypassed.** Does changing the URL, a parameter, the page or the API request get around a check?
- **Someone else's ID.** Does putting another user's record ID in a request return their record (IDOR)?
- **Unprotected writes.** Do `POST`, `PUT` and `DELETE` each check that the user may do that action? Being allowed to read a record is not enough.
- **Privilege escalation.** Can someone act without logging in, or do more than their role allows?
- **Tampered tokens.** Is a changed or replayed JWT, cookie or hidden field accepted?
- **Loose CORS.** Can an untrusted origin call the API?
- **Guessable pages.** Can someone open an admin or signed-in page by typing its address?

## Prevent

OWASP's advice, summarised.[^owasp-a01]

1. Deny by default, except for public resources.
2. Write the access checks once, on the server, and reuse them. Keep CORS use to a minimum.
3. Check who owns a record, not only that the user is signed in.
4. Enforce business limits in the domain model.
5. Turn off directory listing. Keep `.git` and backup files out of the web root.
6. Log access failures, and alert on repeated ones.
7. Rate-limit API and controller access.
8. End the server-side session at logout. Keep stateless JWTs short-lived.
9. Use established tools or patterns for access control.

Include access control in unit and integration tests.

## Weaknesses to cite

| CWE | Weakness |
| --- | --- |
| CWE-352 | Cross-site request forgery |
| CWE-639 | Authorization bypass through a user-controlled key |
| CWE-862 | Missing authorization |
| CWE-863 | Incorrect authorization |
| CWE-918 | Server-side request forgery |

This is a selection. The source page lists all 40.

## Related

- [MCP server over HTTP](/security/checklists/mcp-http-server.md) applies these checks to an MCP server.
- [Password verifiers](/security/nist-800-63b-4/password-verifiers.md) covers proving who the user is, which comes before deciding what they can do.

[^owasp-a01]: OWASP Top 10:2025, A01, by the OWASP Top 10 Team, licensed [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Summarised and reworded here.
