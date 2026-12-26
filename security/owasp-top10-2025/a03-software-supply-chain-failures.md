---
type: Security Risk
title: "A03:2025 Software Supply Chain Failures"
description: Vulnerable or malicious dependencies, tools and build pipelines. What to track, patch and lock down.
resource: https://top10.owasp.org/2025/A03_2025-Software_Supply_Chain_Failures/
tags: [owasp, owasp-top-10, a03, supply-chain, dependencies, sbom, ci-cd, patching, pypi, npm]
status: stable
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-26" }
sources:
  - id: owasp-a03
    title: "OWASP Top 10:2025, A03 Software Supply Chain Failures"
    author: OWASP Top 10 Team
    resource: https://top10.owasp.org/2025/A03_2025-Software_Supply_Chain_Failures/
verified:
  - {"by": "human:seehiong", "at": "2026-12-26", "x-anything-mcp-content": "sha256:d8f57dc566ee61357655f2a5debd6f411ca8b4fa42d70424aec366d2b5ce2cf4"}
stale_after: "2027-12-26"
---

# A03:2025 Software Supply Chain Failures

Something goes wrong while software is built, distributed or updated, often through a third-party component or tool. The category began in 2013 as vulnerable components, and now covers the whole supply chain.[^owasp-a03]

## Look for

Based on OWASP's description, reworded as review questions.[^owasp-a03]

- **Unknown versions.** Do you know the version of every component, including the dependencies of your dependencies?
- **Out-of-date software.** Is anything vulnerable, unsupported or old, including the OS, runtime and database?
- **No scanning.** Are components scanned regularly, and are security bulletins followed?
- **Untracked changes.** Are changes to repositories, IDE extensions, images and build tools tracked?
- **One person can ship alone.** Can someone write code and put it into production with no review?
- **Untrusted sources.** Can a component from an untrusted source reach production?
- **Slow patching.** Do fixes wait for a monthly or quarterly window, whatever the risk?
- **Weak pipeline.** Is the CI/CD pipeline less protected than the systems it deploys?

## Prevent

OWASP's advice, summarised.[^owasp-a03]

1. Generate a software bill of materials (SBOM), and manage it centrally.
2. Track direct and transitive dependencies. Remove the ones you don't use.
3. Watch CVE, NVD and OSV for problems in your components, using a scanning tool.
4. Get components from official sources over secure links. Prefer signed packages.
5. Choose versions deliberately, and upgrade when there is a reason to.
6. Watch for components that are no longer maintained. If you can't patch one, consider replacing it. Only if that isn't possible, consider a virtual patch, which reduces the risk but leaves the flaw in place.
7. Keep CI/CD, IDEs and other developer tools up to date.
8. Roll updates out in stages, not everywhere at once.
9. Harden repositories, workstations, build servers and artifacts: MFA, protected branches, no secrets in the repository, signed builds, and separate duties.

## Weaknesses to cite

| CWE | Weakness |
| --- | --- |
| CWE-1104 | Use of unmaintained third-party components |
| CWE-1329 | Reliance on a component that is not updateable |
| CWE-1357 | Reliance on an insufficiently trustworthy component |
| CWE-1395 | Dependency on a vulnerable third-party component |

This is a selection. The source page lists all 6.

## Related

- [A08 Software or Data Integrity Failures](a08-software-or-data-integrity-failures.md) covers checking that code and data haven't been altered.
- [A02 Security Misconfiguration](a02-security-misconfiguration.md) covers how each part is set up.

[^owasp-a03]: OWASP Top 10:2025, A03, by the OWASP Top 10 Team, licensed [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Summarised and reworded here.
