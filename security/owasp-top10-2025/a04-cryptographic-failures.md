---
type: Security Risk
title: "A04:2025 Cryptographic Failures"
description: Missing or weak encryption, leaked keys and poor randomness. What to check for data in transit and at rest.
resource: https://top10.owasp.org/2025/A04_2025-Cryptographic_Failures/
tags: [owasp, owasp-top-10, a04, cryptography, encryption, tls, hsts, keys, secrets, hashing, randomness, post-quantum]
status: stable
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-26" }
sources:
  - id: owasp-a04
    title: "OWASP Top 10:2025, A04 Cryptographic Failures"
    author: OWASP Top 10 Team
    resource: https://top10.owasp.org/2025/A04_2025-Cryptographic_Failures/
verified:
  - {"by": "human:seehiong", "at": "2026-12-26", "x-anything-mcp-content": "sha256:7f5a4ad75eebd5d475f47a9893768dd57965d4e70f2b3e8f53ce2ee2313371c7"}
stale_after: "2027-12-26"
---

# A04:2025 Cryptographic Failures

Cryptography is missing or weak, or its keys have leaked. All data in transit should be encrypted, and sensitive data needs protection at rest too.[^owasp-a04]

## Look for

OWASP's own questions, reworded.[^owasp-a04]

- **Old algorithms.** Are weak algorithms or protocols in use, by default or in older code?
- **Poor key handling.** Are there default, weak or reused keys, or keys that are never rotated?
- **Keys in the repository.** Has a key ever been committed to source control? Check the history too.
- **Encryption not enforced.** Can a client connect without it? Is HSTS missing?
- **Certificates not checked.** Are the server certificate and its trust chain validated?
- **Unsafe modes.** Is ECB used, an IV reused, or encryption used without authentication?
- **Passwords used as keys.** Is a password used as a key with no password-based key derivation?
- **Weak randomness.** Do security values come from a generator that isn't meant for cryptography?
- **Weak hashes.** Are MD5 or SHA-1 used where a cryptographic hash is needed?
- **Leaks and downgrades.** Do errors or timing reveal anything? Can the algorithm be downgraded?

## Prevent

OWASP's advice, summarised.[^owasp-a04]

1. Classify data by sensitivity, and apply controls to match.
2. Don't keep sensitive data you don't need.
3. Encrypt sensitive data at rest, and all data in transit. Use TLS 1.2 or later with forward secrecy, and enforce HTTPS with HSTS.
4. Use well-trusted implementations, and keep algorithms and keys current. Keep the most sensitive keys in an HSM.
5. Always use authenticated encryption. Never reuse an IV with the same key.
6. Generate keys and other security values with cryptographic randomness.
7. Store passwords with a strong, adaptive hash that uses a salt and a work factor, such as Argon2, yescrypt, scrypt or PBKDF2-HMAC-SHA-512.
8. Avoid MD5, SHA-1, CBC mode and PKCS #1 v1.5 padding.
9. Don't cache responses that hold sensitive data.
10. Don't use unencrypted protocols such as FTP.
11. Prepare for post-quantum cryptography, so that high-risk systems are safe by the end of 2030.

## Weaknesses to cite

| CWE | Weakness |
| --- | --- |
| CWE-319 | Cleartext transmission of sensitive information |
| CWE-321 | Use of a hard-coded cryptographic key |
| CWE-327 | Use of a broken or risky cryptographic algorithm |
| CWE-331 | Insufficient entropy |
| CWE-338 | Use of a cryptographically weak pseudo-random number generator |
| CWE-916 | Use of a password hash with insufficient computational effort |

This is a selection. The source page lists all 32.

## Related

- [NIST password verifiers](/security/nist-800-63b-4/password-verifiers.md) has the requirements for storing passwords.
- [A07 Authentication Failures](a07-authentication-failures.md) covers logins and sessions.

[^owasp-a04]: OWASP Top 10:2025, A04, by the OWASP Top 10 Team, licensed [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Summarised and reworded here.
