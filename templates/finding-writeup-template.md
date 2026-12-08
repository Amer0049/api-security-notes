# Finding Write-up Template

A reusable template for documenting findings from authorized tests and lab write-ups. Replace the placeholders in `<angle brackets>`.

---

## Title

`<Short, specific title, e.g. "BOLA in GET /api/v1/orders/{id} allows viewing other users' orders">`

## Summary

| Field | Value |
|-------|-------|
| Target / lab | `<Lab or application name>` |
| Date | `<YYYY-MM-DD>` |
| Category | `<e.g. API1:2023 Broken Object Level Authorization>` |
| Severity | `<Critical / High / Medium / Low / Informational>` (CVSS: `<score and vector, optional>`) |
| Affected endpoint | `<METHOD> <path>` |
| Role used | `<e.g. authenticated regular user>` |

`<Two or three sentences describing the issue and why it matters.>`

## Background

`<Brief context about the feature or endpoint being tested.>`

## Steps to reproduce

1. `<Step 1, e.g. Log in as User A.>`
2. `<Step 2, e.g. Capture the request to GET /api/v1/orders/1041.>`
3. `<Step 3, e.g. Change the order ID to 1042, which belongs to User B.>`
4. `<Step 4, e.g. Send the request and observe the response.>`

## Proof of concept

Request:

```http
<METHOD> <path> HTTP/1.1
Host: <host>
Authorization: Bearer <REDACTED>
Content-Type: application/json

<request body>
```

Response:

```http
HTTP/1.1 <status>
Content-Type: application/json

<response body with sensitive data redacted>
```

Screenshots: `<link or path to screenshots, with tokens and personal data redacted>`

## Impact

`<What an attacker could do and the business impact: data exposure, account takeover, financial loss, etc.>`

## Remediation

- `<Specific fix 1>`
- `<Specific fix 2>`

## References

- `<OWASP, PortSwigger, or vendor documentation links>`

## Lessons learned

`<Key takeaways and what to check next time.>`
