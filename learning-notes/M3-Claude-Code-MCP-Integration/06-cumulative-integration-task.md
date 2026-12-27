# Cumulative Integration Task — transferable lessons

Original synthetic examples, not course questions or answer keys.

## Diagnose and repair

1. Unsafe default permission behavior: identify the specific mode, choose one consistent with risk and retain valid restrictions.
2. Machine-specific script path: use project-root or plugin-root variable according to ownership; distribute the script and dependencies.
3. Inline credential: revoke/rotate on exposure and use supported environment expansion syntax.

Illustrative configuration fragments:
```json
{"permissions":{"defaultMode":"acceptEdits","deny":["Read(./private.env)"]}}
```
This is not a complete security boundary. Reading and writing are different operations; shell and other routes require appropriate controls. Verify rule syntax and scope.

```bash
$CLAUDE_PROJECT_DIR/scripts/check.sh
${CLAUDE_PLUGIN_ROOT}/scripts/check.sh
```

```json
{"mcpServers":{"example":{"type":"http","url":"https://example.invalid/mcp","headers":{"Authorization":"Bearer ${EXAMPLE_TOKEN}"}}}}
```

Do not confuse JavaScript env access with JSON configuration interpolation. A literal env.EXAMPLE_TOKEN does not resolve a credential. Validate the final artifact against original requirements, not the intended fix in your head. Preserve unrelated controls. Test on a clean authorized environment; no production access required.

Assessment pattern: Location → Violation → Consequence → Fix → Verify. Separate diagnosis from successful assembly.
