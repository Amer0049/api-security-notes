# Insecure Deserialization

## Overview

Serialization converts an object into a format that can be stored or transmitted; deserialization converts it back into an object. Many languages have native serialization formats, such as Java serialization, PHP object serialization, Python `pickle`, and .NET `BinaryFormatter`. These formats can describe object types and trigger code during reconstruction.

Insecure deserialization occurs when an application deserializes **data that a user can control or tamper with**. Depending on the classes available to the application (often called "gadget chains"), this can change application logic or lead to remote code execution.

Deserialization of untrusted data is part of A08:2025 Software or Data Integrity Failures in the OWASP Top 10:2025.

## Why it matters

Insecure deserialization has historically led to critical vulnerabilities in widely used frameworks and products, because exploitation can happen before any application logic runs.

## How a tester checks (authorized lab)

1. **Find serialized data** in cookies, hidden form fields, request parameters, message queues, and caches. Native formats often have recognizable encodings or headers (for example, Base64-encoded Java serialized objects).
2. **Identify the format and technology** from headers, error messages, and technology fingerprints.
3. **Review integrity protection.** Check whether serialized data is signed or authenticated, and whether the signature is verified before deserialization.
4. **Review code and dependencies.** Check which deserialization libraries and versions are used and whether type allow-lists are configured.
5. **Confirm only in a lab.** Use lab environments designed for this topic rather than testing against live systems.

## Indicators

| Vulnerable implementation | Secure implementation |
|---------------------------|-----------------------|
| Native serialized objects accepted from clients without integrity checks | Serialized data signed or encrypted, and verified before use |
| No restriction on which classes can be deserialized | Strict allow-list of permitted classes |
| Native binary formats used for data exchange with clients | Simple data-only formats such as JSON, validated against a schema |
| Outdated libraries with known deserialization issues | Dependencies updated and monitored |

## Remediation and secure design

- Do not deserialize untrusted data with native serialization formats.
- Use data-only formats such as JSON and validate them against a strict schema.
- If native serialization is unavoidable, sign or authenticate the data and verify integrity before deserializing.
- Restrict deserialized types with allow-lists and isolate deserialization in low-privilege environments.
- Log and monitor deserialization errors and exceptions.
- Keep frameworks and libraries updated.

## References

- [PortSwigger Web Security Academy - Insecure deserialization](https://portswigger.net/web-security/deserialization)
- [OWASP Deserialization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html)
- [OWASP Top 10:2025 - A08 Software or Data Integrity Failures](https://owasp.org/Top10/2025/A08_2025-Software_or_Data_Integrity_Failures/)
