# JWT and OAuth 2.0 / OpenID Connect Flaws

## Overview

JSON Web Tokens (JWTs) and the OAuth 2.0 and OpenID Connect (OIDC) protocols are widely used for API authentication and delegated authorization. JWTs are signed (and optionally encrypted) tokens that carry claims such as the subject, issuer, audience, and expiry. OAuth 2.0 issues access tokens to clients on behalf of a user; OIDC adds an identity layer with ID tokens.

Flaws usually come from **incomplete validation**: accepting tokens with weak or unexpected signing algorithms, skipping signature, expiry, issuer, or audience checks, or mishandling redirect URIs, the `state` parameter, and PKCE in OAuth flows.

## Why it matters

Authentication and authorization decisions often rely on these tokens. A token that can be forged, replayed, or redirected to an attacker can lead to account takeover or access to protected APIs.

## How a tester checks (authorized lab)

**JWT**

1. Decode the header and payload (they are Base64URL-encoded, not encrypted) and note the algorithm, key identifier (`kid`), and claims such as `exp`, `iss`, and `aud`.
2. Check whether sensitive data is stored in the payload.
3. In a lab, modify a claim and resend the token with its original signature to confirm the server verifies signatures.
4. Check whether the server accepts unexpected algorithms or keys referenced by header parameters (for example, `kid`, `jku`, or embedded keys).
5. Check token lifetime, revocation on logout, and whether refresh tokens are rotated.

**OAuth 2.0 / OIDC**

1. Map the flow in use (authorization code with PKCE, client credentials, and so on) and identify the authorization, token, and redirect endpoints.
2. Check whether `redirect_uri` is validated against an exact allow-list.
3. Check whether `state` (CSRF protection) and PKCE are used and validated.
4. Check whether authorization codes are single-use and short-lived, and whether tokens leak through URLs, logs, or the `Referer` header.

## Indicators

| Vulnerable implementation | Secure implementation |
|---------------------------|-----------------------|
| Server accepts unsigned tokens or an unexpected algorithm | Server enforces an allow-list of expected algorithms |
| Signature, `exp`, `iss`, or `aud` not validated | All standard claims and the signature are validated |
| Long-lived access tokens that remain valid after logout | Short-lived access tokens; revocation and refresh token rotation |
| `redirect_uri` matched loosely (prefix or wildcard) | `redirect_uri` matched exactly against a registered list |
| No `state` or PKCE | `state` and PKCE (S256) required and validated |

## Remediation and secure design

- Use mature, well-maintained JWT and OAuth/OIDC libraries and keep them updated.
- Validate the signature with the correct key, restrict accepted algorithms, and validate `exp`, `nbf`, `iss`, and `aud`.
- Do not trust header parameters such as `kid`, `jku`, or `x5u` without strict allow-listing.
- Keep access tokens short-lived, rotate refresh tokens, and support revocation.
- Use the authorization code flow with PKCE for public clients; avoid flows that expose tokens in URLs.
- Register exact redirect URIs and enforce `state` to prevent CSRF.
- Store tokens securely on the client and never place them in URLs.

## References

- [PortSwigger Web Security Academy - JWT attacks](https://portswigger.net/web-security/jwt)
- [PortSwigger Web Security Academy - OAuth 2.0 authentication vulnerabilities](https://portswigger.net/web-security/oauth)
- [OWASP JSON Web Token Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_Cheat_Sheet.html)
- [OWASP OAuth2 Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth2_Cheat_Sheet.html)
