# API1:2023 - Broken Object Level Authorization (BOLA)

Reference: [OWASP API1:2023](https://api-security.owasp.org/editions/2023/en/0xa1-broken-object-level-authorization/)

## What it is

An endpoint takes an object identifier (an order ID, user ID, document ID, and so on) and returns or modifies that object **without checking that the caller is allowed to access it**. The user is authenticated, but the server does not check ownership or permissions on the specific object. This is also called an Insecure Direct Object Reference (IDOR).

Examples: `/api/orders/1042`, `/api/users/7/profile`, `?account_id=`, IDs in JSON bodies, GraphQL arguments, and file names in download endpoints.

## How to test

1. **Create two test accounts** (User A and User B) with the same privilege level. Log in as each one in a separate browser profile, or keep the sessions in separate Burp tabs.
2. **Map the endpoints** that take an object ID: check proxy history, the mobile app traffic in Proxyman, JavaScript files, and OpenAPI specs.
3. **Collect IDs that belong to User B** (for example, from User B's own responses).
4. **Replay User A's request with User B's ID.** Use Burp Repeater, or edit the request on the phone with Proxyman's Breakpoint.

   ```http
   GET /api/v1/orders/5502 HTTP/1.1
   Host: api.example.test
   Authorization: Bearer <USER_A_TOKEN>
   ```

5. **Repeat for every method:** `GET`, `PUT`, `PATCH`, `DELETE`, and state-changing `POST`s such as canceling an order or sharing a file.
6. **Try ID variations:** sequential IDs (`5501`, `5503`), UUIDs leaked in other responses, encoded IDs (Base64, hashes), arrays of IDs (`{"ids":[5502,5503]}`), and IDs in headers or cookies.
7. **Compare responses:** status code, body size, and whether another user's data comes back.
8. Optionally, the Burp extension **Autorize** can replay requests with a second user's token automatically.

## Vulnerable vs fixed behavior

Vulnerable: User A receives User B's order.

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"order_id": 5502, "owner": "userB", "shipping_address": "123 Example St"}
```

Fixed: the server checks ownership and denies access.

```http
HTTP/1.1 403 Forbidden
Content-Type: application/json

{"error": "You are not authorized to access this resource"}
```

Some APIs return `404 Not Found` on purpose so they do not confirm that the object exists.

## Remediation

- Enforce authorization **on the server for every request** that takes an object ID. Check that the object belongs to, or is shared with, the authenticated user.
- Use a centralized authorization layer or policy (for example, in middleware) instead of scattered checks.
- Prefer unguessable IDs (UUIDv4) as defense in depth. They do not replace authorization checks.
- Add automated tests that try to access objects across users.
