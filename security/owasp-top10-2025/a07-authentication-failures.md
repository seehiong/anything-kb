---
type: Security Risk
title: "A07:2025 Authentication Failures"
description: The system accepts the wrong person as a real user. Logins, MFA, recovery, sessions and tokens to check.
resource: https://top10.owasp.org/2025/A07_2025-Authentication_Failures
tags: [owasp, owasp-top-10, a07, authentication, login, mfa, sessions, credential-stuffing, brute-force, passwords, jwt]
status: stable
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-26" }
sources:
  - id: owasp-a07
    title: "OWASP Top 10:2025, A07 Authentication Failures"
    author: OWASP Top 10 Team
    resource: https://top10.owasp.org/2025/A07_2025-Authentication_Failures
  - id: owasp-rest
    title: "OWASP Cheat Sheet Series, REST Security"
    author: Cheat Sheets Series Team
    resource: https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html
verified:
  - {"by": "human:seehiong", "at": "2026-12-26", "x-anything-mcp-content": "sha256:b476a5c278c4968433f6b2da28797bf0df4af1e03029730396375843cd8b2c5d"}
stale_after: "2027-12-26"
---

# A07:2025 Authentication Failures

The system accepts an invalid user as a real one. This covers automated login attacks, weak credentials, weak MFA and poor session handling.[^owasp-a07]

## Look for

Based on OWASP's description, reworded as review questions.[^owasp-a07]

- **Automated attacks.** Are credential stuffing, password spraying and brute force blocked quickly?
- **Weak or default passwords.** Does `admin`/`admin` or a well-known password work?
- **Breached passwords.** Can someone sign up with a password that is known to have leaked?
- **Weak recovery.** Does account recovery rely on security questions?
- **Poor storage.** Are passwords in plain text, encrypted, or weakly hashed?
- **Missing MFA.** Is MFA missing, ineffective, or easy to avoid through a fallback?
- **Exposed session IDs.** Is the session ID in a URL, a hidden field or another insecure place that the client can read?
- **Reused sessions.** Does the session ID stay the same after login?
- **Sessions that don't end.** Do sessions and SSO tokens still work after logout or a long idle time?
- **Unchecked tokens.** Are a token's scope and audience checked?

## Prevent

OWASP's advice, summarised. Items 1 to 10 are from the A07 page.[^owasp-a07] Item 11 is from OWASP's REST security cheat sheet.[^owasp-rest]

1. Use MFA, and enforce it.
2. Support password managers.
3. Ship with no default credentials, especially for admins.
4. Check new passwords against the 10,000 worst passwords and lists of breached ones.
5. Follow NIST SP 800-63B for password length, complexity and rotation. Don't make people change passwords regularly, but force a reset immediately if you suspect a breach.
6. Give the same message whether or not an account exists.
7. Limit or slow down failed logins, without letting an attacker lock real users out. Log failures, and alert on attacks.
8. Use a server-side session manager that creates a new, random, high-entropy session ID after login. Keep the ID in a secure cookie. End the session at logout, after a time with no activity, and at a fixed maximum age.
9. Prefer a well-trusted, ready-made login system.
10. For JWTs, validate `aud`, `iss` and the scopes.
11. Those claims mean nothing if the token is forged or expired. Verify the JWT's signature or MAC first, with an algorithm set by your server and not by the token's header. Refuse `alg: none`, and check `exp`, and `nbf` if present.

OWASP's page points to section 5.1.1 of SP 800-63B, which is the older numbering. In SP 800-63B-4, passwords are in section 3.1.1: see [NIST password verifiers](/security/nist-800-63b-4/password-verifiers.md).

## Weaknesses to cite

| CWE | Weakness |
| --- | --- |
| CWE-287 | Improper authentication |
| CWE-307 | Improper restriction of excessive authentication attempts |
| CWE-384 | Session fixation |
| CWE-521 | Weak password requirements |
| CWE-613 | Insufficient session expiration |
| CWE-798 | Use of hard-coded credentials |

This is a selection. The source page lists all 36.

## Related

- [NIST password verifiers](/security/nist-800-63b-4/password-verifiers.md) has the current password rules.
- [A01 Broken Access Control](a01-broken-access-control.md) covers what a user can do once signed in.
- [A04 Cryptographic Failures](a04-cryptographic-failures.md) covers hashing.

[^owasp-a07]: OWASP Top 10:2025, A07, by the OWASP Top 10 Team, licensed [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Summarised and reworded here.
[^owasp-rest]: OWASP Cheat Sheet Series, REST Security, by the Cheat Sheets Series Team, licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Summarised in our own words; the source has the details.
