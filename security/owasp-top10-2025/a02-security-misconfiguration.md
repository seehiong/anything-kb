---
type: Security Risk
title: "A02:2025 Security Misconfiguration"
description: A system, app or cloud service is set up insecurely. Defaults, extra features, headers and error messages to check.
resource: https://top10.owasp.org/2025/A02_2025-Security_Misconfiguration
tags: [owasp, owasp-top-10, a02, misconfiguration, hardening, defaults, security-headers, cloud, xxe, debug]
status: stable
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-25" }
sources:
  - id: owasp-a02
    title: "OWASP Top 10:2025, A02 Security Misconfiguration"
    author: OWASP Top 10 Team
    resource: https://top10.owasp.org/2025/A02_2025-Security_Misconfiguration
verified:
  - {"by": "human:seehiong", "at": "2026-12-26", "x-anything-mcp-content": "sha256:f7da175a92c06d7761d1f701aa398cc162c915cdbceade0bb6c53238e69a95cb"}
stale_after: "2027-12-26"
---

# A02:2025 Security Misconfiguration

A system, application or cloud service is set up in a way that leaves it open. It moved up from fifth place in the previous list.[^owasp-a02]

## Look for

Based on OWASP's description, reworded as review questions.[^owasp-a02]

- **Missing hardening.** Is any part of the stack, or any cloud permission, left at a loose setting?
- **Extras left on.** Are there ports, services, pages, accounts, test tools or privileges that nobody needs?
- **Default accounts.** Do any default accounts or passwords still work?
- **Detailed errors.** Can a user see a stack trace or an internal error message?
- **Security features off.** After an upgrade, are the newer security features on and set up correctly?
- **Old behaviour kept.** Has backward compatibility been put ahead of a secure setting?
- **Unsafe framework settings.** Are the server, framework, library and database security settings at secure values?
- **Missing headers.** Does the server send security headers, with secure values?

## Prevent

OWASP's advice, summarised.[^owasp-a02]

1. Use a repeatable, automated hardening process. Set up development, QA and production the same way, with different credentials in each.
2. Keep the platform minimal. Leave out unused features, components and samples.
3. Review settings as part of patching, including cloud storage permissions.
4. Separate components with segmentation, containers or cloud security groups.
5. Send security headers to clients.
6. Check the settings of every environment automatically. If you can't, check by hand at least once a year.
7. Catch overly detailed error messages centrally, as a backup.
8. Use identity federation, short-lived credentials or role-based access. Don't put static keys in code, config files or pipelines.

## Weaknesses to cite

| CWE | Weakness |
| --- | --- |
| CWE-16 | Configuration |
| CWE-260 | Password in configuration file |
| CWE-489 | Active debug code |
| CWE-611 | Improper restriction of XML external entity reference (XXE) |
| CWE-614 | Sensitive cookie in an HTTPS session without the `Secure` attribute |

This is a selection. The source page lists all 16.

## Related

- [A10 Mishandling of Exceptional Conditions](a10-mishandling-of-exceptional-conditions.md) covers errors in more depth.
- [A03 Software Supply Chain Failures](a03-software-supply-chain-failures.md) covers keeping components up to date.
- [MCP server over HTTP](/security/checklists/mcp-http-server.md) includes checks on the listening address and error messages.

[^owasp-a02]: OWASP Top 10:2025, A02, by the OWASP Top 10 Team, licensed [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Summarised and reworded here.
