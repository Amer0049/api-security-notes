# API10:2023 - Unsafe Consumption of APIs

Reference: [OWASP API10:2023](https://api-security.owasp.org/editions/2023/en/0xaa-unsafe-consumption-of-apis/)

## What it is

Developers often **trust data from third-party APIs more than user input**. If the application consumes an external API (payments, geolocation, weather, social login, partner services) without validating, sanitizing, or securing that data and connection, a compromised or malicious third party can attack the application. Examples: injection through third-party data, following redirects to untrusted locations, or sending sensitive data over unencrypted connections.

Here the API is the **client**, and the weakness is in how it trusts what it receives.

## How to test

This category is often easier to review in **code and design** than to test from outside. From a black-box view, look for signs:

1. **Identify integrations:** features that depend on external services, such as address lookup, currency conversion, social login, or payment status.
2. **Check transport security:** is every third-party call made over TLS with certificate validation? Look for `http://` URLs in configs, mobile apps, or responses.
3. **Check redirects:** does the application follow redirects from third parties to other hosts?
4. **Check timeouts and resource limits** on third-party calls, to avoid hanging requests.
5. **Look for reflected third-party data** in responses that is not encoded or validated, which could lead to injection (SQL, NoSQL, XSS in web views).
6. **In a lab with source code**, review how third-party responses are parsed, validated, and stored.

Example of where third-party data flows into the application:

```http
GET /api/v1/address/lookup?postal_code=12345 HTTP/1.1
Host: api.example.test
Authorization: Bearer <TOKEN>
```

The API calls an external address service and passes its response back, or stores it in the database.

## Vulnerable vs fixed behavior

Vulnerable: the application stores and displays third-party data without validation.

```text
external_api_response = requests.get(partner_url, verify=False).json()
db.save(external_api_response["address"])   # stored without validation
```

Fixed: the application validates TLS, limits redirects and timeouts, and validates data against a schema.

```text
external_api_response = requests.get(partner_url, timeout=5, allow_redirects=False).json()
address = AddressSchema.validate(external_api_response["address"])
db.save(address)
```

## Remediation

- Assess the security posture of third-party providers.
- Use TLS for all interactions and validate certificates.
- Validate and sanitize all data received from third parties against a strict schema.
- Maintain an allow-list of trusted locations and do not blindly follow redirects.
- Set timeouts and limit the resources used when processing third-party responses.
