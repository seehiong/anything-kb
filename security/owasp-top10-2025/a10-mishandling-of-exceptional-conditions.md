---
type: Security Risk
title: "A10:2025 Mishandling of Exceptional Conditions"
description: Errors and unusual situations leave the system open or unstable. Fail closed, roll back and say little.
resource: https://top10.owasp.org/2025/A10_2025-Mishandling_of_Exceptional_Conditions
tags: [owasp, owasp-top-10, a10, error-handling, exceptions, fail-open, fail-closed, rollback, rate-limiting, validation]
status: stable
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-26" }
sources:
  - id: owasp-a10
    title: "OWASP Top 10:2025, A10 Mishandling of Exceptional Conditions"
    author: OWASP Top 10 Team
    resource: https://top10.owasp.org/2025/A10_2025-Mishandling_of_Exceptional_Conditions
verified:
  - {"by": "human:seehiong", "at": "2026-12-26", "x-anything-mcp-content": "sha256:d6292560b9bed01dc9c81a466a56ac96aa25123729c720b6093fb65ec3389336"}
stale_after: "2027-12-26"
---

# A10:2025 Mishandling of Exceptional Conditions

The system doesn't prevent an unusual situation, doesn't notice it, or responds badly to it. This category is new in 2025.[^owasp-a10]

## Look for

Based on the causes and weaknesses OWASP describes, reworded as review questions. It gives no checklist of its own.[^owasp-a10]

- **Incomplete validation.** What happens with a missing, empty, huge or wrongly typed parameter?
- **Errors handled too late.** Are errors caught where they happen, or only at the top level?
- **Unhandled exceptions.** Can one leave the system in an unknown state?
- **Failing open.** If a permission check itself throws an error, is the request refused?
- **Half-finished work.** If a transaction stops partway, is all of it undone?
- **Unexpected surroundings.** What happens when memory, disk, network or permissions run out?
- **Errors that reveal too much.** Does a message include a stack trace, a path or a query?

## Prevent

OWASP's advice, summarised.[^owasp-a10]

1. Catch each error where it happens, and recover properly. Tell the user something they can understand, log it, and alert if it matters.
2. Keep a global exception handler as a backstop.
3. If a transaction is only partly done, roll all of it back. Fail closed.
4. Add rate limits, quotas and throttling wherever you can.
5. Validate input strictly, and escape risky characters that you have to accept.
6. Watch for repeated errors, which can be a sign of an attack. Above a set rate, consider recording identical errors as a count and a time window, added to the original message. Make sure that doesn't interfere with automated logging and monitoring.
7. Handle errors, logging and alerts in one place, and the same way everywhere.
8. Use threat modelling, code review, static analysis, and stress and penetration testing.

## Weaknesses to cite

| CWE | Weakness |
| --- | --- |
| CWE-209 | Generation of an error message containing sensitive information |
| CWE-234 | Failure to handle a missing parameter |
| CWE-248 | Uncaught exception |
| CWE-476 | NULL pointer dereference |
| CWE-636 | Not failing securely (failing open) |
| CWE-703 | Improper check or handling of exceptional conditions |

This is a selection. The source page lists all 24.

## Related

- [A09 Security Logging and Alerting Failures](a09-security-logging-and-alerting-failures.md) covers what happens after an error is caught.
- [A02 Security Misconfiguration](a02-security-misconfiguration.md) also covers detailed error messages.
- [A05 Injection](a05-injection.md) covers input validation.

[^owasp-a10]: OWASP Top 10:2025, A10, by the OWASP Top 10 Team, licensed [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Summarised and reworded here.
