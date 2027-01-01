# Security

Short summaries of public security standards, and our own checklists. Each page names the version it covers and links to its source. The source is the authority.

## OWASP Top 10:2025

- [A01:2025 Broken Access Control](owasp-top10-2025/a01-broken-access-control.md) - Users can act outside their permissions. What to look for in a review, and how to prevent it.
- [A02:2025 Security Misconfiguration](owasp-top10-2025/a02-security-misconfiguration.md) - A system, app or cloud service is set up insecurely. Defaults, extra features, headers and error messages to check.
- [A03:2025 Software Supply Chain Failures](owasp-top10-2025/a03-software-supply-chain-failures.md) - Vulnerable or malicious dependencies, tools and build pipelines. What to track, patch and lock down.
- [A04:2025 Cryptographic Failures](owasp-top10-2025/a04-cryptographic-failures.md) - Missing or weak encryption, leaked keys and poor randomness. What to check for data in transit and at rest.
- [A05:2025 Injection](owasp-top10-2025/a05-injection.md) - Untrusted input runs as part of a query, command or page. Covers SQL injection, command injection and XSS.
- [A06:2025 Insecure Design](owasp-top10-2025/a06-insecure-design.md) - A needed control was never designed in. Threat modelling, business logic and misuse cases to review.
- [A07:2025 Authentication Failures](owasp-top10-2025/a07-authentication-failures.md) - The system accepts the wrong person as a real user. Logins, MFA, recovery, sessions and tokens to check.
- [A08:2025 Software or Data Integrity Failures](owasp-top10-2025/a08-software-or-data-integrity-failures.md) - Code or data is trusted without checking that it is unaltered. Updates, plugins, pipelines and deserialization.
- [A09:2025 Security Logging and Alerting Failures](owasp-top10-2025/a09-security-logging-and-alerting-failures.md) - Attacks go unnoticed because events aren't logged, watched or acted on. What to log, and what to keep out.
- [A10:2025 Mishandling of Exceptional Conditions](owasp-top10-2025/a10-mishandling-of-exceptional-conditions.md) - Errors and unusual situations leave the system open or unstable. Fail closed, roll back and say little.

## OWASP Top 10:2021, replaced by 2025

- [A01:2021 Broken Access Control](owasp-top10-2021/a01-broken-access-control.md) - The 2021 version of this category, kept for reading older reports. Use the 2025 page for new reviews.

## NIST SP 800-63B-4

- [Password verifiers](nist-800-63b-4/password-verifiers.md) - What a service that checks passwords must and should do, including length, blocklists, storage and rate limits.

## Checklists

- [Review an MCP server that uses HTTP](checklists/mcp-http-server.md) - Checks for an MCP server that runs on the user's own computer and uses Streamable HTTP, before it is published.
- [Redact PII and sensitive metadata before sharing](checklists/pii-data-redaction.md) - Checks for removing personal data, secrets, timestamps, session IDs and local paths from screenshots, logs, recordings and posts before publishing them.
