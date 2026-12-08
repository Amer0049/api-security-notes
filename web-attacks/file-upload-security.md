# File Upload Security

## Overview

Many applications let users upload files such as profile pictures, documents, or attachments. File upload functions are risky when the application does not strictly control **what** is uploaded, **where** it is stored, **how** it is named, and **how** it is later served or processed.

Weaknesses include relying only on client-supplied file extensions or `Content-Type` values, storing uploads in a web-accessible directory where they can be executed, allowing path characters in file names, and passing files to vulnerable processing libraries.

## Why it matters

Depending on the weakness, insecure uploads can lead to stored cross-site scripting (for example, through SVG or HTML files), overwriting of important files, denial of service through very large files, exposure of other users' files, or execution of server-side code.

## How a tester checks (authorized lab)

1. **Map upload features** and note accepted types, size limits, and where uploaded files can be retrieved.
2. **Review validation.** In a lab, check whether validation relies on the extension, the `Content-Type` header, or the actual file content, and whether it is enforced on the server.
3. **Review file names and paths.** Check whether file names are sanitized and whether the server generates its own names.
4. **Review storage and serving.** Check whether files are stored outside the web root or in object storage, and whether they are served with safe headers such as `Content-Disposition: attachment` and `X-Content-Type-Options: nosniff`.
5. **Check access control** on download endpoints for uploaded files.
6. **Check size limits** and malware scanning where applicable.

## Indicators

| Vulnerable implementation | Secure implementation |
|---------------------------|-----------------------|
| Validation based only on extension or client `Content-Type` | Server-side allow-list of types, verified by file content |
| Files stored under the web root with execution enabled | Files stored outside the web root or in dedicated object storage; execution disabled |
| Original file name used for storage | Server-generated random file names |
| Uploaded files served inline with their original type | Safe content types and `Content-Disposition: attachment` where appropriate |
| No size limit | Size limits enforced on the server and at the gateway |

## Remediation and secure design

- Allow-list permitted file types and verify the file content (for example, with file signatures), not just the extension or header.
- Generate file names on the server and reject path separators and traversal sequences.
- Store uploads outside the web root or in object storage, and disable script execution in the storage location.
- Serve user-uploaded content with `X-Content-Type-Options: nosniff` and, where appropriate, `Content-Disposition: attachment`.
- Enforce file size limits and scan uploads for malware where appropriate.
- Enforce authorization on file download endpoints.
- Keep file-processing libraries updated.

## References

- [PortSwigger Web Security Academy - File upload vulnerabilities](https://portswigger.net/web-security/file-upload)
- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [OWASP Path Traversal Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Path_Traversal_Prevention_Cheat_Sheet.html)
