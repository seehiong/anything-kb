---
type: Security Risk
title: "A01:2021 Broken Access Control"
description: The 2021 version of this category, kept for reading older reports. Use the 2025 page for new reviews.
resource: https://top10.owasp.org/2021/A01_2021-Broken_Access_Control/index.html
tags: [owasp, owasp-top-10, a01, access-control, authorization, idor, csrf, cors, jwt]
status: deprecated
superseded_by: /security/owasp-top10-2025/a01-broken-access-control.md
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-26" }
sources:
  - id: owasp-a01-2021
    title: "OWASP Top 10:2021, A01 Broken Access Control"
    author: OWASP Top 10 Team
    resource: https://top10.owasp.org/2021/A01_2021-Broken_Access_Control/index.html
  - id: owasp-a10-2021
    title: "OWASP Top 10:2021, A10 Server-Side Request Forgery (SSRF)"
    author: OWASP Top 10 Team
    resource: https://top10.owasp.org/2021/A10_2021-Server-Side_Request_Forgery_%28SSRF%29/
---

# A01:2021 Broken Access Control

This is the older version. For a new review, use [A01:2025 Broken Access Control](/security/owasp-top10-2025/a01-broken-access-control.md). Use this page to understand a report that cites A01:2021.

## What changed in 2025

| | 2021 | 2025 |
| --- | --- | --- |
| Server-side request forgery (SSRF, CWE-918) | Separate, as A10:2021[^owasp-a10-2021] | Part of A01:2025 |
| Mapped weaknesses | 34[^owasp-a01-2021] | 40 |

A finding about SSRF is therefore A10 in a 2021 report, and A01 in a 2025 one. A10:2025 is a different category: [Mishandling of Exceptional Conditions](/security/owasp-top10-2025/a10-mishandling-of-exceptional-conditions.md).

## What it covered

The questions to ask and the advice are nearly the same as in 2025: deny by default, check who owns a record, protect `POST`, `PUT` and `DELETE`, keep CORS to a minimum, log failures, and end sessions at logout.[^owasp-a01-2021]

[^owasp-a01-2021]: OWASP Top 10:2021, A01, by the OWASP Top 10 Team, licensed [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Summarised and reworded here.
[^owasp-a10-2021]: OWASP Top 10:2021, A10, by the OWASP Top 10 Team, licensed [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
