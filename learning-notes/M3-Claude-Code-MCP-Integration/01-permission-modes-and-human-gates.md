# Permission Modes & Human Gates

Draft: first course tab supplied; remaining modes summarized from prior tutoring, verify against official permissions documentation.

| Mode | Baseline behavior |
|---|---|
| default | Routine reads; asks for permission-gated actions |
| acceptEdits | Automatically accepts routine edits; not all shell commands |
| plan | Read-only exploration and planning before implementation |
| auto | Automated safety evaluation for actions, subject to availability |
| dontAsk | Denies actions that would otherwise require approval |
| bypassPermissions | Skips most permission checks; use only appropriately isolated environments |

Permission mode sets the baseline; permission rules refine specific operations; sandboxing constrains access. Choose least authority sufficient for task. Consider unfamiliar code, reversibility and human gates before risky changes. No-prompt modes have very different security implications.

Lab candidate: compare default, plan and acceptEdits with harmless files. For a tutor, acceptEdits alone is too broad if only private progress may be modified; validate additional rules and coverage before relying on them.

Reference: https://code.claude.com/docs/en/permissions
