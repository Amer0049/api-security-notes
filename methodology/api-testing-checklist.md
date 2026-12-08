# API Testing Checklist

A structured checklist for keeping API security tests consistent and thorough. Use it only on systems you own or are authorized to test, or in legal practice labs.

## 0. Before testing

- [ ] Confirm written authorization and scope (hosts, endpoints, environments, time window)
- [ ] Confirm rules of engagement: rate limits, destructive tests, data handling
- [ ] Prepare at least two test accounts per role (User A, User B, admin if available)
- [ ] Set the proxy (Burp Suite or Proxyman) and confirm HTTPS interception works
- [ ] Take notes as you go, using the [finding write-up template](../templates/finding-writeup-template.md)

## 1. Reconnaissance and endpoint discovery

- [ ] Identify API base URLs and versions (`/api/v1/`, `/api/v2/`, host names)
- [ ] Find documentation: OpenAPI/Swagger (`/swagger.json`, `/openapi.json`), Postman collections, GraphQL introspection
- [ ] Browse the web and mobile clients through the proxy to capture real requests
- [ ] Review JavaScript bundles and mobile app traffic for hidden endpoints
- [ ] Note content types (`application/json`, `application/xml`, form-encoded) and try switching between them
- [ ] Record every endpoint, method, parameters, and auth requirement in a table

## 2. Authentication and session handling

- [ ] Check for brute-force and credential-stuffing protection on login
- [ ] Check password policy and default credentials (lab only)
- [ ] Inspect tokens: where they are sent (header vs URL), format (JWT or opaque)
- [ ] For JWTs: check `alg`, signature validation, `exp`, `iss`, `aud`, and sensitive data in the payload
- [ ] Check logout, token expiry, and refresh token rotation
- [ ] Check password reset and OTP flows: randomness, expiry, single use, attempt limits
- [ ] Check MFA: can it be skipped or bypassed by calling a later step directly?
- [ ] Check whether sensitive account changes require re-authentication

Related: [API2 - Broken Authentication](../owasp-api-top10-2023/api2-broken-authentication.md)

## 3. Authorization

- [ ] **Object level (BOLA):** swap object IDs between User A and User B for every method
- [ ] **Function level (BFLA):** call admin or privileged endpoints with a regular user token
- [ ] **Property level:** look for excessive data in responses and mass assignment in requests
- [ ] Try HTTP method changes (`GET` to `POST`, `PUT`, `DELETE`)
- [ ] Try older API versions of the same endpoint
- [ ] Check GraphQL queries and mutations for per-object and per-field authorization

Related: [API1](../owasp-api-top10-2023/api1-broken-object-level-authorization.md), [API3](../owasp-api-top10-2023/api3-broken-object-property-level-authorization.md), [API5](../owasp-api-top10-2023/api5-broken-function-level-authorization.md)

## 4. Input validation and injection

- [ ] Send unexpected types (strings instead of numbers, arrays, objects, `null`)
- [ ] Test for SQL, NoSQL, and command injection in parameters that reach queries
- [ ] Test for XSS in fields that are later displayed in a web or mobile view
- [ ] Check file upload endpoints: type, size, name, and storage location
- [ ] Check URL parameters that the server fetches (SSRF)
- [ ] Check error responses for stack traces or internal details

Related: [API7 - SSRF](../owasp-api-top10-2023/api7-server-side-request-forgery.md), [API8 - Security Misconfiguration](../owasp-api-top10-2023/api8-security-misconfiguration.md)

## 5. Rate limiting and resource consumption

- [ ] Check for rate limits on login, OTP, password reset, and other sensitive endpoints
- [ ] Check maximum page size and pagination limits
- [ ] Check request body and file upload size limits
- [ ] Check GraphQL depth, complexity, and batching limits
- [ ] Check whether paid actions (SMS, email) can be triggered repeatedly

Related: [API4 - Unrestricted Resource Consumption](../owasp-api-top10-2023/api4-unrestricted-resource-consumption.md)

## 6. Business logic

- [ ] Map the full flow (for example, cart, then coupon, then payment, then confirmation)
- [ ] Try skipping steps or calling steps out of order
- [ ] Try negative values, zero, or very large numbers for quantity, price, or amount
- [ ] Try reusing one-time actions (coupons, referrals, refunds)
- [ ] Test race conditions on one-time actions (lab only)
- [ ] Check for anti-automation on sensitive flows

Related: [API6 - Sensitive Business Flows](../owasp-api-top10-2023/api6-unrestricted-access-to-sensitive-business-flows.md)

## 7. Configuration and inventory

- [ ] Review security headers, CORS, TLS, and enabled HTTP methods
- [ ] Look for exposed docs, debug endpoints, and management consoles
- [ ] Look for old API versions and non-production environments in scope

Related: [API9 - Improper Inventory Management](../owasp-api-top10-2023/api9-improper-inventory-management.md)

## 8. Reporting

- [ ] One finding per issue, with a clear title
- [ ] Include the affected endpoint, method, and role used
- [ ] Include steps to reproduce and the exact request and response (redact tokens and personal data)
- [ ] Explain the impact in business terms
- [ ] Give a severity rating (for example, using CVSS) and a specific remediation
- [ ] Proofread and remove any sensitive data before sharing
