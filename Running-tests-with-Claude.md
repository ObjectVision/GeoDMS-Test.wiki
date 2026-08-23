# Running tests with Claude (automation runbook)

Operational notes for driving the GeoDMS regression suite from an automation agent (Claude Code) or any non-interactive harness. These are the gotchas that are **not obvious** and have each cost real time to learn.

> Related: [[Running Linux tests on Windows]] · [[Test references and report generation]]

## 1. Detach long runs — never run them as a child of the session

A GeoDMS run started as a **child of the agent/terminal session** is killed when that session is cleaned up (observed after a few hours, but it can be any session-teardown). The **entire** `python` + `wsl` bridge + `GeoDmsRun` process tree dies **at once**, with **no error**, and the GeoDMS `/L` log is cut off **mid-line**. It looks exactly like a crash but it is not — it is the session reaper.

**Always** launch anything longer than ~2 minutes detached, so it survives session teardown:

```powershell
# single version
powershell -ExecutionPolicy Bypass -File batch\run_detached.ps1 -Version 20.1.0.l -Tests t100_network
# multi-version chain (overnight)
powershell -ExecutionPolicy Bypass -File batch\run_chain.ps1   # default 20.1.0.m then 19.0.0
```

`run_detached.ps1` uses `Start-Process` (detached), writes the PID to `…\run_<tag>.pid` and stdout/stderr to `…\run_<tag>_<stamp>.out/.err`. To pass extra flags (e.g. `-linux-gui`) that `run_detached.ps1` doesn't forward, replicate its `Start-Process python -ArgumentList full.py,… -WindowStyle Hidden -PassThru` call directly.

## 2. Watchdogs are best-effort, not reliable

A background `Wait-Process -Id <pid>; <report>` is a good way to be notified when a detached run finishes — **but the watchdog itself is also a session-scoped background task** and can be reaped. Don't assume it will fire. Always be able to re-derive state from disk:

* `…\run_<tag>.pid` + `Get-Process -Id <pid>` → is it still alive?
* `<results>\<ver>\log\<test>.txt` → GeoDMS log (look for `@@@@@ Logging started` / `Logging ended` / errors)
* `<results>\<ver>\<test>.txt` → result indicator (`<result>OK</result>` etc.)
* `…\run_<tag>_<stamp>.out` → harness stdout (`Running experiment`, `finished (...)`)

## 3. `-tests` is a SUBSTRING filter — disambiguate

`-tests t200` also matches **`t2000`** (the ~1h Hestia test). `-tests t100` is fine, but to be safe always use the longest unique stem:

| Want | Use |
|---|---|
| t100 only | `t100_network` |
| t200 grid (not t2000) | `t200_grid` |
| t2000 Hestia | `t2000_hestia` |
| all t405 | `t405` |

The filter wipes the matching `.bin` caches so the targeted tests actually re-run; unselected tests keep their cached results in the report.

## 4. Useful flags

| Flag | Effect |
|---|---|
| `-version <v>[.m\|.l]` | which build (e.g. `20.1.0.m`, `20.1.0.l`, `19.0.0`) |
| `-MT1` / `-MT2` / `-MT3` | multithreading settings handed to GeoDmsRun (`S1`/`C1`, `S2`/`C2`, `S3`/`C3`) |
| `-tests a,b,c` | comma-separated substrings to run |
| `-report-only` | regenerate the HTML report from existing result folders, **run nothing** |
| `-resume` | continue an interrupted round instead of restarting it: keep this round's intermediates rather than wiping them at round start. **Same version only** — a fresh round must wipe, or it silently measures the previous round's leftovers |
| `-linux-gui` | also run GeoDmsGuiQt tests on `.l` (off by default; see [[Running Linux tests on Windows]]) |
| `-no-gui` | skip the GUI tests (t1630/t1640/t1642) on **any** flavour — for older builds whose GUI binary crashes on the current test scripts |
| `-all-versions` | show every historical result folder as a column |
| `-sp` | run GeoDmsRun with `/SP` (PerformanceLogging). **Off by default since 2026-08-23** — see below |

`-report-only` is the fast way to refresh the report after editing the renderer or after a run was interrupted before its report step.

`python full.py -h` prints all of these with the reasoning behind each default, and is the authoritative list; this table is the short form.

### `-sp` (`/SP`) — calibration runs only

`full.py` put `/SP` on every command line until 2026-08-23; the switch only does something from **GeoDMS 20.15.0** or thereabout, where PerformanceLogging was introduced, so older engines ignored it. Nothing in this harness reads `/SP`-only output, while the per-operation estimate and report it enables cost real time: on `t010_operator_test` — tens of thousands of tiny operations, so a per-operation overhead is the whole cost — that is 70k of the log's 74k lines and 5 to 15 s of the wall time, i.e. the timing column ended up measuring a configuration no user runs ([GeoDMS #1203](https://github.com/ObjectVision/GeoDMS/issues/1203)). The allocator series the report plots comes from the `Reserved in Blocks` line, which GeoDMS emits unconditionally, so **the report is unchanged**.

Pass `-sp` for a calibration run, or to exercise `EstimateOperPerformance` / `ReportOperPerformance` — the code path whose accessor-contract defects were GeoDMS #1181. Note that timings from a `-sp` run are **not** comparable with default ones and land in the **same** result folder, so keep them out of the comparison or move the folder aside afterwards.

## 5. PowerShell pitfalls (Windows PowerShell 5.1)

Keep launcher/watchdog commands **simple**. A parse error in an inline expression means the whole script fails and **`Start-Process` never runs** — you think a run started but nothing did.

* No `&&` / `||` chaining, no ternary `?:`, no `??`.
* Complex inline `if(){...Substring...}` inside a `ForEach-Object` is a frequent parse-error source — split it out or do the reporting in Python instead.
* Native-exe stderr redirection (`2>&1`) wraps lines and flips `$?` — stderr is already captured for you.

## 6. Resource limits — sequence heavy tests

Heavy tests cannot run concurrently:

| Test | Peak RAM (observed) |
|---|---|
| t2000 Hestia | ~85 GB |
| t405 NetworkModel | ~33 GB |

Run one heavy test at a time. Lighter tests can overlap, but when in doubt, sequence and gate each on its watchdog/PID.

## 7. Integrity first — do not green a real regression

The point of this suite is to **catch** behavioural changes. When a test fails and "the reference looks stale", **verify it is actually stale before rebaselining**:

* Run the same test on the **previous version** and compare. If all tested versions produce the same output and only the *reference* is old → safe to regenerate the ref.
* If versions **diverge**, it is a real regression — **file an issue, do not rebaseline** (rebaselining would mask the bug, the same hollow-OK trap the harness was hardened against).
* Worked example: **t810** looked like a stale-ref failure but 20.1.0 diverged from the LUISA reference by 348k cells where 19.0.0 differed by only ~6k → a real 20.1.0 land-use regression, filed as [ObjectVision/GeoDMS#1136](https://github.com/ObjectVision/GeoDMS/issues/1136). See [[Test references and report generation]].

## 8. Where things live

| What | Path |
|---|---|
| Results + HTML report | `C:\LocalData\GeoDMS-Test\Regression\` (`reports\<new>___<old>.html`) |
| Per-run logs | `…\Regression\<ver>\log\<test>.txt` |
| Result indicators | `…\Regression\<ver>\<test>.txt` |
| Reference data (read-only) | `D:\SourceData\TestReferenceFiles\` |
| Source/input data | `D:\SourceData\` |
| Per-round intermediates | `C:\LocalData\runs\<run_id>\` (wiped at round start unless `-resume`) |
| Detached-run pid/out/err | `…\Regression\run_<tag>.*` |
| Machine paths config | `batch\local_settings.json` (gitignored) |

## 9. Filing issues / using GitHub without `gh`

`gh` may not be installed and there may be no `GH_TOKEN`. The git credential store often still has a usable PAT:

```python
# retrieve token without printing it, then POST to the API
import subprocess, json, urllib.request
p = subprocess.run(["git","credential","fill"], input="protocol=https\nhost=github.com\n\n",
                   capture_output=True, text=True)
tok = next(l.split("=",1)[1] for l in p.stdout.splitlines() if l.startswith("password="))
# POST https://api.github.com/repos/<owner>/<repo>/issues  with Authorization: Bearer <tok>
```

Engine regressions belong in **ObjectVision/GeoDMS**; test/harness issues in **ObjectVision/GeoDMS-Test**.
