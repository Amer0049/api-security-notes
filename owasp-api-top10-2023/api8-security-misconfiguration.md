# API8:2023 - Security Misconfiguration

Reference: [OWASP API8:2023](https://api-security.owasp.org/editions/2023/en/0xa8-security-misconfiguration/)

## What it is

Insecure default settings, incomplete or ad hoc configuration, open cloud storage, misconfigured HTTP headers, unnecessary HTTP methods, overly permissive CORS, verbose error messages with stack traces, and missing TLS. These issues often affect the whole API stack: the gateway, servers, frameworks, and cloud services.

## How to test

1. **Security headers:** inspect responses for `Strict-Transport-Security`, `X-Content-Type-Options`, `Cache-Control`, and a suitable `Content-Security-Policy` for any browser-facing endpoints.
2. **CORS:** send an `Origin` header from another domain and check what comes back:

   ```http
   GET /api/v1/profile HTTP/1.1
   Host: api.example.test
   Origin: https://evil.example
   Authorization: Bearer <TOKEN>
   ```

   Look for `Access-Control-Allow-Origin: https://evil.example` together with `Access-Control-Allow-Credentials: true`.
3. **HTTP methods:** send an `OPTIONS` request and review `Allow`. Check whether `TRACE`, `PUT`, or `DELETE` are enabled unnecessarily.
4. **Error handling:** send malformed JSON or unexpected types and look for stack traces, framework versions, or internal paths.
5. **TLS:** check for HTTP allowed alongside HTTPS, weak TLS versions, or weak ciphers.
6. **Exposed files and consoles:** check for `/swagger`, `/api-docs`, `/actuator`, `/.env`, debug endpoints, and directory listings.
7. **Default credentials** on admin panels or management interfaces, in labs only.

## Vulnerable vs fixed behavior

Vulnerable:

```http
HTTP/1.1 500 Internal Server Error
Access-Control-Allow-Origin: https://evil.example
Access-Control-Allow-Credentials: true

{"error": "Traceback (most recent call last): File \"/srv/app/views.py\", line 42 ..."}
```

Fixed:

```http
HTTP/1.1 500 Internal Server Error
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
Cache-Control: no-store

{"error": "An unexpected error occurred", "request_id": "a1b2c3"}
```

## Remediation

- Harden and patch every part of the stack, and remove unused features, endpoints, and sample apps.
- Use a repeatable, automated configuration process, and review it regularly.
- Restrict CORS to trusted origins, and do not combine reflected origins with credentials.
- Return generic error messages to clients and log details on the server.
- Enforce TLS for all traffic and set appropriate security headers.
- Limit HTTP methods to those each endpoint needs.
