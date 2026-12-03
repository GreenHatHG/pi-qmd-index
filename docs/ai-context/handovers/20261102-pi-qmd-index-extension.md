---
created_at: 2026-11-02
updated_at: 2026-12-03
topic: pi-qmd-index-extension
status: resolved
affected_modules: [pi-qmd-index, pi-extensions, qmd]
tags: [pi, extension, qmd, rag, agent_settled, tool_call, file-lock]
---

# pi Extension: Auto-Refresh qmd Index on Agent Settle

## 1. Context & Problem
The user maintains a qmd RAG index (`~/.cache/qmd/index.sqlite`, collections in `~/.config/qmd/index.yml`). Docs edited by the pi agent went stale until a manual `qmd update`. Goal: a pi extension that watches `write`/`edit` tool calls and re-runs a full `qmd update` + `qmd embed` once the agent settles. 2026-11-05 revision: cross-process file lock added, status text simplified with output parsing. 2026-12-03 revision: qmd spawn made configurable via `QMD_INDEX_COMMAND` with `enclave unboxexec` auto-detect for SRT sandboxes.

## 2. Pitfalls & Failed Attempts (Gotchas - DO NOT REPEAT)
- **Attempt**: Per-write indexing (run qmd on every write/edit).
  - **Failure Reason**: Wasteful and racy. Correct pattern: collect dirty paths in a Set, flush once on `agent_settled` (pi fires it only when no retry/compaction/queued follow-up remains).
- **Attempt**: Delete handling via watching `bash` for `rm`.
  - **Failure Reason**: Unnecessary. Verified live: `qmd update` full rescan prunes deleted files. No special-case code.
- **REVERSED (2026-11-05): per-collection env scoping** (`QMD_INDEX_COLLECTION` → `-c`, `QMD_INDEX_EMBED_TIMEOUT`).
  - **Failure Reason**: User decided update is always full-machine; env vars removed entirely. (Partially reversed 2026-12-03: `QMD_INDEX_COMMAND` is now the one sanctioned env var — see the REVERSED entry below. Collection scoping `-c` still stays out.)
- **Gotcha**: `qmd update --pull` is a **silent no-op**. Help text advertises it, parser accepts it, but `handleUpdateCommand` in qmd's `app/commands/maintenance.ts` only reads `--allow-run` and drops `pull`. Do not forward `--pull` until qmd implements it.
- **Gotcha**: file counts in UI status (`updating N file(s)…`) are wrong with a dedup Set across multiple agents — user rejected them. Show a generic status; parse real counts from qmd output instead.
- **Gotcha**: qmd CLI output contains ANSI color codes. Strip with `/\x1b\[[0-9;]*m/g` before regex-parsing summaries.
- **Gotcha**: qmd's `update` summary line is `Indexed: N new, N updated, N unchanged, N removed`; embed's is `✓ Embedded N/M chunks in Ns`. Regex against these exact strings.
- **Gotcha (2026-12-03, sandbox)**: a plain `spawn("qmd", ...)` from a pi extension inside SRT fails — qmd is not in `enclave config`'s `unboxexec_allowed_commands` (only `^qmdr` is). The call must go through the hop: `enclave unboxexec -- qmd update`. Verified live: both `update` and `embed` exit 0 through the hop; the `~/.cache/qmd` DB write is NOT blocked by the sandbox.
- **Gotcha (2026-12-03, sandbox)**: the hop result contradicts the allowlist regex — `^qmd` is NOT listed, yet `unboxexec -- qmd` ran. Do not trust `unboxexec_allowed_commands` as the full enforcement story; the setup is fragile if the sandbox config tightens. The extension's existing retry + error notify will surface it.
- **Gotcha (2026-12-03, sandbox)**: env vars do NOT survive the `enclave unboxexec` hop (argv only). This affects the child qmd process's env, not the extension itself (the extension runs in pi's process, where env is intact).
- **Gotcha (2026-12-03, sandbox)**: `bun x tsc` fails with `EPERM` inside SRT; use `bun build --no-bundle <file>` as a parse/type sanity check instead.
- **Gotcha**: `qmd embed` prints a progress bar with control sequences (`[?25l`, `]9;4;…`) that `stripAnsi` does not fully remove. The `✓ Embedded` regex still matches, so summaries stay correct; expanded raw output just has bar noise.
- **REVERSED (2026-12-03): "NEVER re-add process.env config"** (the 2026-11-05 removal of `QMD_INDEX_COLLECTION` / `QMD_INDEX_EMBED_TIMEOUT`)
  - **Failure Reason**: User explicitly requested a config for HOW to invoke qmd. One env var (`QMD_INDEX_COMMAND`, the spawn argv prefix) is now sanctioned. The removal of collection scoping (`-c`) still stands — updates remain full-machine.

## 3. Decision & Verified Solution
- **Chosen Approach**: Single-file pi extension. `tool_call` collects `write`/`edit` input paths (dedup Set); on `agent_settled` and `session_shutdown` spawn full `qmd update` then `qmd embed` (single-flight guard, re-queue on failure). 2026-12-03: the qmd spawn is not hardcoded — `qmdCommand()` resolves the argv prefix: `QMD_INDEX_COMMAND` (whitespace-split) wins; default is `enclave unboxexec -- qmd` when `ENCLAVE_SANDBOX=1`, else plain `qmd`. A machine-wide lock file (`/tmp/qmd-index.lock`, `openSync(..., "wx")` + pid, stale > 10 min auto-broken) prevents concurrent pi agents on the same host from running overlapping full updates; if the lock is held, the flush is skipped and retried next settle. Status shows generic `"updating index…"`. On success, notify `qmd: <summary>` where summary is regex-parsed from qmd output, e.g. `2 new, 3 updated, 1 removed · 7/9 chunks embedded` (zero counts filtered out).
- **Key Changes**:
  - `/Users/jooooody/Projects/pi-qmd-index/index.ts` — 2026-12-03: added `qmdCommand()` + configurable spawn. (2026-11-05 rewrite: `acquireLock`/`releaseLock`, `summarize()`, 180s embed timeout.)
  - `README.md` — new `## Configuration` section: `QMD_INDEX_COMMAND` + sandbox auto-detect; unboxexec hop note.
  - `package.json` (`pi.extensions: ["./index.ts"]`).
  - Registered in `~/.pi/agent/settings.json` `"packages"` array (NOT `extensions` array).
- **Minimal Code / Command Reference**:
  ```typescript
  function qmdCommand(): string[] {
    if (process.env.QMD_INDEX_COMMAND) return process.env.QMD_INDEX_COMMAND.trim().split(/\s+/);
    return process.env.ENCLAVE_SANDBOX === "1" ? ["enclave", "unboxexec", "--", "qmd"] : ["qmd"];
  }
  function runQmd(args, timeoutMs) {
    const argv = [...qmdCommand(), ...args];
    const child = spawn(argv[0], argv.slice(1), { stdio: ["ignore", "pipe", "pipe"] });
    // ...existing timeout/SIGKILL/collect logic unchanged
  }
  function acquireLock(): boolean {
    try { const fd = openSync(LOCK_PATH, "wx"); writeSync(fd, String(process.pid)); closeSync(fd); return true; }
    catch {
      try { if (Date.now() - statSync(LOCK_PATH).mtimeMs > LOCK_STALE_MS) { unlinkSync(LOCK_PATH); return acquireLock(); } }
      catch { return acquireLock(); }
      return false; // another agent updating; retry next settle
    }
  }
  // flush: if (!acquireLock()) return;  →  spawn qmd update → qmd embed → ctx.ui.notify(`qmd: ${summarize(upd+emb)}`)
  ```
- **Verification**: 2026-12-03: `qmdCommand()` logic tested against all three cases (explicit override / sandbox default / plain default); `bun build --no-bundle` parses `index.ts` clean; live `enclave unboxexec -- qmd update` (exit 0, 9 collections) and `qmd embed` (exit 0, 48/48 chunks) through the hop. Earlier: lock logic tested live (first acquire true, second false, after release true); `summarize()` regex tested against real qmd output including ANSI.

## 4. Hard Constraints for Future AI
- NEVER run qmd per-write; ALWAYS batch into one flush on `agent_settled` (fallback flush on `session_shutdown`).
- NEVER re-add per-collection `process.env` config (`-c` scoping); updates are always full-machine. `QMD_INDEX_COMMAND` (spawn argv prefix) is the ONLY sanctioned env var.
- Inside SRT (`ENCLAVE_SANDBOX=1`), ALWAYS spawn qmd via `enclave unboxexec -- qmd`; NEVER spawn plain `qmd`.
- ALWAYS test env-var behavior with the value in argv, never stdin — env vars and stdin do not survive the `unboxexec` hop.
- ALWAYS take `/tmp/qmd-index.lock` before spawning qmd; skip and retry if held (never block).
- NEVER show computed file counts in `ui.setStatus`; only a generic status. Show parsed counts in the post-run `notify` only.
- NEVER pass `--pull` to `qmd update` — it is a no-op in current qmd.
- NEVER add delete-handling code; `qmd update` rescan prunes missing files.
- ALWAYS register the extension via `settings.json` `"packages"` array, not `"extensions"`.
- NEVER block the UI thread: spawn qmd with `stdio` pipes + timeout + SIGKILL, never `execSync`.
