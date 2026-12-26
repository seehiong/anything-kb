---
type: Security Risk
title: "A08:2025 Software or Data Integrity Failures"
description: Code or data is trusted without checking that it is unaltered. Updates, plugins, pipelines and deserialization.
resource: https://top10.owasp.org/2025/A08_2025-Software_or_Data_Integrity_Failures
tags: [owasp, owasp-top-10, a08, integrity, signatures, deserialization, auto-update, ci-cd, cdn, plugins]
status: stable
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-26" }
sources:
  - id: owasp-a08
    title: "OWASP Top 10:2025, A08 Software or Data Integrity Failures"
    author: OWASP Top 10 Team
    resource: https://top10.owasp.org/2025/A08_2025-Software_or_Data_Integrity_Failures
  - id: owasp-deserialization
    title: "OWASP Cheat Sheet Series, Deserialization"
    author: Cheat Sheets Series Team
    resource: https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html
verified:
  - {"by": "human:seehiong", "at": "2026-12-26", "x-anything-mcp-content": "sha256:5bfa3fa002dbe9375435d69bdc6b2eb8279f22d878b9dd3113d2ecd5c686c4e0"}
stale_after: "2027-12-26"
---

# A08:2025 Software or Data Integrity Failures

Code or data is trusted without checking where it came from or whether it was altered. OWASP treats it as more specific than A03, which covers the whole supply chain.[^owasp-a08]

## Look for

Based on OWASP's description, reworded as review questions.[^owasp-a08]

- **Untrusted code.** Does the app load plugins, libraries, modules or CDN files from sources you don't trust?
- **Unchecked pipeline.** Does CI/CD pull code or artifacts without verifying their signatures?
- **Unchecked updates.** Does auto-update install a download without checking its integrity?
- **Unsafe deserialization.** Does the app deserialize data that a user can see and change?

## Prevent

OWASP's advice, summarised. Items 1 to 5 are from the A08 page.[^owasp-a08] Item 6 is from OWASP's deserialization cheat sheet.[^owasp-deserialization]

1. Use digital signatures or something similar to confirm the source, and that nothing was altered.
2. Let package managers use only trusted repositories. For higher-risk systems, host your own vetted copy.
3. Review every code and configuration change.
4. Separate the CI/CD pipeline, and control who can access it.
5. Don't accept serialized data from untrusted clients without a signature or integrity check that detects tampering and replay.
6. A check like that doesn't make deserializing safe. Use a data-only format such as JSON instead of a language's own object format, and never load untrusted data with something like Python's `pickle`, which can run code.

## Weaknesses to cite

| CWE | Weakness |
| --- | --- |
| CWE-345 | Insufficient verification of data authenticity |
| CWE-353 | Missing support for integrity check |
| CWE-494 | Download of code without integrity check |
| CWE-502 | Deserialization of untrusted data |
| CWE-829 | Inclusion of functionality from an untrusted control sphere |
| CWE-915 | Improperly controlled modification of dynamically determined object attributes |

This is a selection. The source page lists all 14.

## Related

- [A03 Software Supply Chain Failures](a03-software-supply-chain-failures.md) covers dependencies and the wider pipeline.

[^owasp-a08]: OWASP Top 10:2025, A08, by the OWASP Top 10 Team, licensed [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Summarised and reworded here.
[^owasp-deserialization]: OWASP Cheat Sheet Series, Deserialization, by the Cheat Sheets Series Team, licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Summarised in our own words; the source has the details for each language.
