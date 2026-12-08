# API3:2023 - Broken Object Property Level Authorization

Reference: [OWASP API3:2023](https://api-security.owasp.org/editions/2023/en/0xa3-broken-object-property-level-authorization/)

## What it is

This category combines two older issues from the 2019 list:

- **Excessive data exposure:** the API returns more properties than the user should see (for example, `password_hash`, `ssn`, or `is_admin`), and the client just hides them.
- **Mass assignment:** the API lets the client set properties it shouldn't be able to change (for example, `role`, `is_verified`, `balance`, or `owner_id`).

The user can access the object, but not every property of it.

## How to test

1. **Inspect responses closely.** In Burp or Proxyman, look at the raw JSON for fields the UI never shows:

   ```http
   GET /api/v1/users/me HTTP/1.1
   Host: api.example.test
   Authorization: Bearer <TOKEN>
   ```

2. **Compare roles.** Request the same object as a normal user and as an admin. Note which fields should be admin-only.
3. **Mass assignment:** capture an update request and add extra properties. Guess the names from response fields or API docs.

   ```http
   PATCH /api/v1/users/me HTTP/1.1
   Host: api.example.test
   Authorization: Bearer <TOKEN>
   Content-Type: application/json

   {"display_name": "Test", "role": "admin", "is_verified": true}
   ```

4. **Check the result** by fetching the object again, or check whether the new privileges work.
5. Try nested objects and arrays, and different content types (`application/json` vs form-encoded).

## Vulnerable vs fixed behavior

Vulnerable: the response leaks sensitive fields, and the update accepts `role`.

```http
HTTP/1.1 200 OK

{"id": 7, "display_name": "Test", "email": "test@example.test",
 "role": "admin", "password_hash": "<hash>", "internal_notes": "..."}
```

Fixed: the response returns only allowed properties, and unknown or protected properties are ignored or rejected.

```http
HTTP/1.1 200 OK

{"id": 7, "display_name": "Test", "email": "test@example.test"}
```

```http
HTTP/1.1 400 Bad Request

{"error": "Unknown or read-only property: role"}
```

## Remediation

- Return only the properties the caller needs. Use response DTOs or serializers with explicit allow-lists instead of serializing whole database models.
- Use allow-lists for writable properties on create and update. Never bind request bodies directly to internal models.
- Enforce read and write permissions per property when different roles see different data.
