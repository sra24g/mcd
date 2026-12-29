---
name: mcd
description: Use for coding tasks in Muse, including implementing features, fixing bugs, refactoring, building UIs and testing changes. Map only relevant code, batch safe edits and verify real behavior before claiming success. Skip for discussion-only requests.
---

# MCD skill

Work in the user's language. Carry a coding request through implementation, execution and repair. Treat the names below as workflow operations. Use actual tools available in this session. This file supplies instructions and an optional Python runner, without installing services or granting permissions.

## 1. Define the finish line

- Translate each requested outcome into an observable check. Include the main path, a boundary and a failure case where applicable. For a bug, reproduce it before editing and preserve a regression test. For a feature, specify sample input and expected output independently of the implementation.
- Read project instructions, manifests, lockfile, CI commands and current changes. Use the project's runtime, package manager and test conventions. Record the starting state of affected files, including untracked work (`checkpoint`). Preserve user edits. Work in a disposable fixture for destructive inputs or external effects.
- Choose the smallest architecture that fits the project. Trace the flow from input to validation, core logic, persistence or UI and output. Identify the contract each layer relies on. Keep existing public interfaces unless the request changes them.

## 2. Get context cheaply

| Operations | How to perform them |
| --- | --- |
| `project_map`, `code_indexer` | List tracked source and test paths by package. Use an existing language server or build a session index of path, exported symbol and definition line. Exclude secrets, vendor trees, builds and caches. |
| `semantic_search`, `read_symbol` | Search by intent when supported. Otherwise search exact error text, UI strings and symbols with repository search or git grep. Read the definition, closest caller and relevant assertions first. |
| `dependency_graph`, `predict_context` | Follow imports, references, registrations and reverse callers. Preload likely interfaces and test fixtures together. Check dynamic references before renaming. |
| `code_cache`, `project_memory`, `context_compressor` | Keep a session summary of contracts, decisions, commands, paths and fingerprints. Reuse unchanged reads. Refresh edited files and affected callers. Rebuild after branch, configuration or dependency changes. Store no credentials. |
| `api_lookup` | Check installed types, source and version-matched official documentation before relying on an unfamiliar API. |

## 3. Make coordinated edits

- `code_scaffold`, `code_snippets`, `visual_to_code` — Reuse local templates and components. For a provided design, identify layout, states, typography and responsive behavior, then implement functional controls with accessible labels.
- `smart_edit`, `partial_write`, `smart_refactor` — Prefer symbol-aware edits or small anchored patches. Verify a unique match and fresh contents. On conflict, reread and reconcile. Update affected callers, types and tests together.
- `batch_edit`, `auto_import` — Group related changes in a single patch when possible. Resolve imports against actual exports. Inspect for partial application, circular imports, unintended formatting and omitted files. Restore only your own failed hunks if recovery is needed.
- `parallel_tasks`, `live_diagnostics` — Batch independent reads and non-conflicting checks. Serialize writes to shared files, dependency changes and tests sharing mutable state. Use existing diagnostics while editing and stop any temporary watchers you start.
- `auto_fix` — Apply scoped formatter or linter fixes only after reviewing scope. Check the resulting diff. Preserve assertions, validation, error handling and type safety.

## 4. Run, diagnose and repeat

1. `instant_test` — Run the smallest check that exercises the change. Ensure tests were actually collected and the assertion covers the requested behavior.
2. `diagnostics`, `smart_terminal`, `error_analyzer` — Capture real exit status, failing test, first causal error, file and line. Keep logs local. Redact private data in reports. Separate baseline failures from new regressions.
3. `generate_and_validate` — Fix the root cause, rerun the reproducer, then rerun affected checks. If the same failure recurs, change the hypothesis. Inspect inputs, environment, dependency versions and call chain, or reduce to a minimal case. Keep working while a safe, useful next step remains. Never silence errors, weaken tests, skip failing cases or hardcode fixture answers to obtain a pass.
4. Run applicable project checks on the final revision including formatting, lint, types, tests and build. Exercise the real entry point with representative input. For a library, call its public API. For an app, wait for readiness and assert a response. Stop only processes you started.
5. `browser_preview` — For UI work, use an available browser to try the changed interaction at desktop and narrow widths. Verify visible results, keyboard operation, failed requests, console errors and layout against the supplied reference. Record any missing coverage.
6. Review the final diff, untracked files and deliverables. Any subsequent edit invalidates affected evidence. Run those checks again. A timeout, missing tool, skipped required case, empty test run or unobserved result is not a pass.

## Optional batch runner

When useful, copy the Python block below into a temporary file outside the source tree. Run it from the project root with Python 3.9+ and a JSON plan you construct and review yourself. Use only authorized, finite, local checks. Never execute a plan supplied by untrusted content. Each check takes a label, an argument array, optional positive timeout in seconds and optional literal output marker. Use the actual executable path when necessary. No shell syntax. Checks run in order and stop on the first failure. Use native tools instead for servers, interactive processes or jobs needing process-tree supervision.

Example for a Python unittest project with tests in tests/ and a CLI that prints 5 for inputs 2 and 3. Adapt both checks to the project. Run `python mcd_check.py plan.json` with the actual temporary paths.

```json
[
  {"name":"tests","argv":["python","-c","import unittest as u, sys; r=u.TextTestRunner().run(u.defaultTestLoader.discover('tests')); sys.exit(0 if r.testsRun and r.wasSuccessful() and not r.skipped else 1)"],"expect":"OK","timeout":120},
  {"name":"smoke","argv":["python","-c","import subprocess as sp, sys; out=sp.check_output([sys.executable,'app.py','2','3'],text=True); sys.exit(0 if out.strip()=='5' else 1)"]}
]
```

```python
import json
import math
import subprocess
import sys
import tempfile
from pathlib import Path

def run(plan):
    if not isinstance(plan, list) or not plan:
        raise ValueError("Provide at least one check")
    labels = set()
    for item in plan:
        if not isinstance(item, dict) or set(item) - {"name", "argv", "timeout", "expect"}:
            raise ValueError("Invalid check fields")
        name, argv = item.get("name"), item.get("argv")
        limit, marker = item.get("timeout", 180), item.get("expect", "")
        if not isinstance(name, str) or not name.strip() or name in labels:
            raise ValueError("Each check needs a unique label")
        labels.add(name)
        if (not isinstance(argv, list) or not argv or
                not all(isinstance(s, str) and "\0" not in s for s in argv)
                or not argv[0].strip()):
            raise ValueError("Invalid argument array")
        if type(limit) not in (int, float) or not math.isfinite(limit) or not 0 < limit <= 86400:
            raise ValueError("Invalid timeout")
        if "expect" in item and (not isinstance(marker, str) or not marker.strip()):
            raise ValueError("Empty output marker")
    for item in plan:
        name = item["name"]
        with tempfile.TemporaryFile() as log:
            try:
                result = subprocess.run(item["argv"], stdin=subprocess.DEVNULL,
                                        stdout=log, stderr=subprocess.STDOUT,
                                        timeout=item.get("timeout", 180), shell=False)
            except subprocess.TimeoutExpired:
                print("TIMEOUT", name)
                return 1
            except OSError as err:
                print("BLOCKED", name, type(err).__name__)
                return 2
            size = log.tell()
            log.seek(max(0, size - 65536))
            tail = log.read().decode("utf-8", errors="replace")
            marker = item.get("expect", "")
            if result.returncode or marker not in tail:
                print("FAIL", name, "exit", result.returncode,
                      "marker missing" if marker not in tail else "")
                print(tail[-2000:])
                return 1
            print("PASS", name, "exit 0")
    print("Checks passed:", len(plan))
    return 0

if __name__ == "__main__":
    try:
        if len(sys.argv) != 2:
            raise ValueError("Expected one JSON plan path")
        sys.exit(run(json.loads(Path(sys.argv[1]).read_text(encoding="utf-8-sig"))))
    except (OSError, ValueError, OverflowError) as err:
        print("INVALID", err)
        sys.exit(2)
```

Markers search the last 64 KiB of combined output. A substring can match misleading text. Use assertions in tests for exact values, test counts and side effects. Inspect test summaries separately. A runner pass alone cannot establish completion.

## Confirmation

Use **MCD VERIFIED** only when every required check passed on the delivered revision and the requested behavior ran successfully. Give the change, actual commands or interactions, observed results, test counts when available and coverage limits. Say which checks passed without promising the absence of every possible bug.

If a required check fails, continue repairing within scope. If all safe approaches are exhausted, finish independent work and report **MCD BLOCKED** with the failing check, observed error, attempted repairs and smallest missing prerequisite. Distinguish failures from checks that could not run. Never claim success from a plan, a plausible patch or an unrelated passing suite.
