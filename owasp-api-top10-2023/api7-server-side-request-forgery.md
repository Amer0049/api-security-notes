# API7:2023 - Server Side Request Forgery (SSRF)

Reference: [OWASP API7:2023](https://api-security.owasp.org/editions/2023/en/0xa7-server-side-request-forgery/)

## What it is

SSRF occurs when an API **fetches a remote resource from a URL supplied by the user** without validating it. An attacker can make the server send requests to internal services, cloud metadata endpoints, or other systems the attacker cannot reach directly.

Common places to find it: webhook registration, URL previews or link unfurling, importing from a URL (avatar, PDF, or file import), PDF generators, and integrations with third-party services.

## How to test

1. **Find URL parameters:** `url`, `callback`, `webhook`, `redirect`, `image_url`, `feed`, `target`, `dest`, and so on. Check both request bodies and headers.
2. **Use an out-of-band listener** you control to see whether the server makes outbound requests. Burp Collaborator (Professional) is one option. Use a lab-provided listener otherwise.

   ```http
   POST /api/v1/webhooks HTTP/1.1
   Host: api.example.test
   Authorization: Bearer <TOKEN>
   Content-Type: application/json

   {"callback_url": "https://<your-collaborator-id>.oastify.com/hook"}
   ```

3. **Check whether the response is reflected** (full SSRF) or only the request is made (blind SSRF, visible only through the listener).
4. **In a local lab only**, try internal targets such as `http://127.0.0.1/`, `http://localhost:<port>/`, or cloud metadata addresses to understand the impact.
5. **Check filter bypasses in labs:** alternate IP formats, redirects from an allowed host to an internal host, and DNS names that resolve to internal IPs.

## Vulnerable vs fixed behavior

Vulnerable: the server fetches any URL and returns its contents.

```http
HTTP/1.1 200 OK

{"preview_title": "internal admin panel", "content": "..."}
```

Fixed: the server only allows approved destinations.

```http
HTTP/1.1 400 Bad Request

{"error": "URL host is not allowed"}
```

## Remediation

- Allow-list the schemes, hosts, and ports the server may contact.
- Resolve DNS and block private, loopback, and link-local address ranges (including cloud metadata IPs). Re-check after redirects.
- Disable or strictly limit HTTP redirects in the fetching client.
- Don't return raw responses from fetched URLs to the user.
- Use network segmentation and egress filtering so the API server can only reach what it needs. In cloud environments, use metadata service protections (for example, requiring IMDSv2 on AWS).
