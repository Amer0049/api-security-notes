# API4:2023 - Unrestricted Resource Consumption

Reference: [OWASP API4:2023](https://api-security.owasp.org/editions/2023/en/0xa4-unrestricted-resource-consumption/)

## What it is

The API does not limit how much CPU, memory, storage, bandwidth, or paid third-party usage (SMS, email, payments) a client can use. This can lead to denial of service or higher operating costs.

Typical causes: no rate limits, no maximum page size, no upload size limit, expensive queries (deep GraphQL queries or batching), and unlimited calls to paid services.

> Testing note: load or resource tests can disrupt a service. Only run them against local labs, or with explicit written permission and agreed limits.

## How to test

1. **Rate limiting:** send a moderate number of repeated requests with Burp Intruder and watch for `429` responses or `RateLimit-*` / `X-RateLimit-*` headers.
2. **Pagination abuse:** raise the page size and see whether there is a server-side maximum:

   ```http
   GET /api/v1/products?page=1&limit=100000 HTTP/1.1
   Host: api.example.test
   ```

3. **Upload limits:** check the maximum file size and type accepted.
4. **Expensive operations:** look for endpoints that generate reports, export data, resize images, or run searches with wildcards.
5. **GraphQL:** check for introspection, query depth or complexity limits, and batching (many operations in one request).
6. **Paid resources:** check whether OTP-by-SMS, email sending, or payment verification can be triggered repeatedly.

## Vulnerable vs fixed behavior

Vulnerable:

```http
GET /api/v1/products?limit=100000 HTTP/1.1

HTTP/1.1 200 OK
# Returns 100,000 records in one response
```

Fixed:

```http
HTTP/1.1 400 Bad Request

{"error": "limit must be between 1 and 100"}
```

## Remediation

- Rate-limit by user, IP, API key, or token, and return `429` with `Retry-After`.
- Cap page sizes, request body sizes, file upload sizes, and timeouts.
- Limit GraphQL query depth, complexity, and batching.
- Set quotas and spending alerts for third-party services that cost money.
- Use caching and a gateway or WAF for traffic shaping.
