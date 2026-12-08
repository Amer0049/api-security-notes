# API Security Notes

Personal study notes on **API security testing**. I put these together while learning web and API penetration testing. They cover the OWASP API Security Top 10 (2023), a testing checklist I follow, notes on the tools I use, and a template for future lab write-ups.

These are **study notes and a testing methodology**. They are not write-ups of completed labs or real engagements.

**Author:** Amer ([@Amer0049](https://github.com/Amer0049)) - TryHackMe: [Shadow](https://tryhackme.com/p/Shadow)

## Table of contents

- [OWASP API Security Top 10 (2023)](#owasp-api-security-top-10-2023)
- [Methodology](#methodology)
- [Tools notes](#tools-notes)
- [Templates](#templates)
- [Practice labs](#practice-labs)
- [Tools I use](#tools-i-use)
- [Disclaimer](#disclaimer)

## OWASP API Security Top 10 (2023)

One file per category: what it is, how to test it, vulnerable vs fixed behavior, and remediation.

| # | Category | Notes |
|---|----------|-------|
| API1 | Broken Object Level Authorization (BOLA) | [api1-broken-object-level-authorization.md](owasp-api-top10-2023/api1-broken-object-level-authorization.md) |
| API2 | Broken Authentication | [api2-broken-authentication.md](owasp-api-top10-2023/api2-broken-authentication.md) |
| API3 | Broken Object Property Level Authorization | [api3-broken-object-property-level-authorization.md](owasp-api-top10-2023/api3-broken-object-property-level-authorization.md) |
| API4 | Unrestricted Resource Consumption | [api4-unrestricted-resource-consumption.md](owasp-api-top10-2023/api4-unrestricted-resource-consumption.md) |
| API5 | Broken Function Level Authorization (BFLA) | [api5-broken-function-level-authorization.md](owasp-api-top10-2023/api5-broken-function-level-authorization.md) |
| API6 | Unrestricted Access to Sensitive Business Flows | [api6-unrestricted-access-to-sensitive-business-flows.md](owasp-api-top10-2023/api6-unrestricted-access-to-sensitive-business-flows.md) |
| API7 | Server Side Request Forgery (SSRF) | [api7-server-side-request-forgery.md](owasp-api-top10-2023/api7-server-side-request-forgery.md) |
| API8 | Security Misconfiguration | [api8-security-misconfiguration.md](owasp-api-top10-2023/api8-security-misconfiguration.md) |
| API9 | Improper Inventory Management | [api9-improper-inventory-management.md](owasp-api-top10-2023/api9-improper-inventory-management.md) |
| API10 | Unsafe Consumption of APIs | [api10-unsafe-consumption-of-apis.md](owasp-api-top10-2023/api10-unsafe-consumption-of-apis.md) |

Source: [OWASP API Security Project - Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)

## Methodology

- [API testing checklist](methodology/api-testing-checklist.md): recon, authentication and session handling, authorization, input validation, rate limiting, business logic, and reporting.

## Tools notes

- [Burp Suite tips](tools/burp-suite-tips.md)
- [Proxyman tips](tools/proxyman-tips.md), including proxying mobile and iOS traffic and the certificate steps

## Templates

- [Finding write-up template](templates/finding-writeup-template.md) for future lab write-ups.

## Practice labs

Legal, intentionally vulnerable targets to practice on:

- [PortSwigger Web Security Academy - API testing](https://portswigger.net/web-security/api-testing)
- [OWASP crAPI (Completely Ridiculous API)](https://github.com/OWASP/crAPI)
- [OWASP vAPI](https://github.com/roottusk/vapi)
- [VAmPI (Vulnerable API)](https://github.com/erev0s/VAmPI)

## Tools I use

- **Kali Linux** as the main testing environment
- **Burp Suite** as the intercepting proxy, for Repeater, Intruder, and extensions
- **Proxyman**, on desktop and on my phone, for inspecting mobile app API traffic
- I also play CTFs and am working toward the CRTP (Certified Red Team Professional) certification.

## Disclaimer

These notes are for **authorized security testing and legal practice labs only**. Only test systems you own or have explicit written permission to test. Testing systems without authorization may be illegal. The author is not responsible for misuse of this material.
