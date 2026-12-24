# 06 – Agent Construction

Status: draft; technical review pending.

| Pattern | Decision |
|---|---|
| Workflow | Code controls predefined steps and branches. Inputs may vary. |
| Agent | Model determines the path dynamically based on intermediate findings. |
| Hybrid | Predefined workflow delegates an open-ended investigation. |

## Loop wiring

Register needed tools; scope system instructions to the task and actual tools; preserve complete assistant turns and resolve all client tool calls together; define human approval points; enforce termination independently of model decisions.

| HITL point | Purpose |
|---|---|
| Before irreversible write/delete/send | Prevent harmful action |
| After plan, before execution | Validate intended approach |
| Unexpected output | Escalate anomalies where automatic handling is insufficient |

Functional completion is not a hard limit. Enforce maximum iterations, time, token or cost budget as appropriate.

Implementation paths introduced in the course: Messages API custom harness, Claude Agent SDK, Claude Managed Agents. Select by control, operational responsibility and data/deployment constraints; verify current runtime capabilities.

Recall: Why can varied invoices still use a workflow? Where does approval belong for refunds? What if the model never reaches its intended completion condition?
