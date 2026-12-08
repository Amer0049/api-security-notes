# Prototype Pollution

## Overview

In JavaScript, objects inherit properties from a prototype, most commonly `Object.prototype`. Prototype pollution occurs when an application merges or assigns user-controlled data into an object in a way that lets the user modify the prototype itself, for example through keys such as `__proto__` or `constructor.prototype`. Properties added to the prototype are then inherited by many other objects in the application.

- **Client-side prototype pollution** can lead to DOM-based cross-site scripting if polluted properties reach dangerous sinks.
- **Server-side prototype pollution** (Node.js) can change application behavior, bypass security checks, cause denial of service, or, in some cases, lead to remote code execution.

## Why it matters

A single polluted property can affect code paths across the whole application. The impact depends on which properties are used by the application or its libraries (so-called "gadgets").

## How a tester checks (authorized lab)

1. **Review code for unsafe merges.** Look for recursive merge, clone, or extend functions and for dynamic property assignment using user-controlled keys (white-box review or source available in a lab).
2. **Client-side (black-box).** In a lab, use harmless marker properties in URL parameters, fragments, or JSON input and check in the browser console whether `Object.prototype` gains the marker.
3. **Server-side (black-box).** In a lab, look for observable changes in application behavior after sending JSON that includes prototype-related keys, such as changes in status codes or response content.
4. **Check dependencies.** Review libraries known to perform deep merges for vulnerable versions.

## Indicators

| Vulnerable implementation | Secure implementation |
|---------------------------|-----------------------|
| Deep merge copies keys such as `__proto__` and `constructor` | Dangerous keys blocked during merge operations |
| Plain objects used as lookup maps with user-controlled keys | `Map`, or objects created with `Object.create(null)`, used for key-value storage |
| Outdated libraries with known prototype pollution issues | Dependencies updated and monitored |
| User input assigned to nested object paths | Input validated against a strict schema before assignment |

## Remediation and secure design

- Use safe alternatives for key-value storage, such as `Map` or objects created without a prototype.
- Block prototype-related keys (`__proto__`, `constructor`, `prototype`) in merge and assignment logic.
- Freeze `Object.prototype` where compatible with the application and its dependencies.
- Validate input with strict schemas and avoid binding request data directly to objects.
- Keep JavaScript dependencies updated.

## References

- [PortSwigger Web Security Academy - Prototype pollution](https://portswigger.net/web-security/prototype-pollution)
- [OWASP Prototype Pollution Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Prototype_Pollution_Prevention_Cheat_Sheet.html)
