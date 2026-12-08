# GraphQL Security

## Overview

GraphQL lets clients request exactly the data they need from a single endpoint, using queries (reads), mutations (writes), and subscriptions (real-time updates). That flexibility moves much of the query logic to the client, so the server has to enforce authorization, input validation, and resource limits for every field and resolver, not just every endpoint.

Common weaknesses include exposed schema introspection in production, missing authorization on individual fields or objects, and no limits on query depth, complexity, or batching.

## Why it matters

A single GraphQL endpoint can expose the equivalent of hundreds of REST endpoints. If authorization is only applied at the endpoint level, a user may reach sensitive fields through nested relationships. Unbounded queries can also exhaust server resources and cause denial of service.

## How a tester checks (authorized lab)

1. **Locate the endpoint.** Common paths are `/graphql`, `/api/graphql`, and `/v1/graphql`. Note which HTTP methods and content types it accepts.
2. **Check introspection.** Send a standard introspection query and see whether the full schema (types, fields, queries, and mutations) is returned to unauthenticated or low-privilege users.
3. **Review authorization per field and object.** With two test accounts of different roles, request the same objects and nested fields, and compare what each account receives.
4. **Review resource limits.** In a lab, send moderately nested or aliased queries and batched queries to see whether depth, complexity, or batching limits exist.
5. **Review error handling.** Check whether errors reveal stack traces, internal type names, or database details.

## Indicators

| Vulnerable implementation | Secure implementation |
|---------------------------|-----------------------|
| Introspection returns the full schema to anyone | Introspection is disabled in production or limited to trusted clients |
| Authorization enforced only at the endpoint | Authorization enforced in each resolver, per object and per field |
| No limit on depth, aliases, or batched operations | Query depth, complexity, and batch limits are configured |
| Verbose errors expose internal details | Generic errors returned to clients; details logged on the server |
| Suggestions reveal hidden field names ("Did you mean ...?") | Field suggestions disabled for untrusted clients |

## Remediation and secure design

- Disable introspection and field suggestions in production unless they are needed, or restrict them to authenticated developers.
- Enforce authorization in resolvers or in a dedicated authorization layer, per object and per field.
- Set limits on query depth, complexity, alias count, and batching, and apply timeouts.
- Use an allow-list of persisted (pre-approved) queries for known clients where practical.
- Validate and sanitize all arguments before they reach resolvers, databases, or downstream services.
- Return generic error messages and log details server-side.

## References

- [PortSwigger Web Security Academy - GraphQL API vulnerabilities](https://portswigger.net/web-security/graphql)
- [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html)
- [OWASP API4:2023 - Unrestricted Resource Consumption](../owasp-api-top10-2023/api4-unrestricted-resource-consumption.md)
