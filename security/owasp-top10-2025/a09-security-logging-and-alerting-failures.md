---
type: Security Risk
title: "A09:2025 Security Logging and Alerting Failures"
description: Attacks go unnoticed because events aren't logged, watched or acted on. What to log, and what to keep out.
resource: https://top10.owasp.org/2025/A09_2025-Security_Logging_and_Alerting_Failures
tags: [owasp, owasp-top-10, a09, logging, alerting, monitoring, audit-trail, incident-response, log-injection, pii]
status: stable
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-26" }
sources:
  - id: owasp-a09
    title: "OWASP Top 10:2025, A09 Security Logging and Alerting Failures"
    author: OWASP Top 10 Team
    resource: https://top10.owasp.org/2025/A09_2025-Security_Logging_and_Alerting_Failures
verified:
  - {"by": "human:seehiong", "at": "2026-12-26", "x-anything-mcp-content": "sha256:6525256651266b3b31fe8678d1aa4530d57120cccd4f01af4d714174991f70e8"}
stale_after: "2027-12-26"
---

# A09:2025 Security Logging and Alerting Failures

Attacks aren't noticed or acted on, because events aren't logged, watched or alerted on. The 2025 name puts more weight on alerting.[^owasp-a09]

## Look for

Based on OWASP's description, reworded as review questions.[^owasp-a09]

- **Missing events.** Are logins, failed logins and high-value transactions all logged?
- **Unclear logs.** Do warnings and errors leave a useful record?
- **Logs that can be changed.** Are they protected from tampering, and backed up somewhere else?
- **Nobody watching.** Are application and API logs checked for suspicious activity?
- **No alerts.** Would a penetration test or scan set one off? Would an attack in progress?
- **Alerts that don't help.** Are there too many false alarms, or no playbook for what to do next?
- **Secrets in logs.** Do logs hold personal data or credentials, or can users see them?
- **Log injection.** Is log data encoded, so input can't attack the logging system?

## Prevent

OWASP's advice, summarised. It says to use some or all of these, depending on the application's risk.[^owasp-a09]

1. Log every login, access control and server-side validation failure, with enough context to find the account. Keep logs long enough for a later investigation.
2. Log every security control, whether it succeeds or fails.
3. Use a format that log tools can read, and encode the data.
4. Give every transaction an audit trail that can't be quietly changed, such as an append-only table.
5. If a transaction hits an error, roll it back. Fail closed.
6. Alert on suspicious behaviour, with a playbook for each alert.
7. Plant honeytokens: fake data that nothing should touch, so any access is worth an alert.
8. Have an incident response and recovery plan, such as one based on NIST SP 800-61.

## Weaknesses to cite

| CWE | Weakness |
| --- | --- |
| CWE-117 | Improper output neutralization for logs |
| CWE-223 | Omission of security-relevant information |
| CWE-532 | Insertion of sensitive information into a log file |
| CWE-778 | Insufficient logging |

This is a selection. The source page lists all 5.

## Related

- [A10 Mishandling of Exceptional Conditions](a10-mishandling-of-exceptional-conditions.md) covers the errors that should be logged.
- [A01 Broken Access Control](a01-broken-access-control.md) covers the access failures to log.
- [MCP server over HTTP](/security/checklists/mcp-http-server.md) covers secrets in recordings.

[^owasp-a09]: OWASP Top 10:2025, A09, by the OWASP Top 10 Team, licensed [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Summarised and reworded here.
