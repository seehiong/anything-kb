---
type: Checklist
title: Redact PII and sensitive metadata before sharing
description: Checks for removing personal data, secrets, timestamps, session IDs and local paths from screenshots, logs, recordings and posts before publishing them.
tags: [pii, redaction, privacy, screenshots, logs, metadata, checklist, review, security]
status: stable
generated: { by: antigravity/gemini, at: "2027-01-01" }
sources:
  - id: nist-800-122
    title: "NIST SP 800-122: Guide to Protecting the Confidentiality of Personally Identifiable Information (PII)"
    author: National Institute of Standards and Technology
    resource: https://csrc.nist.gov/pubs/sp/800/122/final
  - id: owasp-a09
    title: "OWASP Top 10:2025, A09 Security Logging and Alerting Failures"
    author: OWASP Top 10 Team
    resource: https://top10.owasp.org/2025/A09_2025-Security_Logging_and_Alerting_Failures
verified:
  - {"by": "human:seehiong", "at": "2027-01-01T21:11:45+08:00", "x-anything-mcp-content": "sha256:1cadfbeb094f576e625d678aeb2ff3c951c0321ff3531c25486736aa04a0d140"}
---

# Redact PII and sensitive metadata before sharing

OWASP flags sensitive information in logs as a risk.[^owasp-a09] In practice, also check terminal output, scan records, and screenshots for values such as exact timestamps, session IDs, cookies, local paths, and usernames. Treat every artifact as potentially containing personally identifiable information (PII) or linkable metadata until you have checked it.[^nist-800-122]

This checklist covers **screenshots**, **scan/session recordings**, **logs**, **text snippets**, **documents**, and **archives** before they go into a blog post, issue, PR, or prompt to a cloud AI model.

## What to look for

| Category | Examples | Where it hides |
| --- | --- | --- |
| Direct identifiers | Full names, email addresses, phone numbers, government IDs, usernames | Authorization lines, commit headers, browser tabs, terminal prompts |
| Session & scan metadata | Session IDs, request IDs, exact timestamps, expiry dates, correlation tokens | Report subtitles, inline code pills, AI "thinking" blocks, filenames |
| Secrets & credentials | Cookies, `Authorization` headers, API keys, bearer tokens, `.env` values, private keys | HTTP request/response dumps, curl examples, environment logs |
| Environment details | Local filesystem paths (`C:\Users\...`, `/home/...`), internal IPs, private hostnames, `localhost` ports | Stack traces, error messages, window titles, MCP/tool call logs |
| File metadata | Camera/GPS EXIF tags, author fields, original creation timestamps | Raw PNG/JPG screenshots, PDFs, exported archives |

## Redaction checks

These are our own checks, grounded in the confidentiality guidance of NIST SP 800-122[^nist-800-122] and the logging hygiene in [A09:2025 Security Logging and Alerting Failures](/security/owasp-top10-2025/a09-security-logging-and-alerting-failures.md).[^owasp-a09]

1. **Replace sensitive pixels in images.** Apply an opaque mask over the entire value and export a flattened raster copy. Verify that the shared file contains no original pixels under the mask, editable layers, or recoverable annotations. Blur, pixelation, and translucent overlays can leave details readable or inferable.
2. **Cover the whole token, including code pills and edges.** Check that the first and last character of a masked session ID, timestamp, or hash aren't peeking past the box.
3. **Check every occurrence, not just the first.** AI transcripts and logs often repeat the same session ID, date, or hostname in both reasoning/thinking blocks and the final answer.
4. **Redact text before copying it into screenshots or prompts.** Remove cookies, tokens, and user identifiers before transferring content to another tool or service. This limits further exposure. Copies already captured in logs, backups, caches, or third-party systems can still contain the original values. If a credential has already been exposed, revoke it promptly and issue a replacement if needed.
5. **Remove sensitive metadata from exports.** Check images for EXIF and embedded text, recordings for tags, documents for author and revision metadata, and archives for comments, stored paths and timestamps. Check files inside the archive as well.
6. **Verify the exact files you will share.** Reopen images at full size. Play recordings through, including audio and subtitles. Check PDFs and other documents for recoverable text, annotations, hidden layers, attachments and metadata. Search exported text and structured files for known sensitive values and patterns such as `Authorization` and local home paths. Inspect an archive’s member names and extracted files. Use manual inspection alongside searches.
7. **Keep a single rule for hashes and dates.** Decide deliberately whether a hash or date is part of the public proof (for example, an external head hash published on purpose). Mask everything else.

## Report a finding

When reviewing an artifact, list:
- File name (and line number or image region)
- Category from the table above
- What value or pattern leaked (describe the type, don't paste the real secret)
- Whether removal was verified in the exported file, the value is only obscured, or verification is still pending

[^nist-800-122]: NIST Special Publication 800-122, *Guide to Protecting the Confidentiality of Personally Identifiable Information (PII)*, April 2010.
[^owasp-a09]: OWASP Top 10:2025, A09, by the OWASP Top 10 Team, licensed [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).
