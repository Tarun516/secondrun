# SecondRun — Engineering Notes, Fundamentals & Trade-Offs

This document explains the backend, database, distributed systems, and AI orchestration fundamentals behind SecondRun so every architectural decision can be reasoned through and defended cleanly.

---

## 1. Concurrency Models & PostgreSQL Guarantees

### 1.1 Why Non-Atomic Check-Then-Insert Fails Under Concurrency

Consider a naive `POST /orders` handler using an `Idempotency-Key` header:

```ts
// BUGGY: Non-atomic check-then-insert (TOCTOU race)
const existing = await db.query(
  "SELECT * FROM orders WHERE idempotency_key = $1",
  [key]
);
if (existing.rows.length > 0) {
  return existing.rows[0]; // Passes sequential retry tests!
}

const product = await db.query("SELECT stock FROM products WHERE sku = $1", [sku]);
if (product.rows[0].stock < quantity) {
  throw new Error("Insufficient stock");
}

await db.query("UPDATE products SET stock = stock - $1 WHERE sku = $2", [quantity, sku]);
const inserted = await db.query(
  "INSERT INTO orders (idempotency_key, sku, quantity, status) VALUES ($1, $2, $3, 'CONFIRMED') RETURNING *",
  [key, sku, quantity]
);
return inserted.rows[0];
```

**What happens sequentially:** Request 1 finishes and commits before Request 2 runs `SELECT`. Request 2 sees the row and returns it. Sequential tests are 100% green.

**What happens concurrently (10 simultaneous requests with key `K1`):**
1. Fastify serves all 10 requests concurrently on the Node.js event loop, borrowing up to 10 connections from `pg.Pool`.
2. Under PostgreSQL's default isolation level (**`READ COMMITTED`**), each statement takes a fresh MVCC snapshot of committed rows as of the start of that statement.
3. Because none of the 10 transactions have committed yet, **all 10 `SELECT` queries observe 0 rows** for `idempotency_key = 'K1'`.
4. All 10 proceed to decrement `products.stock` and insert a new row into `orders`.
5. Result: **10 duplicate orders created for 1 idempotency key, and inventory deducted 10 times** (a classic **Time-of-Check to Time-of-Use / TOCTOU** race).

### 1.2 PostgreSQL Isolation Levels: What They Do (and Don't) Solve

| Isolation Level | Behavior Under Concurrent Check-Then-Insert | Trade-Off |
|---|---|---|
| **`READ COMMITTED`** (Postgres default) | Both transactions see 0 rows and both insert unless blocked by a `UNIQUE` index or explicit lock. `UPDATE` re-evaluates its `WHERE` clause after waiting on a row lock, which makes atomic `UPDATE ... WHERE stock >= $1` safe! | Fastest, lowest retry rate, but requires explicit constraints + atomic SQL patterns. |
| **`REPEATABLE READ`** | Snapshot frozen at transaction start. Prevents non-repeatable reads, and fails with serialization error (`40001`) if two transactions update the *same* existing row, **but does NOT prevent write skew / duplicate inserts on non-existent rows** without a `UNIQUE` constraint! | Still needs `UNIQUE` constraint for idempotency keys; requires app-level retry loop on `40001`. |
| **`SERIALIZABLE`** (SSI — Serializable Snapshot Isolation) | Tracks predicate locks (`SIRead` locks) so two transactions checking for absence and inserting will conflict, aborting one with SQLSTATE `40001`. | Higher contention and false-positive aborts under load; still requires application retry logic AND you should *still* keep a `UNIQUE` constraint as defense-in-depth. |

**Key takeaway to defend:** Isolation levels alone are not a substitute for **schema-level integrity constraints**. In PostgreSQL, the gold-standard production fix combines **constraints + single-transaction atomicity + atomic conditional updates**.

### 1.3 The Correct PostgreSQL Fix Pattern

A production-grade fix for `POST /orders` (and what Tirion should converge toward):

1. **Schema constraints (enforced by PostgreSQL regardless of app concurrency or number of app replicas):**
   - `UNIQUE (idempotency_key)` on `orders` (or `idempotency_keys` as the primary key) with `request_hash TEXT NOT NULL`.
   - `CHECK (stock >= 0)` on `products` so the database itself refuses negative inventory even if a bug slips into application code.
2. **Single ACID transaction (`BEGIN ... COMMIT`):**
   - **Step A — Claim the idempotency key atomically:**
     ```sql
     INSERT INTO idempotency_keys (key, request_hash, status)
     VALUES ($1, $2, 'IN_PROGRESS')
     ON CONFLICT (key) DO NOTHING
     RETURNING key;
     ```
     - If a row is returned, *this transaction owns the key* and holds a row lock until `COMMIT`/`ROLLBACK`.
     - If 0 rows are returned, another transaction already claimed or completed this key. Wait/read the existing row (note: under `READ COMMITTED`, `INSERT ... ON CONFLICT DO NOTHING` **automatically blocks** until an in-flight concurrent inserter commits or rolls back!).
       - If the winning transaction committed: compare `request_hash`. If identical, return the stored order (`200`/`201`). If different, return `409 Conflict` (`CONFLICT_ON_PAYLOAD_MISMATCH`).
       - If the winning transaction rolled back: retry the claim.
   - **Step B — Atomic conditional stock deduction:**
     ```sql
     UPDATE products
     SET stock = stock - $1
     WHERE sku = $2 AND stock >= $1
     RETURNING stock;
     ```
     - PostgreSQL acquires a row-level `FOR NO KEY UPDATE` lock on the product row, re-checks `stock >= $1` on the latest committed version, and decrements atomically.
     - If 0 rows are returned, stock was insufficient → `ROLLBACK` (releasing the idempotency key claim cleanly) and return `409 Conflict` / `400`.
   - **Step C — Insert order & finalize idempotency record in the same transaction:**
     - Insert into `orders`, update `idempotency_keys.order_id` + `status = 'COMPLETED'`, and `COMMIT`.
     - Because all three statements share one transaction, a crash at any intermediate point rolls back completely—there can never be an order without a stock deduction or a stock deduction without an order.

3. **Deadlocks (`40P01`) when multi-SKU orders exist:**
   - If future endpoints lock multiple product rows, always sort SKUs deterministically (`ORDER BY sku ASC`) before locking to prevent lock-order cycles.

4. **Why an in-memory JavaScript mutex is NOT a valid production fix:**
   - A `Map` or async mutex inside Node.js only serializes requests within a *single* process. The moment a service runs 2+ replicas behind a load balancer—or restarts mid-flight—an in-memory lock fails completely. PostgreSQL constraints and transactions hold across all replicas and restarts.

---

## 2. Distributed Systems Failure Modes Tested by SecondRun

### 2.1 At-Least-Once Delivery & "Lost Responses"
In real networks, a client cannot distinguish between:
- **Case A:** Request never reached the server.
- **Case B:** Server received the request, committed the database transaction, and the TCP connection dropped *before* the client received the HTTP `201` response.

Because clients must retry on network timeout/reset, **at-least-once delivery is the default reality of HTTP APIs**. Idempotency turns at-least-once delivery into **effectively-once state transitions**: retrying Case B returns the already-created order without creating a second one or deducting stock again.

### 2.2 Service Interruptions (Process Crash / Restart)
When `docker compose kill` terminates the Fastify container mid-request:
- Any uncommitted PostgreSQL transaction is automatically rolled back when the TCP connection closes.
- Any committed PostgreSQL transaction remains durable on disk (WAL flushed at `COMMIT`).
- When the app restarts and the client retries with the same `Idempotency-Key`, the database state must converge to **either** 0 or 1 order prior to retry, and **exactly 1** order after retry completes.

### 2.3 Why Deterministic DB Inspection Beats HTTP-Only Testing
A broken server can return HTTP `500` on 9 requests and `201` on 1 request—or return `201` on all 10—while leaving corrupted rows in PostgreSQL (e.g., partial stock deduction before a crash, or duplicate rows masked by `LIMIT 1` on read). SecondRun always snapshots `products`, `orders`, and `idempotency_keys` directly in PostgreSQL before and after every scenario so verdicts are grounded in ground-truth state.

---

## 3. Deterministic Execution vs. LLM-Assisted Work

| Responsibility | Engine | Why |
|---|---|---|
| Lab lifecycle, DB seeding, HTTP bursts, fault injection | **Deterministic TypeScript** | Repeatable, fast, no hallucinations, strict cleanup guarantees. |
| Pass/Fail evaluation & reproduction counting | **Deterministic pure functions** | A bug verdict must be mathematically provable from DB rows and frozen invariants. |
| Invariant specification integrity | **Human approval + SHA-256 freeze** | Prevents an AI repair agent from weakening or reinterpreting invariants to "make tests pass." |
| Root-cause diagnosis | **Omega `agentStep` (`tools: []`)** | LLMs excel at synthesizing stack traces, DB counterexamples, and source code into a concise diagnosis brief. `tools: []` guarantees it cannot mutate files or state. |
| Code repair authoring | **Tirion CLI (`toolStep` on isolated worktree)** | Leverages Tirion's code navigation, multi-file editing, and secret masking while remaining boxed inside a Git worktree and file allowlist. |
| Repair verification | **Deterministic fresh-lab rebuild + regression suite + SonarQube** | Independent verification on a fresh container and fresh Postgres DB eliminates "works on dirty state" false positives. |

---

## 4. Durable Orchestration & Crash Recovery with Omega

### 4.1 Why Omega Workflows + Thread Checkpointer (Instead of `DurableRunController`)
From inspecting `@future-agi/omega-core` (v1.5.0):
- `DurableRunController` queues whole single-agent runs and resumes stale runs at the latest tool turn.
- `defineWorkflow` + `SqliteWorkflowRunStore` + `createWorkflowCheckpointer` executes a **deterministic graph of supersteps**, persisting state to SQLite (`node:sqlite`) after **every** superstep (`sync` durability by default), supporting native `approvalStep` pauses and mid-graph crash resumption on the same `threadId`.

SecondRun's campaign is a structured, multi-stage pipeline with a human approval gate and mostly deterministic tool steps—making `defineWorkflow` + `createWorkflowCheckpointer` the exact right Omega primitive.

### 4.2 Superstep Crash Semantics (`SIGKILL`)
```text
Superstep 0: inputStep                 -> [checkpoint saved to SQLite]
Superstep 1: load_and_hash_manifest    -> [checkpoint saved to SQLite]
Superstep 2: approve_invariants        -> [waiting checkpoint saved] -> operator approves -> [resumed]
Superstep 3: baseline_and_defect_probe -> [checkpoint saved to SQLite]
Superstep 4: confirm_reproduction      -> *** SIGKILL HERE ***
```
When `secondrun resume <campaignId>` runs in a new process:
1. Omega loads the latest checkpoint for `threadId = campaignId` (after Superstep 3).
2. Supersteps 0–3 are **restored from checkpoint and NOT re-executed**.
3. Superstep 4 (`confirm_reproduction`) **re-executes from the start** (at-least-once semantics).
4. Because `confirm_reproduction` tears down any stale Docker Compose project (`down -v`) and writes evidence atomically before starting, re-running it produces a completely clean, uncorrupted result.

### 4.3 Plaintext Checkpoint Hygiene
Omega's `SqliteWorkflowRunStore` stores step inputs and outputs as plaintext JSON inside SQLite. SecondRun therefore enforces a strict rule:
- Workflow inputs/outputs carry **only** IDs, paths, hashes, HTTP transcripts (synthetic data), and DB snapshots.
- Secrets (`GH_TOKEN`, `SONAR_TOKEN`, LLM API keys) are read exclusively from `process.env` inside host-only tool implementations and are never returned in tool output objects.

---

## 5. Key Engineering Risks & Trade-Offs

| # | Risk | Impact | Mitigation | Trade-Off Accepted |
|---|---|---|---|---|
| 1 | **Concurrency race flakiness** (too narrow a timing window on fast/slow machines) | False negative (bug missed) or flaky reproduction (`1/3` instead of `3/3`) | Use barrier-synchronized `Promise.all` (`concurrency = 10+`) and realistic multi-query work in the reference app (separate check, stock read, update, insert); require explicit reproduction rate (`3/3` default). | Higher burst sizes take slightly longer per run (~1–2s), which is negligible compared to Docker build time. |
| 2 | **Tirion authors a fragile fix** (e.g., in-memory JS mutex or disabling stock checks) | Passes single-process concurrency test but violates real backend architecture or regression tests | Always run full regression suite (distinct keys, insufficient stock, payload mismatch) + include architectural constraint in repair brief ("must enforce idempotency and stock atomicity in PostgreSQL, not via in-memory JS locks") + SonarQube review. | Still requires human PR review before merge (by design — never auto-merge). |
| 3 | **Docker image rebuild & volume churn during 6-hour run** | Disk exhaustion or slow cycles if old containers/volumes/images accumulate | Always run `docker compose -p <id> down -v --remove-orphans` in `finally` blocks; prune dangling build cache periodically; only rebuild images when code diff changes (reuse image for soak cycles). | Slightly less isolation between identical soak iterations unless DB is reset via `TRUNCATE ... RESTART IDENTITY` + seed (full `down -v` is always used for repair verification). |
| 4 | **LLM / Tirion token spend over 6 hours** | Runaway API costs during unattended overnight execution | Enforce hard per-hour repair/LLM caps (`--max-repairs-per-hour`) in `overnight.ts`; run deterministic concurrency/fault soak cycles continuously between repair cycles. | Overnight log mixes deterministic soak/fault sweeps with bounded autonomous repair cycles — both are genuine, valuable backend testing work. |
| 5 | **Scope creep before Dec 23 deadline** | Unfinished core or missed 6-hour run window | Strict checkpoint gating; Next.js dashboard explicitly deferred to Stretch (CP8) after CP0–CP7 are green; single npm workspace with minimal dependencies. | Demo centers on CLI, SQLite checkpoints, Markdown reports, SonarQube Cloud, and real GitHub PRs unless extra time permits the read-only UI. |
| 6 | **Tirion CLI beta flag drift** | Headless adapter breaks if flag names differ from web docs | Verify `tirion --help` and test `--prompt` + `--format result-json` live in **CP0**; encapsulate all Tirion CLI invocation inside a single adapter (`packages/orchestrator/src/repair/tirion.ts`). | Minor adapter adjustment may be needed on Tirion updates, isolated to one file. |
| 7 | **Prompt injection via target app logs/responses** | Malicious or malformed target output steering the diagnosis/repair agent | Never execute shell commands generated directly by the diagnosis agent (`tools: []`); pass structured JSON evidence summaries with length caps; enforce Git diff file-scope allowlist after Tirion runs. | Limits Tirion to editing approved source/migration directories only. |

---

## 6. Design Defense Q&A (Judge & Review Prep)

1. **"Why not just let the LLM inspect the HTTP responses and decide pass/fail?"**  
   Because LLMs are probabilistic and HTTP responses can lie (or mask partial DB writes). SecondRun keeps test execution, PostgreSQL state inspection, and invariant evaluation 100% deterministic so every `FAIL` has a reproducible SQL counterexample and every `PASS` is trustworthy.
2. **"How do you stop the repair agent from cheating by editing the tests or invariants?"**  
   Two layers: (a) invariants are human-approved and frozen via SHA-256 *before* repair starts, and the evaluator re-verifies that hash on every run; (b) Tirion runs in an isolated Git worktree with a deterministic diff allowlist that rejects any edit outside the target app's `src/` and `migrations/` directories.
3. **"What actually happens if your orchestrator crashes (`SIGKILL`) right in the middle of a campaign?"**  
   Omega's `createWorkflowCheckpointer` writes every completed superstep synchronously to `SqliteWorkflowRunStore` before advancing. On restart with the same `threadId`, completed supersteps are skipped and only the interrupted superstep re-runs. Every SecondRun `toolStep` is written to be idempotent (cleaning up orphaned Docker projects and using atomic file writes) so re-running an interrupted step is completely safe.
4. **"Why is your 6-hour run genuinely useful instead of a `sleep` loop?"**  
   Concurrency and fault bugs are timing- and load-dependent. The overnight runner continuously executes real Docker Compose + PostgreSQL scenarios across multiple defect profiles, concurrency levels, randomized jitter, lost-response retries, container restarts, and bounded Tirion repair + fresh-lab verification cycles—recording verifiable container, DB, Omega checkpoint, and Tirion session evidence in an append-only JSONL audit log.
5. **"Why rebuild a fresh app and fresh PostgreSQL database for verification?"**  
   Reusing a dirty database can hide migration bugs, leftover rows, or stale in-memory caches. Fresh image build + fresh Postgres volume (`down -v && up -d --build`) ensures the repair works cleanly from scratch.
6. **"How do you prevent secrets from leaking to the target app or into checkpoints?"**  
   The target app runs inside an isolated Docker network with zero host credentials mounted. Host credentials (`GH_TOKEN`, `SONAR_TOKEN`, model keys) stay in host `process.env` inside the control plane and are never passed into Omega workflow state (which is stored plaintext in SQLite).
