# Exam competency map

Source: [Official CCDV-F Exam Guide v1.1, section 5](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf), effective Dec 7 2026, checked Dec 28 2026. Local IDs follow objective ordering, not official IDs. Labels are shortened paraphrases. Coverage estimates are based on supplied M3 material, not proof of mastery or percentages of exam items.

| ID | Objective focus | M3 coverage | Assessment or gap |
|---|---|---|---|
| 1.1 | Architecture/runtime | Partial | Compare managed vs self-hosted, decomposition; M2 cross-review |
| 1.2 | SDK agents/hooks | Partial | Select hook, correct config; SDK construction still needs practice |
| 1.3 | Agent pattern diagnosis | Partial | Isolated context and trace; loop/memory M2 |
| 2.1 | Messages mechanics | Partial | Caching and surface differences; M2 API review |
| 2.2 | Application boundary/surface | Partial | Contrast skill loading, data crossing, schema/session decisions |
| 2.3 | Configuration/SDLC | Substantial | Repair settings/plugin/MCP artifacts; pinning, prompt versioning, CI gaps |
| 2.4 | Integration resilience | Limited | OAuth mismatch is related but API error classes/stream/Files need M2/M4 |
| 3.1 | Claude Code operation | Substantial | Modes, hierarchy/precedence, sessions, CLI/headless/streaming, built-ins; several not fully taught |
| 3.2 | Customization/extensions | Substantial | Choose and author rule/hook/skill/subagent/plugin; portable distribution |
| 4.1 | Evaluation design | Not taught in M3 | M4; golden sets, calibrated judge, metrics |
| 4.2 | Failure diagnosis | Partial | Integration vs model evidence; config repair; broader traces M4 |
| 5.1 | Generation/options | Limited | Context costs; M1/M2 review |
| 5.2 | Model tier/release | Not taught in M3 | M1/M4 review; regression and version selection |
| 5.3 | Cost optimization | Partial | Layered cache by cadence; quantify cost/usage, rolling cache gaps |
| 6.1 | Long-session context | Partial | Durable context, subagents; M2 pruning/compaction |
| 6.2 | Prompt revision | Limited | Conventions and review; regression-driven revision M2/M4 |
| 6.3 | Structured output/parsing | Not taught in M3 | M2/M4 review |
| 6.4 | Grounding/citations | Partial | Retrieval vs full corpus; citations and not-found behavior need assessment |
| 7.1 | Injection defenses | Limited | Layered controls; adversarial content scenarios M4 |
| 7.2 | Deterministic guardrails | Substantial | Risk, hooks, least authority, managed settings; verify bypass routes |
| 7.3 | Credentials | Substantial | OAuth, rotation, env separation; Anthropic workspace/admin keys and proxy gaps |
| 8.1 | Tool design | Limited | Tool exposure, approval; M2 schema and errors |
| 8.2 | MCP development | Substantial | Primitives, transport, auth, config; implement/test server |
| 8.3 | Capability selection | Substantial | Built-in vs custom vs skill vs MCP; justify discovery and ownership |

## M3 assessment blueprint

Before testing, verify guide and current docs. Begin with 3.1, 3.2, 2.3, 7.2, 7.3, 8.2, 8.3; integrate relevant partial rows rather than inventing full coverage. Tasks: risk-based permissions and enforcement; durable context and extension choice; repair portable configuration; MCP primitive and scope/transport choice; OAuth and secret lifecycle; cache breakpoint placement; evidence-based review; runtime boundary comparisons. Follow with missing headless/precedence/CI/SDK topics after teaching. Test actual artifacts as well as concepts. Use fresh scenarios and delayed retrieval.

Record privately: objective ID, subskill, question provenance, date, unaided/assisted, confidence, L0–L5, correctness and next review. Public repo contains no individual scores. L0 unknown, L1 recognition, L2 recall, L3 application, L4 justified trade-offs/debugging, L5 delayed novel transfer. Do not assign a level to a whole objective from one narrow task.

Provisional module readiness: studied subskills independently applied, critical errors corrected on fresh tasks, explicit deferred topics and retention plan. Whole-exam target: large fresh timed mocks at 97% plus objective coverage and no recurring critical gaps. Domain weights are not module coverage.

## M4 coverage and assessment blueprint

Coverage is taught scope, not mastery. Local IDs retain existing ordering. Source: official guide section 5, checked Dec 28 2026; PDF text available, some screenshot pages unavailable. Technical answer keys require separate documentation checks.

| ID | M4 coverage | Fresh scenario / remaining gap |
|---|---|---|
| 1.1 | Substantial for decomposition | Parallel reasoning vs calls; runtime comparison remains M2/M3/M5 |
| 1.2 | Partial | Pre-action enforcement; SDK construction still needed |
| 1.3 | Partial | Worker failure and unnecessary fan-out; broader loop/memory review |
| 2.1 | Substantial reinforcement | Stream events, refusal, tools, cache, batch; other mechanics M2 |
| 2.2 | Partial | Untrusted data boundary; surface/session/schema choices need cross-review |
| 2.3 | Partial | Model pinning/regression; CI and prompt versioning still needed |
| 2.4 | Substantial | Error classification, retries, incomplete stream; Files ingestion M2 |
| 3.1 | Limited | Permissions reinforcement; CLI/session/headless gaps remain |
| 3.2 | Partial | Hook choice and coverage; packaging M3/M5 |
| 4.1 | Substantial | Grader, golden/holdout set, human calibration, metrics and release gate |
| 4.2 | Substantial | Trace and integration vs model root cause; broader hallucination/under-acting/context cases |
| 5.1 | Limited | Token ceilings; sampling/adaptive thinking/effort M1/M2 |
| 5.2 | Substantial | Tier routing and regression before model release |
| 5.3 | Substantial | Usage diagnosis, cache math/batch/budgets; layered/rolling placement practice |
| 6.1 | Partial | Isolation/context cost; pruning/compaction/session choices M2 |
| 6.2 | Partial | Eval-driven prompt fixes; examples and placement M2 |
| 6.3 | Limited | Defensive response handling supplemental; strict schemas/fallbacks M2 |
| 6.4 | Partial | Retrieval route and freshness; source citations/not-found need practice |
| 7.1 | Substantial | Indirect injection and layered defense; jailbreak/leakage scenarios |
| 7.2 | Substantial | Hook, deny, scoped identity, audit, alternate execution paths |
| 7.3 | Partial | External secrets/rotation; server proxy, workspace/admin keys, monitoring |
| 8.1 | Partial | Actionable tool error and approval boundary; schema/execution side M2 |
| 8.2 | Not taught | M3/M5 server integration |
| 8.3 | Limited | Tool vs subagent distinction; capability selection M3 |

Priority fresh scenarios: 4.1/4.2, 5.2/5.3, 7.1/7.2/7.3, 2.4, 2.1, 1.1/1.3 and 8.1. Label uncovered subskills rather than scoring them as taught. Use scenario MCQs with explicit selection count and no hints during assessment. Map each item to subskill and evidence; check official docs before grading. No mastery inferred from lesson completion. M3 provisional application validation does not close delayed-review or uncovered subskills.

## Evidence quality

Coverage labels describe teaching, not demonstrated competence. Prior narrow or easily eliminated MCQs are preliminary evidence. The revised assessment quality gate requires at least two distinct unaided discriminating application observations per subskill for provisional L3, with mechanism explanation or artifact/trace diagnosis where appropriate. Preserve untested and contrary evidence. Review failure-mode differentiation, representative eval design and technical security configuration where within the current Developer guide; older Architect material is a design comparator only.
