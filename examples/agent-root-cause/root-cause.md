# Root-Causing Example: Why Jumping to Fixes Fails on Coding Agents

This worked example contrasts what happens when an AI coding agent jumps straight to its favorite theory vs. running [`sando-root-causing`](../../skills/sando-root-causing/SKILL.md) (cheapest falsification first, trace to first failure, shift fix left).

---

## Symptom (pinned down in one line each)
- **What happened:** After merging a config refactor, the integration test suite fails intermittently with `ECONNREFUSED 127.0.0.1:4120` on 2 of 6 test files.
- **Expected:** All 6 integration test files pass deterministically on a clean checkout.
- **Since:** First observed immediately after commit `a8f31c2` on CI and local runs.
- **Size:** ~35% failure rate across runs (blocks merges).

---

## What happens WITHOUT `sando-root-causing` (the common model failure mode)
1. Model sees `ECONNREFUSED` → immediately guesses *"server startup race condition."*
2. Adds a 2-second `sleep()` and a 3-attempt retry loop to the HTTP test client.
3. Still fails 15% of the time → model increases timeout to 10 seconds and adds exponential backoff.
4. Tests are now 30 seconds slower, flaky retries mask real errors, and the actual root cause is still broken.

---

## What happens WITH `sando-root-causing`

### Step 2: MECE tree of candidate causes (before proposing any fix)
1. **Measurement / test harness:** test runner points at the wrong port, reuses a stale port file, or runs two suites against the same fixed port in parallel.
   - *Must be true:* two test workers share port `4120`, or the test reads a port that doesn't match the booted server.
2. **Environment / tooling:** an orphaned process from a prior run already holds `127.0.0.1:4120`, or OS ephemeral port exhaustion.
   - *Must be true:* `lsof -i :4120` shows a pre-existing PID before tests start.
3. **Code / product:** the server crashes on startup, binds to `::1` instead of `127.0.0.1`, or closes the listener early after the config refactor.
   - *Must be true:* server stderr logs an error, binds to a different address, or exits before requests arrive.
4. **Process / instructions:** test command requires a build step that wasn't re-run after the refactor.
   - *Must be true:* tests execute a stale binary older than the changed source files.
5. **External / network:** local firewall or proxy intercepts loopback traffic.
   - *Must be true:* `curl http://127.0.0.1:<any-port>` fails outside the test suite.

### Step 3: Rule out the cheapest checks first (not the favorite theory)
| Order | Cause | Single falsification check | Result & evidence |
| :---: | --- | --- | --- |
| 1 | ~~Environment (orphan PID)~~ | `lsof -nP -iTCP:4120 -sTCP:LISTEN` before test run | **Ruled out** — exit 1 (no listener on 4120 before run). |
| 2 | ~~Process (stale binary)~~ | Compare binary mtime vs. `git log -1 --format=%ct` | **Ruled out** — binary built 12s ago from `HEAD`. |
| 3 | **Measurement / harness (parallel fixed port)** | Check test runner concurrency + grep `4120` in `tests/` | **CONFIRMED** — commit `a8f31c2` removed the default `port: 0` override when `PORT` is unset; all 6 parallel test files fell back to `DEFAULT_PORT = 4120`. Worker A tore down its server on `4120` right as Worker B sent requests to `4120`. |
| 4 | ~~Code (server crash)~~ | Inspect server stderr on failing run | **Not needed / ruled out** — server exited cleanly (`code 0`) when Worker A finished. |

### Step 4: Trace to the first point of failure
- **Symptom:** `ECONNREFUSED 127.0.0.1:4120` in Worker B.
- **Why?** Worker A shut down the server listening on `4120` while Worker B was mid-test.
- **Why did both workers share `4120`?** Commit `a8f31c2` changed `config.port ?? 0` to `config.port || 4120` — treating explicit `0` (ephemeral OS-assigned port) as falsy!
- **Root cause (first point of failure):** JavaScript truthiness coercion (`||`) silently turned `port: 0` into `4120`.

### Step 5: Fix at the root, shifted left
- **Code fix:** Restore nullish coalescing (`config.port ?? DEFAULT_PORT`) so `0` binds an OS-assigned ephemeral port.
- **Structural test shifted left:** Add a fast test asserting `resolvePort({ port: 0 }) === 0` and assert parallel test harnesses refuse any hardcoded non-zero port.
- **Zero retries, zero sleeps, zero prose instructions needed.**

### Step 6: Verify on the real artifact
- Re-ran the exact failing command (`npm test`) 10 times consecutively under parallel workers: **60/60 test files passed in 3.8s** (down from 35% failure rate).
