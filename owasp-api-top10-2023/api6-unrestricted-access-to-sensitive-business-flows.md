# API6:2023 - Unrestricted Access to Sensitive Business Flows

Reference: [OWASP API6:2023](https://api-security.owasp.org/editions/2023/en/0xa6-unrestricted-access-to-sensitive-business-flows/)

## What it is

An API exposes a business flow (buying a product, posting a comment, creating an account, booking a slot, referring a friend) **without protection against automated abuse**. The requests may be technically valid and properly authorized. The problem is that automation is used at scale to harm the business: scalping limited stock, spam, fake accounts, or referral fraud.

This is about business logic and automation, not a classic technical bug.

## How to test

1. **Identify sensitive flows:** checkout, reservations, coupon or promo redemption, referral rewards, comments and reviews, account signup, and password reset emails.
2. **Understand the flow end to end** by walking through it manually in Burp or Proxyman and listing every request.
3. **Check for anti-automation:** CAPTCHA, device fingerprinting, per-user or per-device limits, and bot detection.
4. **Replay the flow** a few times in a lab to see whether the same account or session can repeat it without limits:

   ```http
   POST /api/v1/promo/redeem HTTP/1.1
   Host: api.example.test
   Authorization: Bearer <TOKEN>
   Content-Type: application/json

   {"code": "WELCOME10"}
   ```

5. **Look for client-side-only checks**, such as a limit enforced only in the mobile app or JavaScript.
6. **Race conditions:** send the same request several times at nearly the same time (for example, with Burp Repeater's parallel-request feature) to see whether a one-time action can be done more than once. Only do this in a lab.

## Vulnerable vs fixed behavior

Vulnerable: a single-use promo code can be redeemed repeatedly.

```http
HTTP/1.1 200 OK

{"message": "Promo applied", "discount": 10}
```

Fixed: the server records redemptions per user and rejects repeats or automation.

```http
HTTP/1.1 409 Conflict

{"error": "Promo code already redeemed"}
```

## Remediation

- Identify the business flows that are attractive to automate and do a risk assessment on each one.
- Add anti-automation controls: rate limits per user or device, CAPTCHA for risky actions, bot detection, and anomaly monitoring.
- Enforce one-time actions on the server with atomic operations or database constraints to prevent race conditions.
- Block known sources of abuse (for example, disposable email providers or proxy and Tor exit nodes) where appropriate.
