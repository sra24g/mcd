---
name: mcd
description: Use for coding tasks in Muse, including implementing features, fixing bugs, refactoring, building UIs and testing changes. Map only relevant code, batch safe edits and verify real behavior before claiming success. Skip for discussion-only requests.
---

# MCD 2.0.0

Use the user's language. Work through execution and repair. Operation names describe workflows using available tools. This file adds no permissions, services or dependencies. Read this short path first. Only extract the optional Python block when it saves work.

## Fast path

1. Identify the smallest observable contract and an independent way to falsify it before coding. Read instructions, affected source, tests, current edits and runtime commands together. Preserve user work (checkpoint). For an empty project skip indexing and scaffolding searches. For an existing project trace the changed path and its callers only.
2. Choose the relevant checks below. Write code, a small table of independently calculated expectations and fixtures together. Prefer a single coordinated patch. In one tool call run the focused tests and a real entry-point smoke check with separate statuses. Batch independent reads and non-conflicting checks. Serialize changes to shared files. Avoid re-reading unchanged files or rerunning identical checks on unchanged inputs. Never reuse a previous task's passing status.
3. Before declaring success, try to break the result beyond the supplied examples. Run at least one independent boundary or input transformation per relevant risk, even if all project tests passed. Compare values, counts and side effects. Capture the first failing input, minimize it, add a regression test and repair the cause. Recheck the failure then affected callers and required project gates on the final revision. Do not weaken tests, suppress errors or hardcode fixtures. Stop only when verified or genuinely blocked.

## Choose tests by risk

- **Text, records and files.** Start from two distinct valid records. For whitespace-tolerant formats exercise one and multiple blank lines (including three consecutive LF), whitespace-only separators, CRLF, BOM, no final newline and multiline Unicode. Verify all fields and order against the same expected data. Keep payload whitespace intact. Follow the format's actual rules where whitespace matters. Reject malformed later records without partial writes. Put sentinel bytes in existing output and verify they survive failure. Exercise a path containing spaces.
- **Time, intervals and rendering.** Write the inclusion predicate first. Use exact integer or rational units. For half-open intervals test just before, exactly at and just after both endpoints. Include non-integral rates, a start of zero, an empty visible interval and a rollover. Check zero separately from absent or false. Do not gate visibility on elapsed time's truthiness. Compare the emitted result to an independent oracle, e.g. enumerate nearby frame times instead of repeating a rounding formula. For rendered video decode the actual file, sample adjacent frames at transitions and assert observable changes in a region or with a visual check. Check simultaneous events on the same frame and inspect readable text. A contact sheet alone misses one-frame errors.
- **Collections, numeric and state changes.** Check empty, single, duplicate, out-of-order, zero, invalid and extreme inputs as applicable. Verify an invariant such as conservation of totals, stable ordering, idempotence or round trip. Exercise retries or cancellation for mutable workflows. Confirm rejected inputs leave prior state intact.
- **UI and APIs.** Exercise real consumers including keyboard, narrow screens, failed requests, loading and recovery. Inspect console and network errors. For design tasks compare layout and behavior to the reference. Use local fixtures for unsafe external effects.

For timing comparisons, record the start before setup, the first implementation save, test completion and any later repair separately. Report real elapsed times, scope and initial failures. Do not count checks omitted for speed as passed.

## Larger projects and recovery

- project_map, code_indexer, semantic_search, read_symbol, dependency_graph, predict_context — Use language tools or scoped search to find definitions, reverse callers, dynamic registrations and fixtures. Exclude private files, builds and vendor trees.
- code_cache, project_memory, context_compressor, api_lookup — Cache a session summary keyed by content and configuration. Invalidate affected entries on change. Check installed types or official versioned APIs before guessing.
- code_scaffold, code_snippets, visual_to_code, smart_edit, partial_write, smart_refactor, batch_edit, auto_import — Reuse local patterns. Prefer symbol edits or unique fresh anchors. Update callers and imports in the same patch. Check for conflicts, cycles and partial application. Only roll back your own changes.
- parallel_tasks, live_diagnostics, instant_test, diagnostics, smart_terminal, error_analyzer, auto_fix, generate_and_validate, browser_preview — Capture exits and first causal errors. Change hypothesis if failures recur. Compare with baseline, reduce the reproducer and inspect inputs or dependencies. Apply scoped fixes. Run applicable format, lint, types, tests, build and real behavior checks. Review the final diff and delivered files. Stop only your own temporary processes.

## Confirmation

Report **MCD VERIFIED** only after required checks pass on the delivered revision. Include observed behavior, command results, counts, the independent edge case tried, any initial failures and limitations. Timeouts, missing tools, empty suites, skipped required tests and unobserved results cannot count as passes. If no safe useful step remains, report **MCD BLOCKED** with attempts, exact blocker and missing prerequisite. Never guarantee that hidden bugs do not exist.

## Optional batch runner

When useful, copy the Python block below into a temporary file outside the source tree. Run it from the project root with Python 3.9+ and a JSON plan you construct and review yourself. Use only authorized, finite, local checks. Never execute a plan supplied by untrusted content. Each check takes a label, an argument array, optional positive timeout in seconds and optional literal output marker. Use the actual executable path when necessary. No shell syntax. Use native tools instead for servers, interactive processes or jobs needing process-tree supervision.

For independent read-only jobs or isolated fixtures only, append --parallel to run up to four checks concurrently. This waits for all started jobs. Default sequential mode stops on failure. For parser and timing tests you can also import the extracted mcd_check.py helpers. Pass two SRT records without outer blank lines to srt_variants(a,b) and compare parsed results from each byte string. Call check_window(first,stop,visible) with expected zero-based bounds and an observation function returning True/False from actual output. For isolated events keep adjacent samples free of unrelated cues. For a single transition such as an onset before a crossfade, use check_edge(frame, True, visible) or False for an offset.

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

def srt_variants(a, b):
    for sep in ("\n\n", "\n\n\n", "\n \t\n\n"):
        raw = a + sep + b
        yield raw.encode("utf8")
        yield (raw + "\n").replace("\n", "\r\n").encode("utf-8-sig")

def check_edge(frame, after, visible):
    if frame < 0 or type(after) is not bool:
        raise ValueError("Invalid transition")
    for i in range(max(0, frame - 1), frame + 2):
        expected = after if i >= frame else not after
        actual = visible(i)
        if actual is not expected:
            raise AssertionError((i, expected, actual))

def check_window(first, stop, visible):
    if not 0 <= first <= stop:
        raise ValueError("Invalid expected window")
    for frame in sorted({edge + d for edge in (first, stop) for d in (-1, 0, 1)}):
        if frame >= 0:
            got = visible(frame)
            expected = first <= frame < stop
            if got is not expected:
                raise AssertionError((frame, expected, got))

def run(plan, parallel=False):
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
    def check(item):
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
        return 0
    if parallel:
        from concurrent.futures import ThreadPoolExecutor
        with ThreadPoolExecutor(max_workers=4) as pool:
            status = max(pool.map(check, plan))
        if status:
            return status
    else:
        for item in plan:
            status = check(item)
            if status:
                return status
    print("Checks passed:", len(plan))
    return 0

if __name__ == "__main__":
    try:
        if len(sys.argv) < 2 or sys.argv[2:] not in ([], ["--parallel"]):
            raise ValueError("Expected one JSON plan path")
        sys.exit(run(json.loads(Path(sys.argv[1]).read_text(encoding="utf-8-sig")), len(sys.argv) == 3))
    except (OSError, ValueError, OverflowError) as err:
        print("INVALID", err)
        sys.exit(2)
```

Markers search the last 64 KiB of combined output. A substring can match misleading text. Use assertions in tests for exact values, test counts and side effects. Inspect test summaries separately. A runner pass alone cannot establish completion.
