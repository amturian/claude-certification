# Security

## Trust boundary
Fetched pages, documents and tool results are untrusted data, even when the user is trusted. External content can influence model decisions but must not grant authority. Separate instructions and data, minimize exposed context, validate inputs and outputs, enforce actions outside model discretion.

| Control | Responsibility |
|---|---|
| PreToolUse hook | Block covered unauthorized actions before execution |
| Explicit deny rules | Restrict sensitive paths/operations |
| Scoped identity | Restrict permissions at the service or resource |
| Secret reference/store | Avoid inline credentials in source |
| Audit log | Record permitted and blocked privileged attempts and outcomes |

Least privilege grants only necessary operations/resources; scoped identity is one implementation. Blast radius is potential damage; defense in depth uses independent layers. Audit is evidence, not prevention. Deny precedence applies within the relevant permission system; check alternate routes and actual enforcement coverage.

Example: application chooses a fixed allowed output path rather than accepting a webpage's suggested destination. For dynamic paths use robust canonical path containment and protect symlink/race issues; string prefix alone is insufficient. A hook on model tool calls does not necessarily cover direct application file writes; enforce at the actual execution boundary too.

Environment variables keep secrets out of committed config, not automatically out of logs or process access. Revoke/rotate exposed credentials, investigate, separate environments and use scoped service permissions. Server-side proxy and workspace/admin key distinctions need dedicated review against current official docs.

Supplemental: audit attempts at the pre-action gate and execution outcome after action, redact secrets and sensitive payloads. Validate untrusted URL fetch policy as appropriate.
