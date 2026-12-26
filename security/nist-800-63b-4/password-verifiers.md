---
type: Security Requirement
title: "NIST SP 800-63B-4: password verifiers"
description: What a service that checks passwords must and should do, including length, blocklists, storage and rate limits.
resource: https://pages.nist.gov/800-63-4/sp800-63b/authenticators/#passwordver
tags: [nist, sp-800-63b-4, passwords, authentication, login, hashing, rate-limiting, mfa]
status: stable
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-26" }
sources:
  - id: nist-verifiers
    title: "NIST SP 800-63B-4, section 3.1.1.2, Password Verifiers"
    resource: https://pages.nist.gov/800-63-4/sp800-63b/authenticators/#passwordver
  - id: nist-throttle
    title: "NIST SP 800-63B-4, section 3.2.2, Rate Limiting (Throttling)"
    resource: https://pages.nist.gov/800-63-4/sp800-63b/authenticators/#throttle
verified:
  - {"by": "human:seehiong", "at": "2026-12-26"}
  - {"by": "human:seehiong", "at": "2026-12-26", "x-anything-mcp-content": "sha256:479579a85f49ff0825fad0a52f836c83fea0d03e266914206a57e55009cb80e6"}
stale_after: "2027-12-26"
---

# NIST SP 800-63B-4: password verifiers

A verifier is the service that checks the password. In NIST's wording, SHALL is a requirement and SHOULD is a recommendation. Keep the two apart when you report a finding.

This page is about passwords that a service checks centrally. A PIN or password that only unlocks an authenticator on the user's own device is an "activation secret", which has different rules in section 3.2.10.

## Choosing a password

From section 3.1.1.2.[^nist-verifiers]

| Topic | Level | Rule |
| --- | --- | --- |
| Length, password only | SHALL | At least 15 characters |
| Length, only used as part of MFA | SHALL | At least 8 characters |
| Maximum length | SHOULD | Allow at least 64 characters |
| Characters | SHOULD | Accept all printing ASCII, spaces and Unicode |
| Counting length | SHALL | Count each Unicode code point as one character |
| Composition | SHALL NOT | Require a mix of character types |
| Regular changes | SHALL NOT | Require them |
| Change after a compromise | SHALL | Force a change when there is evidence of one |
| Blocklist | SHALL | Compare the whole new password with a blocklist of commonly used, expected or compromised passwords. If it is on the list, reject it, give the reason and require a different one |
| Hints | SHALL NOT | Show a hint to someone who hasn't signed in |
| Security questions | SHALL NOT | Ask for them when a password is chosen |
| Guidance | SHALL | Help the user choose a strong password |

## Entering a password

- **SHALL** allow password managers and autofill.[^nist-verifiers]
- **SHOULD** allow paste, and offer to show the password.[^nist-verifiers]
- **SHALL** check the whole password, without cutting it short.[^nist-verifiers]
- **SHALL** use approved encryption and an authenticated protected channel.[^nist-verifiers]

## Storing a password

- **SHALL** salt and hash it with a suitable password hashing scheme. The salt is at least 32 bits, and chosen so that two passwords are unlikely to share one. Store the salt and the hash for each password.[^nist-verifiers]
- **SHOULD** set the cost factor as high as is practical, and raise it over time.[^nist-verifiers]
- **SHOULD** add a keyed hash or encryption step. If there is one, its key is a secret that only the verifier knows. It **SHALL** come from an approved random bit generator and be stored apart from the hashes.[^nist-verifiers]

## Limiting attempts

- **SHALL** limit online guessing.[^nist-verifiers] The upper bound is 100 failed attempts in a row with one authenticator on one account. That authenticator is then disabled. If the failed attempts involve more than one, such as a password and a security key, they are all disabled. A lower limit is allowed.[^nist-throttle]
- **SHALL** require a disabled authenticator to be bound to the account again before it can be used.[^nist-throttle]
- **SHOULD** reset the count after a successful login, but only for the authenticators that were used. An authenticator's maximum assurance level (AAL) **SHALL NOT** be higher than that of the session that resets it.[^nist-throttle]

## Common mistakes

This list is ours, not NIST's.

- Requiring "one capital, one number, one symbol", or a change every 90 days. Both go against a SHALL NOT.
- Allowing 8 characters when the password is the only factor. The minimum is 15.
- Blocking paste in the password field. That goes against a SHOULD.

## Related

- [A01:2025 Broken Access Control](/security/owasp-top10-2025/a01-broken-access-control.md) covers what a user can do once signed in.

[^nist-verifiers]: NIST SP 800-63B-4, section 3.1.1.2. Summarised here; the source has the exact wording.
[^nist-throttle]: NIST SP 800-63B-4, section 3.2.2. Summarised here; the source has the exact wording.
