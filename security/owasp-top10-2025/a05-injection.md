---
type: Security Risk
title: "A05:2025 Injection"
description: Untrusted input runs as part of a query, command or page. Covers SQL injection, command injection and XSS.
resource: https://top10.owasp.org/2025/A05_2025-Injection
tags: [owasp, owasp-top-10, a05, injection, sql-injection, xss, command-injection, input-validation, orm, prompt-injection]
status: stable
generated: { by: claude-code/claude-opus-5-6, at: "2026-12-26" }
sources:
  - id: owasp-a05
    title: "OWASP Top 10:2025, A05 Injection"
    author: OWASP Top 10 Team
    resource: https://top10.owasp.org/2025/A05_2025-Injection
  - id: owasp-xss
    title: "OWASP Cheat Sheet Series, Cross Site Scripting Prevention"
    author: Cheat Sheets Series Team
    resource: https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
verified:
  - {"by": "human:seehiong", "at": "2026-12-26", "x-anything-mcp-content": "sha256:fb231f19c0fe9b6dc3387ac10a4bc77bce4a959041e171d7e10188d0d1d9d556"}
stale_after: "2027-12-26"
---

# A05:2025 Injection

Untrusted input reaches an interpreter, such as a database, shell or browser, and runs as part of a command. The fix is to keep data separate from commands.[^owasp-a05]

## Look for

Based on OWASP's description, reworded as review questions.[^owasp-a05]

- **Unchecked input.** Is user input used without being validated, filtered or sanitised?
- **Queries built from text.** Is input joined into SQL, a shell command or a stored procedure?
- **Missing escaping.** Do dynamic queries go to an interpreter without escaping that suits it?
- **ORM searches.** Can input change an ORM's search parameters and return extra records?

## Prevent

OWASP's advice, summarised. Items 1 to 5 are from the A05 page.[^owasp-a05] Item 6 is from OWASP's XSS cheat sheet.[^owasp-xss]

1. Use a safe API that avoids the interpreter, a parameterised interface or an ORM. An ORM isn't safe by itself: joining input into its query text can still allow injection.
2. Check stored procedures too. They can still be injectable if they join text into a query.
3. Validate input on the server against what is allowed. This helps, but isn't a complete defence.
4. For any dynamic query that is left, escape with that interpreter's own syntax. OWASP warns that this is fragile.
5. Don't take table or column names from users. They can't be escaped.
6. For XSS, put untrusted data on the page as text, not as HTML. If it has to go somewhere else, such as an attribute or a link, encode it for that place, and check that a link starts with an allowed scheme such as `https`. Never put it straight into a script, a style block or an event handler, where encoding isn't enough. If users may write HTML, clean it with a maintained sanitiser.

Prompt injection is related, but it is in a different list: LLM01:2025 in the OWASP Top 10 for LLM applications. OWASP points to it from this page.[^owasp-a05]

## Weaknesses to cite

| CWE | Weakness |
| --- | --- |
| CWE-20 | Improper input validation |
| CWE-77 | Command injection |
| CWE-78 | OS command injection |
| CWE-79 | Cross-site scripting (XSS) |
| CWE-89 | SQL injection |
| CWE-94 | Code injection |

This is a selection. The source page lists all 37.

## Related

- [A10 Mishandling of Exceptional Conditions](a10-mishandling-of-exceptional-conditions.md) also depends on input validation.
- [MCP server over HTTP](/security/checklists/mcp-http-server.md) covers treating documents and tool results as data.

[^owasp-a05]: OWASP Top 10:2025, A05, by the OWASP Top 10 Team, licensed [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Summarised and reworded here.
[^owasp-xss]: OWASP Cheat Sheet Series, Cross Site Scripting Prevention, by the Cheat Sheets Series Team, licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Summarised in our own words; the source has the details for each context.
