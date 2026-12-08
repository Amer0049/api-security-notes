# API5:2023 - Broken Function Level Authorization (BFLA)

Reference: [OWASP API5:2023](https://api-security.owasp.org/editions/2023/en/0xa5-broken-function-level-authorization/)

## What it is

The API does not check whether the caller is allowed to use a **function or action**, usually an administrative one. BOLA is about *which object* you can access. BFLA is about *which action* you can perform.

Examples: a regular user calling `DELETE /api/admin/users/7`, accessing `/api/v1/admin/reports`, or switching the HTTP method from `GET` to `PUT` on an endpoint meant for staff.

## How to test

1. **Get two accounts with different roles** (regular user and admin), or at least a regular user.
2. **Find privileged endpoints:** look in the admin UI's JavaScript, OpenAPI/Swagger files, mobile app binaries or traffic, and naming patterns such as `/admin/`, `/internal/`, `/manage/`, `/staff/`.
3. **Call admin endpoints with the regular user's token:**

   ```http
   GET /api/v1/admin/users HTTP/1.1
   Host: api.example.test
   Authorization: Bearer <REGULAR_USER_TOKEN>
   ```

4. **Change the HTTP method** on the same path:

   ```http
   POST /api/v1/users/7/role HTTP/1.1
   Host: api.example.test
   Authorization: Bearer <REGULAR_USER_TOKEN>
   Content-Type: application/json

   {"role": "admin"}
   ```

   Also try `PUT`, `PATCH`, and `DELETE`.
5. **Try path variations:** different API versions (`/v2/admin/...`), trailing slashes, case changes, and headers such as `X-Original-URL` or `X-Rewrite-URL` if a gateway is in use.
6. **GraphQL:** check whether mutations meant for admins can be run by regular users.

## Vulnerable vs fixed behavior

Vulnerable:

```http
HTTP/1.1 200 OK

[{"id": 1, "email": "admin@example.test", "role": "admin"}, ...]
```

Fixed:

```http
HTTP/1.1 403 Forbidden

{"error": "Forbidden"}
```

## Remediation

- **Deny by default.** Grant access to functions explicitly by role or permission.
- Enforce authorization on the server for every endpoint and method, including admin routes. Don't rely on hiding UI elements.
- Group admin functions behind a separate controller or gateway policy with consistent checks.
- Test role-based access automatically in CI for each endpoint and method.
