# Burp Suite Tips for API Testing

Personal notes on using Burp Suite to test APIs. Menu names can differ slightly between Burp versions and editions (Community vs Professional).

## Proxy setup

- Burp listens on `127.0.0.1:8080` by default (**Proxy > Proxy settings**).
- Point the browser at Burp, ideally with a separate browser profile. The **built-in browser** (Proxy > Intercept > Open browser) is already configured.
- For HTTPS, install Burp's CA certificate: visit `http://burpsuite` in the proxied browser, download the certificate, and import it into the browser or OS trust store.
- Use **Target > Scope** to include only in-scope hosts, and filter proxy history to show only in-scope items.

## Useful tools for APIs

| Tool | Use in API testing |
|------|--------------------|
| Proxy (HTTP history) | See every request the client makes, including background API calls |
| Repeater | Manually edit and resend single requests (swap IDs, add properties, change methods) |
| Intruder | Automate repeated requests: ID enumeration, rate-limit checks, fuzzing parameters |
| Comparer | Diff two responses, for example User A's vs User B's data |
| Decoder | Decode Base64, URL encoding, JWTs |
| Sequencer | Analyze randomness of tokens (session IDs, reset tokens) |
| Organizer | Keep interesting requests and notes together |

## Repeater workflow for authorization testing

1. Log in as User A and User B in separate sessions.
2. Send a request from User A to Repeater (`Ctrl+R` / `Cmd+R`).
3. Replace the object ID with one owned by User B, or replace User A's token with User B's token.
4. Send and compare the status code and response body.
5. Repeat for `PUT`, `PATCH`, and `DELETE`.

Tip: duplicate the Repeater tab for each test case and rename tabs by test (for example, `BOLA - orders GET`).

## Working with JSON

- Use the **Pretty** view in the request and response tabs to read JSON.
- Change `Content-Type` and body format (JSON vs form-encoded) to see whether validation differs.
- Add extra JSON properties to test for mass assignment (`"role": "admin"`).

## Extensions (BApp Store)

- **Autorize:** replays requests with a low-privilege user's session to help detect authorization issues.
- **JWT Editor:** decode, modify, and re-sign JWTs for lab testing.
- **OpenAPI Parser / Swagger:** import an OpenAPI spec to list endpoints.

## Handy shortcuts

| Action | Shortcut (Windows/Linux) | Shortcut (macOS) |
|--------|--------------------------|------------------|
| Send to Repeater | `Ctrl+R` | `Cmd+R` |
| Send to Intruder | `Ctrl+I` | `Cmd+I` |
| Forward intercepted request | `Ctrl+F` | `Cmd+F` |
| URL-encode selection | `Ctrl+U` | `Cmd+U` |

## Good habits

- Keep a project file per target or lab so history is saved (Professional saves projects; Community keeps temporary projects).
- Redact tokens and personal data in screenshots before sharing notes.
- Don't run aggressive Intruder attacks against systems without explicit permission.
