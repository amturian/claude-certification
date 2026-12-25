# Packaging Workflows

Draft; course-derived summary, incomplete runtime tabs.

Skill = on-demand procedure in SKILL.md, with precise matching description. Explicit invocation /skill-name; disable-model-invocation: true prevents automatic model invocation. Older .claude/commands format is legacy according to course. Plugin = versioned installable bundle of skills, hooks, agents, MCP configuration and manifest. Marketplace = catalog. Plugin commands use /plugin-name:command, so renaming plugin changes interface.

## Portability

Same Skill instructions do not imply identical runtime capabilities. Claude Code uses local environment; Messages API uses container; Agent SDK loading involves settingSources; Managed Agents uses managed sandbox and attaches Skills at agent definition. Course describes beta header managed-agents-2026-04-01 and server-side retention restrictions; verify current status and exact SDK/API loading requirements. Other runtime tabs were not supplied.

- Precise description for discovery; avoid local environment assumptions.
- Explicitly configure required Skills for custom subagents.
- Use $CLAUDE_PROJECT_DIR for project scripts and ${CLAUDE_PLUGIN_ROOT} for bundled plugin scripts.
- Bundle required assets or use shared project paths; document and validate environment requirements during setup; test clean installation.
- Include necessary guardrails explicitly; author's local protection does not automatically ship.

## Enterprise distribution

Managed marketplace allowlist restricts sources, does not register them. extraKnownMarketplaces registers marketplaces. Managed configuration takes precedence over user/project settings; verify exact settings and deployment semantics. Example marketplace add command: /plugin marketplace add <owner/repo>.

References: https://code.claude.com/docs/en/skills ; https://code.claude.com/docs/en/plugins ; https://code.claude.com/docs/en/plugin-marketplaces
