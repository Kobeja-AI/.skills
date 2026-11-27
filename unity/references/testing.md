# Unity testing and validation

## Select the right layer
Use the installed Unity Test Framework or established project test infrastructure. Edit Mode tests suit pure C# rules and editor-specific logic; Play Mode tests exercise engine lifecycle, scenes, coroutines, physics and runtime integration. Platform builds and device tests cover AOT, native plugins, permissions and hardware-dependent behavior. Choose based on the behavior under test, not arbitrary coverage targets.

Prefer ordinary NUnit tests for synchronous logic, UnityTest or the installed framework's supported asynchronous mechanisms when frame progression is necessary. Avoid arbitrary sleeps; wait for explicit conditions with bounded timeouts. Create minimal fixtures, clean up GameObjects/assets/subscriptions and restore altered static/global settings. Use isolated test services and data, never live production resources without authorization. Reproduce lifecycle bugs with tests that exercise the relevant transitions.

## Editor execution
Use repository scripts/CI commands first. Read ProjectSettings/ProjectVersion.txt and locate the matching licensed Editor and platform modules. Avoid opening the same project concurrently in multiple Editors. Use an isolated workspace when necessary; account for import time and disk space. In WSL, confirm Windows executable interoperability and convert paths to the format expected by the actual Editor.

Illustrative commands for supported Unity Test Framework versions (adapt to installed version and environment):

```bash
"$UNITY_EDITOR" -batchmode -projectPath "$PROJECT_PATH" -runTests -testPlatform EditMode -testResults "$RESULT_DIR/editmode.xml" -logFile "$RESULT_DIR/editmode.log"
"$UNITY_EDITOR" -batchmode -projectPath "$PROJECT_PATH" -runTests -testPlatform PlayMode -testResults "$RESULT_DIR/playmode.xml" -logFile "$RESULT_DIR/playmode.log"
```

Create the results directory first, use absolute paths compatible with the Editor, and keep logs outside tracked source. Consult installed package documentation for test flags and platform names. Do not add -quit blindly to test-runner commands because it can terminate tests prematurely in some configurations. Do not add -nographics if the tested behavior needs graphics. Use project-specific build entry points for player builds; do not invent executeMethod names.

## Evidence and gates
Inspect process status, Editor logs, compilation/import errors and test XML. Check that results are fresh, the intended tests were discovered and failures/skips are understood. A zero exit code, no tests discovered or stale XML alone is not proof of success. Inspect relevant serialized asset references and build artifacts where the task changes them.

Standalone dotnet compilation/static analysis is useful partial evidence but cannot establish Unity compilation, player compatibility or serialized asset integrity. If the Editor cannot run, perform safe static checks and identify precisely which checks remain unverified. Follow repository policy for mandatory gates and commit authorization.

Report each relevant check with command or test scope, result, counts when available and blockers. Distinguish existing failures from introduced failures only with evidence. Consult the installed package documentation for exact runner behavior.
