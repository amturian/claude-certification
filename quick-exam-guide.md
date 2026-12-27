# Quick exam guide

Source: [Official CCDV-F guide v1.1](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf), effective Dec 7 2026, checked Dec 27 2026. Recheck before assessment/scheduling.

70 items (60 scored, 10 unidentified unscored); 120 minutes (~103 seconds/item); scenario-based multiple choice, required response count stated. Passing scaled score 720 on 100–1000 scale, not a raw percentage. No prerequisite; hands-on work recommended. Personal practice target 97% on fresh timed mocks.

| Domain | Weight |
|---|---:|
| Agents and Workflows | 17% |
| Applications and Integration | 20% |
| Claude Code | 8% |
| Eval, Testing, and Debugging | 10% |
| Model Selection and Optimization | 12% |
| Prompt and Context Engineering | 15% |
| Security and Safety | 8% |
| Tools and MCP | 10% |

## Fast decision rules (M1–M3 study synthesis, not full blueprint)

- Fixed workflow vs agent: choose by execution uncertainty, error tolerance and controls.
- Messages: preserve assistant content; match tool IDs; group results; distinguish streaming block completion from message and stop reason.
- Optimize measured bottleneck: cache stable prefixes, batch offline work, compact context, reuse uploaded file bytes.
- Project-wide guidance → CLAUDE.md; scoped → rules; repeatable task → Skill; bundled distribution → plugin; deterministic event → hook; isolated investigation → subagent; reusable external capability → MCP.
- Security: least privilege, before-action checks, human approval, scoped credentials, environment separation, after-action audit.
- Debug: locate defect, trace effect, select root-cause fix, verify requirements and regression.
- Read response count; identify binding constraints; reject workarounds that leave root cause; mark uncertainty and revisit.

## Still to study or validate

Use [competency map](exam-competency-map.md) for all 24 objective groups. M4/M5 and technical verification pending; do not treat this quick guide as comprehensive. See [traps](exam-traps.md) and [strategy](exam-handy-strategy.md).
