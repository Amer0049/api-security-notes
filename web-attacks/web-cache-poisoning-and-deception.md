# Web Cache Poisoning and Web Cache Deception

## Overview

Caches (CDNs, reverse proxies, and application caches) store responses and serve them to later users to improve performance. Two related but different issues arise:

- **Web cache poisoning:** an attacker manipulates an input that is **not part of the cache key** (an "unkeyed" input, such as a header) so the application generates a harmful response, which the cache then stores and serves to other users.
- **Web cache deception:** an attacker tricks a cache into storing a **sensitive, user-specific response** (for example, an account page) under a URL that looks like a static file, and then retrieves it.

## Why it matters

Both issues turn a shared cache into a delivery mechanism. Cache poisoning can affect many users from a single request; cache deception can expose private data such as account details or session information.

## How a tester checks (authorized lab)

> Cache tests can affect other users if they share cached responses. Use a cache buster unique to your test (for example, a unique query parameter), and only test in a lab or with explicit written permission.

1. **Identify caching.** Look at response headers such as `Cache-Control`, `Age`, `X-Cache`, and `Via` to see whether and how responses are cached.
2. **Identify unkeyed inputs.** Compare responses when adding headers or parameters that should not change content (for example, forwarding headers). Check whether the response reflects them.
3. **Check cache keys.** Determine which parts of the request are included in the cache key.
4. **Cache deception.** Check whether dynamic, authenticated pages are cached when requested with a static-looking path or extension, and whether path normalization differs between the cache and the application.

## Indicators

| Vulnerable implementation | Secure implementation |
|---------------------------|-----------------------|
| Unkeyed headers or parameters reflected in cached responses | Unkeyed inputs not reflected, or included in the cache key |
| Authenticated or user-specific responses cached publicly | `Cache-Control: private, no-store` on user-specific responses |
| Cache decides cacheability by file extension alone | Cacheability based on the response's `Content-Type` and `Cache-Control` |
| Cache and origin normalize paths differently | Consistent path handling across cache and origin |

## Remediation and secure design

- Avoid using unkeyed inputs in responses; if unavoidable, include them in the cache key with `Vary` where appropriate.
- Mark user-specific and authenticated responses as non-cacheable (`Cache-Control: private, no-store`).
- Base caching decisions on the response rather than the request URL or extension.
- Align URL parsing and path normalization between the cache and the origin.
- Validate and normalize forwarding headers at the edge.

## References

- [PortSwigger Web Security Academy - Web cache poisoning](https://portswigger.net/web-security/web-cache-poisoning)
- [PortSwigger Web Security Academy - Web cache deception](https://portswigger.net/web-security/web-cache-deception)
- [OWASP Web Cache Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Web_Cache_Security_Cheat_Sheet.html)
