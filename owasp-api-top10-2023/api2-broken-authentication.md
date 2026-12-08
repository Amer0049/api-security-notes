# API2:2023 - Broken Authentication

Reference: [OWASP API2:2023](https://api-security.owasp.org/editions/2023/en/0xa2-broken-authentication/)

## What it is

Weaknesses in how an API confirms identity. Examples include:

- No protection against credential stuffing or brute force on login
- Weak passwords allowed, or default credentials
- Tokens or API keys sent in the URL
- JWTs that are not validated properly (weak secret, `alg: none`, no expiry check)
- Missing re-authentication for sensitive actions (password or email change)
- Weak password reset or OTP flows (predictable tokens, no attempt limit)

## How to test

1. **Enumerate auth endpoints:** `/login`, `/signup`, `/refresh`, `/reset-password`, `/otp/verify`, `/mfa`, and mobile login flows.
2. **Rate limiting:** send several failed logins with Burp Intruder and check for lockout, throttling, or CAPTCHA.
3. **Token placement:** look for tokens in query strings, which end up in logs and `Referer` headers:

   ```http
   GET /api/v1/profile?access_token=<TOKEN> HTTP/1.1
   Host: api.example.test
   ```

4. **JWT checks:** decode the header and payload (they are only Base64URL-encoded) and check the `alg`, `exp`, and `aud` claims.
   - Change the payload (for example, `"role": "admin"`) and resend it without a valid signature.
   - Look at the `alg` header value and see whether the server accepts an unsigned or different algorithm.
   - Burp's **JWT Editor** extension helps inspect and re-sign tokens in a lab.
5. **Session lifecycle:** check whether logout or a password change invalidates tokens, and whether refresh tokens are rotated.
6. **Password reset and OTP:** check token entropy and expiry, whether the token is single-use, and whether OTP attempts are limited.
7. **Sensitive actions:** check whether changing the email, password, or MFA settings requires the current password or a second factor.

## Vulnerable vs fixed behavior

Vulnerable: the login endpoint has no throttling, and the server accepts a modified token.

```http
POST /api/v1/login HTTP/1.1
Host: api.example.test
Content-Type: application/json

{"username": "testuser", "password": "wrong-password-50"}

# Still 401, but no delay or lockout after many attempts
```

Fixed:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 60

{"error": "Too many login attempts. Try again later."}
```

## Remediation

- Rate-limit and monitor authentication endpoints, and use lockout or CAPTCHA where appropriate.
- Enforce strong password policies and check against breached-password lists. Offer MFA.
- Use proven standards (OAuth 2.0 / OpenID Connect) and well-maintained libraries.
- Validate JWTs fully: signature, algorithm allow-list, `exp`, `iss`, and `aud`. Use strong secrets or asymmetric keys.
- Send tokens only in headers, never in URLs.
- Require re-authentication for sensitive account changes. Make reset tokens and OTPs random, short-lived, and single-use.
