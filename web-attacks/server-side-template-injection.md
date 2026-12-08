# Server-Side Template Injection (SSTI)

## Overview

Server-side template engines (such as Jinja2, Twig, Freemarker, Velocity, and ERB) combine templates with data to generate pages, emails, and documents. Server-side template injection occurs when **user input is embedded into the template itself** rather than passed to it as data. The template engine then evaluates the input as template code.

This is different from cross-site scripting, which runs in the user's browser. SSTI runs on the server and can, depending on the engine and configuration, expose server data or lead to remote code execution.

## Why it matters

Template engines often have access to application objects and, in some cases, to the underlying runtime. SSTI is a form of injection and falls under A05:2025 Injection in the OWASP Top 10:2025.

## How a tester checks (authorized lab)

1. **Find template-driven features:** custom email templates, profile pages, report or PDF generation, CMS themes, and notification content.
2. **Identify reflected input.** Submit plain text and see where it appears in the rendered output.
3. **Distinguish data from template code.** In a lab, submit a harmless arithmetic expression in the syntax of common template engines and check whether the result is evaluated (for example, whether the output shows the computed value rather than the literal input).
4. **Identify the engine** from error messages, syntax behavior, or technology fingerprints, since remediation depends on the engine.
5. **Review code.** Check whether user input is concatenated into template strings or passed as template context variables.

## Indicators

| Vulnerable implementation | Secure implementation |
|---------------------------|-----------------------|
| User input concatenated into a template string | User input passed to a fixed template as a context variable |
| Users allowed to edit templates that run on the server | User-defined templates run in a sandboxed engine with limited features |
| Template errors reveal engine details | Generic error messages; details logged server-side |
| Template engine runs with full runtime access | Engine restricted; unnecessary built-ins and functions disabled |

## Remediation and secure design

- Never build templates from user input. Pass user data to templates as variables.
- If users must customize templates, use a logic-less or sandboxed template engine and restrict available objects and functions.
- Apply strict input validation with allow-lists where user input reaches rendering logic.
- Run rendering services with least privilege and isolate them from sensitive systems.
- Keep template engines and dependencies updated.

## References

- [PortSwigger Web Security Academy - Server-side template injection](https://portswigger.net/web-security/server-side-template-injection)
- [OWASP Server-Side Template Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Template_Injection_Prevention_Cheat_Sheet.html)
- [OWASP Top 10:2025 - A05 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/)
