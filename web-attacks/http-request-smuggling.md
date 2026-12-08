# HTTP Request Smuggling

## Overview

HTTP request smuggling occurs when the servers in a request chain, such as a front-end proxy or load balancer and a back-end application server, disagree about where one HTTP request ends and the next begins. HTTP/1.1 can indicate body length with either a `Content-Length` header or chunked `Transfer-Encoding`. If two servers interpret these headers differently, part of one request can be treated as the start of the next request on the shared connection.

Related variants arise when front-end and back-end servers handle HTTP/2 and HTTP/1.1 differently (sometimes called HTTP/2 downgrade desynchronization).

## Why it matters

Desynchronization can let one user's request interfere with another user's request on the same connection. Depending on the setup, this can bypass front-end security controls, poison caches, or capture other users' requests.

## How a tester checks (authorized lab)

> Request smuggling tests can affect other users who share the same connection. Only test in a dedicated lab or with explicit written permission and an agreed approach.

1. **Map the architecture.** Identify proxies, CDNs, load balancers, and back-end servers, and note which HTTP versions are used between them.
2. **Review header handling.** Check how each layer handles requests that contain both `Content-Length` and `Transfer-Encoding`, duplicate length headers, or malformed headers.
3. **Use detection techniques designed for labs.** PortSwigger's Web Security Academy covers timing-based and differential detection methods that avoid harming other users.
4. **Confirm carefully.** Reproduce findings only in an isolated lab environment.

## Indicators

| Vulnerable implementation | Secure implementation |
|---------------------------|-----------------------|
| Front-end and back-end parse `Content-Length` and `Transfer-Encoding` differently | All layers normalize and agree on request boundaries |
| Ambiguous or duplicate length headers forwarded downstream | Ambiguous requests rejected with `400 Bad Request` |
| HTTP/2 downgraded to HTTP/1.1 without strict validation | HTTP/2 used end to end, or downgrades strictly validated |
| Back-end connections reused after a parsing error | Connections closed after errors |

## Remediation and secure design

- Use HTTP/2 end to end where possible.
- Configure front-end servers to normalize ambiguous requests and reject requests with conflicting or malformed length headers.
- Ensure all servers in the chain use the same, up-to-date HTTP parsing behavior.
- Close connections to the back-end after any request parsing error.
- Keep proxies, load balancers, and application servers patched.

## References

- [PortSwigger Web Security Academy - HTTP request smuggling](https://portswigger.net/web-security/request-smuggling)
- [OWASP HTTP Request Smuggling Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Request_Smuggling_Prevention_Cheat_Sheet.html)
