# SSRF and Cloud Metadata Exposure

## Overview

Server-side request forgery (SSRF) occurs when an application fetches a remote resource from a URL or host that a user can influence, without adequately validating the destination. The server then makes requests the user could not make directly, for example to internal services or cloud infrastructure.

Cloud metadata services (such as the AWS Instance Metadata Service, the Google Cloud metadata server, and the Azure Instance Metadata Service) provide instance information to workloads running on the instance. If an SSRF flaw can reach them, and they are not protected, the response may include temporary credentials or configuration data.

## Why it matters

SSRF can expose internal services, bypass network controls, and, in cloud environments, lead to credential theft and lateral movement. In the OWASP Top 10:2025, SSRF is included under A01:2025 Broken Access Control.

## How a tester checks (authorized lab)

1. **Find features that fetch URLs:** webhooks, URL previews, file or avatar imports, PDF generators, and integrations.
2. **Identify user-controlled destinations:** parameters such as `url`, `callback`, `webhook`, `image_url`, or host names in headers.
3. **Use an out-of-band listener you control** (for example, a lab-provided interaction service) to detect whether the server makes outbound requests, including blind SSRF.
4. **In a local lab only**, check whether internal addresses or metadata endpoints are reachable through the feature, and whether responses are returned to the user.
5. **Review defenses:** destination allow-lists, DNS resolution checks, redirect handling, and metadata service configuration (for example, whether IMDSv2 is required on AWS).

## Indicators

| Vulnerable implementation | Secure implementation |
|---------------------------|-----------------------|
| Server fetches any user-supplied URL | Destinations restricted to an allow-list of schemes, hosts, and ports |
| Redirects followed without re-validation | Redirects disabled or re-validated against the allow-list |
| Private, loopback, and link-local addresses reachable | Internal address ranges blocked after DNS resolution |
| Raw fetched content returned to the user | Only processed, expected data returned |
| Cloud metadata service accessible without session tokens or with permissive settings | Metadata service requires session tokens (IMDSv2) or equivalent protections; least-privilege instance roles |

## Remediation and secure design

- Allow-list the schemes, hosts, and ports the server may contact.
- Resolve DNS and block private, loopback, link-local, and metadata address ranges; re-check after every redirect.
- Disable HTTP redirects in the fetching client where possible.
- Do not return raw responses from fetched resources to users.
- Apply egress filtering and network segmentation so application servers can only reach required services.
- Harden cloud metadata access (for example, require IMDSv2 on AWS) and assign least-privilege roles to workloads.

## References

- [PortSwigger Web Security Academy - SSRF](https://portswigger.net/web-security/ssrf)
- [OWASP Server-Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP Top 10:2025 - A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/)
- [API7:2023 - Server Side Request Forgery](../owasp-api-top10-2023/api7-server-side-request-forgery.md)
