# Race Conditions

## Overview

A race condition occurs when the outcome of an operation depends on the timing or order of concurrent requests. In web applications, a common form is a **limit-overrun** or **time-of-check to time-of-use (TOCTOU)** issue: the application checks a condition (for example, whether a coupon has been used or whether a balance is sufficient) and then acts on it, and concurrent requests can pass the check before any of them updates the state.

Other variants involve multi-step processes where a request arrives while an object is in an intermediate, partially updated state.

## Why it matters

Race conditions can allow one-time actions to be performed multiple times, bypass limits, or cause inconsistent data. They commonly affect payments, gift cards, coupons, voting, rate limits, and account actions.

## How a tester checks (authorized lab)

> Concurrency tests can change data or affect availability. Use test accounts in a lab or with explicit written permission.

1. **Identify one-time or limited actions:** redeeming a code, applying a discount, withdrawing funds, submitting a vote, or confirming an email.
2. **Establish a baseline** by performing the action sequentially and noting the expected rejection of a repeat.
3. **Send concurrent requests** for the same action, ideally so they arrive at nearly the same time (for example, using a proxy feature that sends requests in parallel over a single connection).
4. **Compare results** with the baseline: did the action succeed more times than allowed?
5. **Review code** for non-atomic check-then-act logic and missing database constraints or locks.

## Indicators

| Vulnerable implementation | Secure implementation |
|---------------------------|-----------------------|
| Check and update performed as separate, non-atomic steps | Check and update performed atomically (for example, in one transaction) |
| No database constraint preventing duplicates | Unique constraints or conditional updates enforce single use |
| Concurrent requests succeed more than once | Only one concurrent request succeeds; others are rejected |
| Session or state updated in multiple steps without locking | Locking or serialization protects multi-step updates |

## Remediation and secure design

- Make check-and-update operations atomic using database transactions, row-level locks, or conditional updates.
- Add database constraints (such as unique constraints) to enforce single-use rules.
- Avoid storing sensitive state across multiple requests in a way that can be observed mid-update.
- Design endpoints to be idempotent where appropriate.
- Add automated concurrency tests for critical business flows.

## References

- [PortSwigger Web Security Academy - Race conditions](https://portswigger.net/web-security/race-conditions)
- [OWASP Business Logic Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Business_Logic_Security_Cheat_Sheet.html)
- [API6:2023 - Unrestricted Access to Sensitive Business Flows](../owasp-api-top10-2023/api6-unrestricted-access-to-sensitive-business-flows.md)
