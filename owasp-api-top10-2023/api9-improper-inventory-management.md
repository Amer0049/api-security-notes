# API9:2023 - Improper Inventory Management

Reference: [OWASP API9:2023](https://api-security.owasp.org/editions/2023/en/0xa9-improper-inventory-management/)

## What it is

The organization does not have a complete, up-to-date inventory of its APIs and hosts. This leads to:

- **Old API versions** that are still running without patches or with weaker security (for example, `/api/v1/` still works after `/api/v3/` was released)
- **Shadow or undocumented endpoints** that nobody tracks
- **Non-production environments** (dev, staging, beta) exposed to the internet with weaker controls or production data
- **Exposed API documentation** that reveals internal endpoints

## How to test

1. **List hosts and subdomains** in scope: `api.`, `api-dev.`, `staging.`, `beta.`, `internal.`, `mobile-api.`, and so on. Use only the scope you were authorized to test.
2. **Look for API versions** in paths, headers, or host names:

   ```http
   GET /api/v1/users/me HTTP/1.1
   Host: api.example.test
   Authorization: Bearer <TOKEN>
   ```

   Compare `v1`, `v2`, `v3`, and dated versions such as `/2021-01-01/`.
3. **Find documentation:** `/swagger.json`, `/swagger-ui/`, `/openapi.json`, `/api-docs`, `/graphql` (introspection), and Postman collections.
4. **Discover endpoints from clients:** JavaScript bundles, mobile app traffic captured in Proxyman, and robots or sitemap files.
5. **Compare behavior across versions:** does the old version skip rate limiting, MFA, or authorization checks that the new one has?

## Vulnerable vs fixed behavior

Vulnerable: an old version still exposes data that the current version protects.

```http
GET /api/v1/users/7 HTTP/1.1

HTTP/1.1 200 OK
# v1 has no authorization check and returns another user's profile
```

```http
GET /api/v3/users/7 HTTP/1.1

HTTP/1.1 403 Forbidden
```

Fixed: old versions are retired or brought in line with current controls.

```http
HTTP/1.1 410 Gone

{"error": "API v1 has been retired. Use /api/v3/."}
```

## Remediation

- Keep an inventory of all API hosts, versions, environments, and who owns them, and document what data each one handles.
- Document every API, including authentication, errors, redirects, rate limiting, and data sensitivity.
- Retire old versions on a schedule, or apply the same security controls to them.
- Restrict non-production environments (network access, authentication) and do not use real production data there.
- Protect API documentation so it is not publicly exposed unless intended.
