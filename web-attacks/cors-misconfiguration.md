# CORS Misconfiguration

## Overview

Cross-Origin Resource Sharing (CORS) is a browser mechanism that lets a server state which other origins may read its responses through JavaScript. The browser sends an `Origin` header, and the server responds with headers such as `Access-Control-Allow-Origin` and `Access-Control-Allow-Credentials`.

A misconfiguration occurs when the server trusts origins it should not, for example by reflecting any supplied `Origin`, allowing the `null` origin, or using weak pattern matching, especially when combined with `Access-Control-Allow-Credentials: true`.

## Why it matters

If a malicious website can make credentialed cross-origin requests and read the responses, it may be able to read a logged-in user's private data from the vulnerable application.

## How a tester checks (authorized lab)

1. **Find endpoints that return sensitive data** and that rely on cookies or other automatically sent credentials.
2. **Send requests with different `Origin` values** in a lab: an unrelated origin, the `null` origin, and origins that resemble trusted ones (for example, a subdomain or a trusted domain used as a prefix or suffix).
3. **Review the response headers.** Note whether the supplied origin is reflected in `Access-Control-Allow-Origin` and whether `Access-Control-Allow-Credentials: true` is present.
4. **Check preflight handling** (`OPTIONS`) for allowed methods and headers.
5. **Review configuration** of CORS middleware, gateways, and CDN rules.

## Indicators

| Vulnerable implementation | Secure implementation |
|---------------------------|-----------------------|
| `Access-Control-Allow-Origin` reflects any supplied origin | Only explicitly allow-listed origins are returned |
| Reflected origin combined with `Access-Control-Allow-Credentials: true` | Credentials only allowed for specific trusted origins, never with wildcards |
| `null` origin allowed with credentials | `null` origin not trusted |
| Allow-list based on loose substring or prefix matching | Exact origin matching (scheme, host, and port) |

## Remediation and secure design

- Maintain an explicit allow-list of trusted origins and compare origins exactly.
- Never combine a wildcard or reflected origin with `Access-Control-Allow-Credentials: true`.
- Do not trust the `null` origin.
- Limit allowed methods and headers to what is needed.
- Do not rely on CORS for access control; enforce authentication and authorization on the server for every request.

## References

- [PortSwigger Web Security Academy - CORS](https://portswigger.net/web-security/cors)
- [OWASP CORS Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/CORS_Security_Cheat_Sheet.html)
- [API8:2023 - Security Misconfiguration](../owasp-api-top10-2023/api8-security-misconfiguration.md)
