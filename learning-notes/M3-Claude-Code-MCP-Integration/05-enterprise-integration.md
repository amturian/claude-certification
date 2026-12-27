# Enterprise Integration

Original study summary; technical details pending independent verification.

| Identity | Typical mechanism | Boundary |
|---|---|---|
| User accessing remote SaaS | OAuth delegated authorization | User scopes and resource authorization |
| Service accessing remote API | Scoped service credential | Service identity and least privilege |
| Local subprocess | OS/filesystem controls | Local process permissions; downstream services may still need credentials |

OAuth client registration is provider configuration, not necessarily a separate auth service. Authorization code flow: user authorizes → registered redirect receives code → client exchanges code for access token → protected requests carry bearer token. Refresh token, if issued, is used at token endpoint. OAuth is authorization; OIDC adds identity. Match callback to registered URI, not request origin. Separate environment registrations where policy requires; verify before deployment, not necessarily recreate each release.

## Secrets lifecycle

Reference environment variables in configuration; inject runtime secrets from secure storage. Shared/audited credentials benefit from managed secret stores. Environment variables are not intrinsically secure. Revoke/rotate exposed credentials, investigate access and repository history, update consumers. Removing text alone is insufficient. Least privilege, environment isolation, access monitoring. Keep credentials server-side, never embed them in client apps.

## Enterprise controls

| Requirement | Mechanism |
|---|---|
| Central governance | Managed configuration and policy |
| Prevent prohibited operations | Enforced permission rules, pre-execution hooks, OS/sandbox controls |
| Audit completed operations | PostToolUse hook for covered events; redact sensitive fields, protect logs, cover failures separately |
| Residency | Verify regional platform processing, storage and downstream transfers; endpoint alone insufficient |

## Modernization

Explore → plan → human approval → implement within approved scope → verify. Assess blast radius, audit evidence and phase ownership before changes. Use CLAUDE.md for target conventions; use actual enforcement for protected paths. A plan is not authorization.

References: https://code.claude.com/docs/en/mcp ; https://code.claude.com/docs/en/permissions ; https://code.claude.com/docs/en/hooks
