# SecondRun — Incremental Delivery Roadmap & Checkpoints

> **Timeline:** December 18 – December 23, 2026 (5-day solo hackathon execution)  
> **Rule:** Every checkpoint is gated on explicit acceptance criteria, runnable commands, and automated Vitest verification before moving to the next checkpoint. Implementation begins only when authorized checkpoint by checkpoint.

---

## Schedule Overview

| Day | Date | Target Checkpoints | Milestone Reached |
|---|---|---|---|
| **Day 1** | Dec 18 | **CP0, CP1** | Repo bootstrapped, SonarQube linked, buggy Fastify + Postgres Docker lab running with passing sequential tests |
| **Day 2** | Dec 19 | **CP2, CP3** | Vertical slice complete (deterministic concurrency bug detection + DB inspection) & Omega durable workflow + invariant approval gate working |
| **Day 3** | Dec 20 | **CP4, CP5** | `SIGKILL` crash-resume proven automatically + Diagnosis Agent + headless Tirion repair + fresh-lab verification loop green |
| **Day 4** | Dec 21 | **CP6, CP7 (Start)** | SonarQube quality gate + `gh` PR generation + expanded fault scenarios; **launch genuine 6+ hour overnight unattended run** |
| **Day 5** | Dec 22–23 | **CP7 (Verify), CP8** | Inspect 6-hour run logs & artifacts, optional lightweight dashboard (only if ahead), record demo video, finalize README & submit before Dec 23 11:59 PM IST |

---

## Checkpoint 0 — Workspace, Toolchain & Quality Gate Bootstrap

### Goal
Establish a clean, reproducible TypeScript workspace on Node.js 22.18+, verify Docker, Tirion CLI, and `@future-agi/omega-core` installation, and wire SonarQube Cloud + CI early so quality issues are caught from day one (not scrambled on Dec 23).

### Deliverables
- Root `package.json` (npm workspaces: `packages/shared`, `packages/reference-app`, `packages/runner`, `packages/orchestrator`), `tsconfig.base.json`, `vitest.config.ts`.
- `LICENSE` (Apache-2.0), `.gitignore` (excluding `.env`, `artifacts/*.sqlite*`, `artifacts/campaign-*`, `node_modules/`), `.env.example` (zero real secrets).
- `packages/shared` with core data models (`OperationSpec`, `ScenarioSpec`, `InvariantSpec`, `FrozenInvariantSet`, `ExecutionEvidence`, `Finding`, `CampaignState`) and canonical SHA-256 hashing utility.
- `sonar-project.properties` and `.github/workflows/ci.yml` running typecheck, Vitest, and SonarQube Cloud analysis.
- Local verification of `node -v` (>= 22.18 via nvm), `docker compose version`, `tirion --version` / `tirion --help` (pinning exact headless flags), and `@future-agi/omega-core` import smoke test.

### Acceptance Criteria
- [ ] `node -v` reports `>= 22.18.0` and `npm run typecheck` exits `0`.
- [ ] `npm test` runs Vitest on `packages/shared` (canonical SHA-256 hash determinism tests pass).
- [ ] `@future-agi/omega-core` imports `defineWorkflow`, `createOmega`, `SqliteWorkflowRunStore`, and `createWorkflowCheckpointer` cleanly under Node 22+ ESM.
- [ ] Tirion CLI is installed and its headless JSON flag behavior is verified and recorded in `docs/engineering-notes.md`.
- [ ] SonarQube Cloud project is live and passes initial quality gate on GitHub push with zero committed secrets.

### Runnable Commands
```bash
node -v
npm install
npm run typecheck
npm test
tirion --help | head -n 40
```

### Automated Tests
- `packages/shared/src/hash.test.ts`: verifies canonical invariant hashing produces identical SHA-256 regardless of object key order and changes on any invariant text/parameter mutation.

### Engineering Concepts Covered
- ESM + Node 22 native tooling (`node:sqlite`, `node:crypto`).
- Cryptographic content addressing (canonical JSON + SHA-256) to freeze specifications against tampering.
- Shift-left static analysis and secret hygiene via SonarQube Cloud.

---

## Checkpoint 1 — Vertical Slice Part A: Vulnerable Reference App & Isolated Postgres Lab

### Goal
Build the realistic target Fastify + PostgreSQL e-commerce service with an intentional non-atomic check-then-insert idempotency bug inside an isolated Docker Compose lab.

### Deliverables
- `packages/reference-app`:
  - SQL migration (`001_init.sql`) creating `products`, `orders`, and `idempotency_keys` (initially missing `UNIQUE` constraint on `idempotency_key` and atomic stock deduction).
  - Endpoints: `GET /health`, `POST /orders` (reading `Idempotency-Key` header), `GET /orders`, `GET /inventory/:sku`.
  - Deterministic seed script (`src/seed.ts`) resetting tables and inserting synthetic products (`SKU-WIDGET-01`, `stock = 20`).
  - `Dockerfile` for isolated lab builds.
- `lab/docker-compose.yml`: PostgreSQL 16 + Fastify service on an isolated bridge network, exposing ephemeral/configurable localhost ports, zero host credentials mounted.

### Acceptance Criteria
- [ ] `docker compose -p secondrun-dev -f lab/docker-compose.yml up -d --build` starts healthy within 30s (`GET /health` returns `200`).
- [ ] Sequential distinct-key `POST /orders` calls create independent orders and decrement stock accurately.
- [ ] Sequential duplicate-key `POST /orders` calls return the existing order and deduct stock only once (proving sequential tests pass despite the latent concurrency bug).
- [ ] `docker compose -p secondrun-dev -f lab/docker-compose.yml down -v` cleanly destroys all container and database state.

### Runnable Commands
```bash
docker compose -p secondrun-dev -f lab/docker-compose.yml up -d --build
npm --workspace=@secondrun/reference-app run seed
npm --workspace=@secondrun/reference-app test
docker compose -p secondrun-dev -f lab/docker-compose.yml down -v
```

### Automated Tests
- `packages/reference-app/src/orders.sequential.test.ts`: tests `/health`, distinct-key order creation, sequential duplicate-key idempotency, and insufficient-stock handling (`400`/`409`).

### Engineering Concepts Covered
- Why sequential integration tests hide race conditions (TOCTOU window only opens under overlapping transactions).
- Containerized lab isolation and ephemeral Docker volumes (`down -v`) for clean test determinism.
- Connection pooling (`pg.Pool`) and why multiple HTTP requests map onto concurrent PostgreSQL sessions/transactions.

---

## Checkpoint 2 — Vertical Slice Part B: Deterministic Scenario Runner, DB Inspector & Verdict Engine

### Goal
Complete the smallest end-to-end vertical slice: deterministically detect and reproduce the concurrent duplicate-order bug via live HTTP execution and direct PostgreSQL state inspection.

### Deliverables
- `scenarios/ecommerce-orders.manifest.json`: defines `POST /orders`, baseline + concurrent scenarios, and business invariants (`EXACTLY_ONE_ORDER_PER_KEY`, `INVENTORY_DEDUCTED_EXACTLY_ONCE`, `NO_NEGATIVE_INVENTORY`, `DISTINCT_KEYS_INDEPENDENT`).
- `packages/runner/src/lab/docker-lab.ts`: programmatic Docker Compose lifecycle wrapper (unique project name per run, health polling, DB reset, container restart, guaranteed `finally` teardown).
- `packages/runner/src/scenarios/executor.ts`: barrier-synchronized concurrent burst runner (`Promise.all` releasing N requests simultaneously), sequential runner, and distinct-key runner.
- `packages/runner/src/inspector/pg-inspector.ts`: direct read-only PostgreSQL snapshot reader (`products`, `orders`, `idempotency_keys`).
- `packages/runner/src/evaluator/invariants.ts`: pure deterministic evaluator returning `InvariantVerdict[]` with exact counterexamples (e.g., `expected 1 order for key K, found 6; expected stock 19, found 14`).
- `packages/runner/src/cli.ts`: runs the vertical slice and writes `artifacts/<runId>/evidence.json` + `finding.json`.

### Acceptance Criteria
- [ ] Running the vertical slice against the unfixed reference app:
  - Passes `sequential_baseline` and `sequential_duplicate_retry`.
  - **Fails** `concurrent_same_key` (`concurrency = 10`) on both `EXACTLY_ONE_ORDER_PER_KEY` and `INVENTORY_DEDUCTED_EXACTLY_ONCE`.
  - Confirms deterministic reproduction (`3/3` fresh runs fail with the same violated invariants).
- [ ] Persisted `evidence.json` contains full HTTP attempt transcripts, `dbBefore`, `dbAfter`, and frozen invariant SHA-256.
- [ ] All unit tests for the invariant evaluator pass with synthetic snapshots (no LLM involved anywhere).

### Runnable Commands
```bash
npm --workspace=@secondrun/runner test
npm --workspace=@secondrun/runner run slice -- --manifest scenarios/ecommerce-orders.manifest.json
```

### Automated Tests
- `packages/runner/src/evaluator/invariants.test.ts`: pure unit tests covering every invariant rule (passing and failing edge cases, hash mismatch rejection).
- `packages/runner/src/vertical-slice.integration.test.ts`: real Docker Compose + Postgres test proving sequential passes while concurrent burst fails and reproduces `3/3`.

### Engineering Concepts Covered
- PostgreSQL `READ COMMITTED` MVCC snapshots and why two concurrent `SELECT`s both see 0 rows.
- Authoritative state verification (inspecting the database directly instead of trusting HTTP 200/201 responses).
- Barrier synchronization in Node.js async HTTP clients to reliably trigger race windows.

---

## Checkpoint 3 — Omega Orchestrator & Frozen Invariant Approval Gate

### Goal
Wrap the deterministic runner inside an **Omega (`@future-agi/omega-core`) durable workflow** with SQLite superstep checkpointing and a mandatory human approval gate that freezes business invariants before any probe/repair runs.

### Deliverables
- `packages/orchestrator/src/workflow.ts`: Omega `defineWorkflow` graph connecting `inputStep` → `load_and_hash_manifest` (`toolStep`) → `approve_invariants` (`approvalStep`) → `decisionStep` → `baseline_and_defect_probe` (`toolStep`) → `confirm_reproduction` (`toolStep`) → `outputStep`.
- `packages/orchestrator/src/store/campaign-db.ts`: `SqliteWorkflowRunStore.open` + `createWorkflowCheckpointer({ store, maxCheckpoints: Infinity })` plus SecondRun's SQLite campaign metadata table and campaign lockfile.
- `packages/orchestrator/src/cli.ts`:
  - `secondrun start --manifest scenarios/ecommerce-orders.manifest.json` (pauses at `approve_invariants` with status `waiting`).
  - `secondrun approve <campaignId> --reason "Approved for isolated lab"` (freezes SHA-256 and resumes workflow).
  - `secondrun status <campaignId>` (prints current state, checkpoints, and findings).

### Acceptance Criteria
- [ ] `secondrun start` creates a persisted SQLite run record and exits cleanly in `waiting` state before running any repair or unapproved mutation.
- [ ] Rejecting the approval (`--reject`) routes cleanly to the `aborted` branch and persists the rejection reason.
- [ ] Approving the invariants writes `invariants.frozen.json` with SHA-256, resumes the same Omega run ID on `threadId = campaignId`, executes probe + reproduction, and persists confirmed findings.
- [ ] Modifying `invariants.frozen.json` after approval causes the deterministic evaluator to abort immediately with a digest mismatch error.

### Runnable Commands
```bash
npm --workspace=@secondrun/orchestrator test
npm --workspace=@secondrun/orchestrator run cli -- start --manifest scenarios/ecommerce-orders.manifest.json
npm --workspace=@secondrun/orchestrator run cli -- approve <campaignId> --reason "Verified spec"
npm --workspace=@secondrun/orchestrator run cli -- status <campaignId>
```

### Automated Tests
- `packages/orchestrator/src/workflow-approval.test.ts`: keyless Vitest suite verifying approval pause, rejection branch, approval resume on same `threadId`, and SHA-256 tamper detection.

### Engineering Concepts Covered
- Durable workflow graphs, supersteps, and human-in-the-loop approval gates in `@future-agi/omega-core`.
- Preventing "spec drift / reward hacking" by cryptographically freezing invariants before autonomous execution.
- Separating Omega's checkpoint store from application-level metadata tables.

---

## Checkpoint 4 — Crash Recovery (`SIGKILL` Interrupt & Resume)

### Goal
Prove and automate recovery from an abrupt mid-campaign process termination (`SIGKILL`), directly satisfying the Night Shift interrupted-workflow recovery requirement.

### Deliverables
- Idempotent step guards across all `toolStep`s (unique/cleaned Docker Compose projects, atomic `tmp` + `rename` artifact writes, stale lockfile detection via PID liveness check).
- `secondrun resume <campaignId>` CLI command that opens the existing `SqliteWorkflowRunStore` + `createWorkflowCheckpointer` and calls `app.runWorkflow` on the interrupted `threadId`.
- Dedicated automated crash-recovery test spawning the campaign in a real child process, sending `SIGKILL` during `confirm_reproduction`, and resuming in a fresh process.

### Acceptance Criteria
- [ ] Child process killed with `SIGKILL` mid-campaign leaves valid prior superstep checkpoints intact in `artifacts/omega-runs.sqlite`.
- [ ] Running `secondrun resume <campaignId>` in a new process:
  - Does **not** re-run already completed supersteps (`load_and_hash_manifest`, `approve_invariants`, `baseline_and_defect_probe` execution count remains `1`).
  - Cleans up any orphaned lab containers from the killed step before re-running the interrupted superstep.
  - Completes the campaign cleanly with intact evidence and finding records.
- [ ] `app.getWorkflowStateHistory(campaignId, { checkpointer })` shows the full uninterrupted checkpoint lineage across the crash.

### Runnable Commands
```bash
npm --workspace=@secondrun/orchestrator test -- crash-recovery
npm --workspace=@secondrun/orchestrator run cli -- resume <campaignId>
```

### Automated Tests
- `packages/orchestrator/src/crash-recovery.test.ts`: spawns a real Node child process, triggers `SIGKILL` via an IPC hook inside `confirm_reproduction`, verifies step execution counters persisted on disk, resumes in a new process, and asserts completed steps ran once while the campaign succeeds.

### Engineering Concepts Covered
- At-least-once vs. exactly-once execution semantics in durable workflow engines.
- Why superstep checkpoints require idempotent side effects (Docker teardown before `up`, atomic file renames).
- Stale lock recovery after ungraceful `SIGKILL` (comparing PID liveness / lease timestamps).

---

## Checkpoint 5 — Diagnosis Agent, Headless Tirion Repair & Fresh-Lab Verification

### Goal
Complete the autonomous diagnosis → Tirion repair → independent fresh-lab verification loop inside the Omega workflow.

### Deliverables
- `packages/orchestrator/src/agents/diagnoser.ts`: Omega `agentStep` (`tools: []`) producing a structured `DiagnosisBrief` from persisted `Finding` + bounded source excerpts (`routes/orders.ts`, `migrations/001_init.sql`).
- `packages/orchestrator/src/repair/tirion.ts`:
  - Creates isolated Git worktree (`git worktree add -b secondrun/fix-<id>-attempt-<n>`).
  - Invokes headless Tirion CLI (`tirion --prompt ... --format result-json`) with frozen invariants and diagnosis brief.
  - Captures `stdout` JSON, `stderr` log, and `git diff`.
  - Enforces strict file-scope allowlist (only target app `src/` and `migrations/` may change) + `npm run typecheck`.
- `packages/orchestrator/src/verify/verifier.ts`:
  - Rebuilds target Docker image from the repaired worktree (`docker compose build --no-cache`).
  - Spins up a **fresh** PostgreSQL volume (`down -v && up -d`).
  - Runs the previously failing scenario `3` times (must pass `3/3`) **and** all `isRegression: true` scenarios (sequential retries + distinct-key concurrent orders + insufficient stock).
  - Bounded retry loop (`maxRepairAttempts = 3`) in the Omega workflow graph feeding failure details back to `diagnose_finding` if an attempt fails verification.

### Acceptance Criteria
- [ ] Against the unfixed `POST /orders` bug, the full Omega workflow autonomously:
  1. Detects and reproduces (`3/3`) the duplicate-order + double-deduction bug.
  2. Produces a valid `DiagnosisBrief` citing the non-atomic check-then-insert race.
  3. Invokes Tirion headlessly on an isolated Git worktree and produces a minimal diff (e.g., `UNIQUE` constraint / `ON CONFLICT` + atomic transaction/row lock).
  4. Rejects any out-of-scope edits automatically via deterministic guardrails.
  5. Rebuilds against a fresh DB and passes `3/3` concurrent duplicate bursts **and** distinct-key regression tests.
- [ ] Host credentials (`OPENAI_API_KEY` / model key, `GH_TOKEN`) are verified absent from target container `env`.

### Runnable Commands
```bash
npm --workspace=@secondrun/orchestrator test -- repair-guardrails
OMEGA_MODEL=<vendor>:<model> npm --workspace=@secondrun/orchestrator run cli -- start --manifest scenarios/ecommerce-orders.manifest.json
```

### Automated Tests
- `packages/orchestrator/src/repair/guardrails.test.ts`: verifies scope-allowlist rejects edits to `scenarios/` or `packages/runner/`, catches empty diffs, and parses Tirion `result-json`.
- `packages/orchestrator/src/repair/verify-flow.integration.test.ts`: runs fresh-lab verification against a known-good reference patch commit to verify the verification gate independently of LLM nondeterminism, plus an opt-in live Tirion E2E test (`RUN_LIVE_TIRION=1`).

### Engineering Concepts Covered
- Proper PostgreSQL concurrency fixes: `UNIQUE` constraints + `INSERT ... ON CONFLICT`, single-transaction atomicity, conditional atomic `UPDATE ... WHERE stock >= $1`, and `SELECT ... FOR UPDATE`.
- Why an in-memory Node.js mutex is a weak fix compared to database-enforced invariants (multi-instance scaling).
- Guarding autonomous coding agents with Git worktrees, file allowlists, and fresh-environment re-verification.

---

## Checkpoint 6 — Pull Request Automation, SonarQube Gate & Campaign Reports

### Goal
Turn verified repairs into reviewable, judge-ready engineering artifacts: structured Markdown reports, SonarQube Cloud quality-gate checks, and automated GitHub Pull Requests.

### Deliverables
- `packages/orchestrator/src/report/publisher.ts`:
  - Generates `artifacts/<campaignId>/report.md` containing: frozen invariant table + SHA-256, baseline results, failure counterexample (before/after DB tables), reproduction rate, diagnosis summary, Tirion diff summary, fresh-lab verification matrix, and SonarQube gate status.
  - Checks SonarQube Cloud quality gate status via API (host-only `SONAR_TOKEN`, never logged or checkpointed).
  - Opens a GitHub PR via `gh pr create` when `--open-pr` is passed, attaching the concise report summary and marking PR as draft/review-ready (never auto-merged).

### Acceptance Criteria
- [ ] `report.md` renders cleanly with exact DB before/after counts, frozen SHA-256, git diff, and zero leaked secrets.
- [ ] SonarQube Cloud quality gate passes (`status: "OK"`) on the repository and is queried cleanly by the publisher.
- [ ] Dry-run PR mode (`--open-pr=false`) generates the exact PR body markdown; live mode (`--open-pr=true`) creates a real PR on the repo with verified diff and evidence.

### Runnable Commands
```bash
npm --workspace=@secondrun/orchestrator test -- publisher
npm --workspace=@secondrun/orchestrator run cli -- report <campaignId>
```

### Automated Tests
- `packages/orchestrator/src/report/publisher.test.ts`: verifies report generation completeness, secret-redaction check (ensuring env tokens never appear in report or SQLite), and SonarQube gate response parsing.

### Engineering Concepts Covered
- Auditability and evidence-driven Pull Requests.
- Secret boundary enforcement and credential redaction in logs/artifacts.
- Automated quality gates as a deterministic merge prerequisite alongside behavioral correctness tests.

---

## Checkpoint 7 — Expanded Fault Scenarios & Genuine 6-Hour Overnight Campaign

### Goal
Expand beyond the single duplicate-order race to a multi-scenario correctness suite and execute the **genuine 6+ hour unattended overnight operation** with full verifiable run logs.

### Deliverables
- Expanded scenario runners in `packages/runner/src/scenarios/`:
  1. `concurrent_distinct_keys` (stock oversell race: `stock = 5`, 10 concurrent distinct orders → must never go negative or oversell).
  2. `lost_response_retry` (server commits, simulated response drop / client abort, client retries same key → must return existing order without double-deducting).
  3. `service_restart_retry` (`docker compose kill` + restart mid-burst, wait `/health`, replay idempotency keys → DB state remains consistent).
  4. `same_key_payload_mismatch` (same key with altered quantity → `409 Conflict`, no mutation).
- Seeded defect branches/fixtures in `packages/reference-app` (or configurable defect toggles for lab scenarios) so the overnight suite tests both buggy targets (triggering real diagnose/Tirion-repair/verify cycles) and patched targets (continuous multi-profile concurrency soak verification).
- `packages/orchestrator/src/overnight.ts`:
  - Runs continuous cycles for `--duration-hours 6.5` (with configurable LLM/Tirion budget caps per hour).
  - Includes one scheduled real `SIGKILL`-and-resume cycle mid-run to log live workflow recovery in the 6-hour log.
  - Appends every cycle event to `artifacts/overnight-<id>/run.jsonl` and writes hourly + final `summary.md`.

### Acceptance Criteria
- [ ] All 4 new scenario types have passing Vitest integration tests against real Docker Compose + PostgreSQL.
- [ ] Genuine unattended run executes continuously for **>= 6 hours** (verified by wall-clock timestamps, Docker container lifecycle logs, Postgres snapshot hashes, Omega checkpoint IDs, and Tirion session IDs in `run.jsonl`).
- [ ] Zero fabricated/simulated passes; any genuine failure or timeout during the 6 hours is recorded transparently and handled cleanly without crashing the overnight runner.
- [ ] Total spend stays within configured budget ceiling.

### Runnable Commands
```bash
npm --workspace=@secondrun/runner test
npm --workspace=@secondrun/orchestrator run cli -- overnight \
  --duration-hours 6.5 \
  --max-repairs-per-hour 3 \
  --manifest scenarios/ecommerce-orders.manifest.json
```

### Automated Tests
- `packages/runner/src/scenarios/fault-scenarios.integration.test.ts`: tests oversell detection, lost-response retry, mid-flight container restart recovery, and payload-mismatch conflict.
- `packages/orchestrator/src/overnight.test.ts`: fast 2-cycle test verifying JSONL schema, budget enforcement, and graceful continuation after a failed cycle.

### Engineering Concepts Covered
- Distributed failure modes: lost responses (at-least-once delivery), crash recovery after commit, and client retry semantics.
- Concurrency anomalies beyond duplicate keys: lost updates and check-then-act oversells on shared inventory rows.
- Long-running operational hygiene: resource cleanup (preventing Docker volume/image disk exhaustion over 6 hours), bounded retries, and spend budgets.

---

## Checkpoint 8 — Stretch Dashboard & Hackathon Submission Polish

### Goal
Polish all hackathon deliverables and, *only if CP0–CP7 are complete with time to spare on Dec 22*, add a thin read-only Next.js campaign viewer.

### Deliverables
- **Mandatory (Dec 22–23):**
  - Polished `README.md` with architecture diagram, quickstart, link to public SonarQube Cloud dashboard, link to 6-hour run log summary, and explicit limitations.
  - Curated, sanitized 6-hour run log artifact committed (or linked in release/repo) with zero secrets.
  - Demo video (3–5 minutes) showing: (1) sequential test passing vs. SecondRun detecting concurrent duplicate order in Postgres, (2) invariant approval freeze, (3) `SIGKILL` crash & Omega checkpoint resume, (4) Tirion headless repair + fresh-lab verification + SonarQube green gate + PR, (5) 6-hour overnight run summary.
  - Final SonarQube Cloud scan passing on `main`.
  - Hackathon feedback form & submission completed before **Dec 23, 2026, 11:59 PM IST**.
- **Stretch (Only if ahead of schedule):**
  - `packages/dashboard` (Next.js App Router, read-only): reads `artifacts/secondrun.sqlite` and `artifacts/<campaignId>/` JSON reports to visualize campaign status, checkpoints, before/after DB tables, diffs, and overnight timeline.

### Acceptance Criteria
- [ ] Public GitHub repo has OSI license, complete `README.md`, green CI, green SonarQube Cloud quality gate, and zero secrets (`git log` checked).
- [ ] 6-hour run log is authentic, complete, and readable.
- [ ] Demo video clearly shows live execution (not slides alone).
- [ ] Submission filed ahead of deadline.

### Runnable Commands
```bash
npm run typecheck
npm test
git status
```
