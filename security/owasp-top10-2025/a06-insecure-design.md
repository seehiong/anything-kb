---
type: Security Risk
title: "A06:2025 Insecure Design"
description: A needed control was never designed in. Threat modelling, business logic and misuse cases to review.
resource: https://top10.owasp.org/2025/A06_2025-Insecure_Design
tags: [owasp, owasp-top-10, a06, insecure-design, threat-modeling, business-logic, secure-sdlc, multi-tenant, file-upload, race-condition]
status: stable
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-25" }
sources:
  - id: owasp-a06
    title: "OWASP Top 10:2025, A06 Insecure Design"
    author: OWASP Top 10 Team
    resource: https://top10.owasp.org/2025/A06_2025-Insecure_Design
verified:
  - {"by": "human:seehiong", "at": "2026-12-26", "x-anything-mcp-content": "sha256:6e4c192f65d87ec1fda7d56159aef9c996b70defc82199b413a8a9a1bad71d25"}
stale_after: "2027-12-26"
---

# A06:2025 Insecure Design

A control is missing or ineffective in the design itself. Good code can't fix that, because the protection was never planned.[^owasp-a06]

## Look for

OWASP gives no checklist for this category. These questions are ours, drawn from its advice and mapped weaknesses.[^owasp-a06]

- **No threat model.** Has anyone worked out how login, access control and the main flows could be attacked?
- **Business logic gaps.** Can steps be skipped, repeated or done out of order?
- **No limits.** Can someone repeat an action far more often than a real user would?
- **Only the normal path tested.** Are there tests for misuse as well as use?
- **Weak separation.** Could one tenant or tier reach another's data?
- **Trust in the wrong place.** Does one part accept data from another without a plausibility check?

## Prevent

OWASP's advice, summarised.[^owasp-a06]

1. Use a secure development lifecycle, with help from security specialists.
2. Build on a library of secure design patterns or ready-made components.
3. Threat-model authentication, access control, business logic and key flows.
4. Use threat modelling to teach the team as well.
5. Put security requirements into user stories.
6. Add plausibility checks at each tier, from frontend to backend.
7. Write unit and integration tests for critical flows, with both use cases and misuse cases.
8. Separate tiers by how exposed they are and what protection they need.
9. Separate tenants by design, in every tier.

## Weaknesses to cite

| CWE | Weakness |
| --- | --- |
| CWE-256 | Unprotected storage of credentials |
| CWE-269 | Improper privilege management |
| CWE-362 | Race condition |
| CWE-434 | Unrestricted upload of a file with a dangerous type |
| CWE-501 | Trust boundary violation |
| CWE-841 | Improper enforcement of behavioural workflow |

This is a selection. The source page lists all 39.

## Related

- [A01 Broken Access Control](a01-broken-access-control.md) is where many design gaps show up.
- [A02 Security Misconfiguration](a02-security-misconfiguration.md) covers a sound design that is set up badly.

[^owasp-a06]: OWASP Top 10:2025, A06, by the OWASP Top 10 Team, licensed [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Summarised and reworded here.
