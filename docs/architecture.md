# SecondRun — Architecture & Product Plan

> **Status:** Planning baseline (pre-implementation)  
> **Target Event:** WeMakeDevs Night Shift Hackathon (Deadline: December 23, 2026, 11:59 PM IST)  
> **Primary Stack:** Node.js 22.18+, TypeScript, Fastify, PostgreSQL, Docker Compose, Vitest, Omega (`@future-agi/omega-core`), Tirion CLI, SonarQube Cloud, SQLite (`node:sqlite`)

---

## 1. Product Requirements & MVP Boundaries

### 1.1 Problem Statement
Backend services routinely pass unit and sequential integration tests while harboring state-corruption bugs under real production failure modes: duplicate client retries, concurrent requests sharing an idempotency key, lost HTTP responses after a database commit, and mid-flight service restarts.

**SecondRun** is an autonomous backend correctness testing and verified-repair platform. Given a target backend repository and a developer-approved specification of operations and business invariants, SecondRun:
1. Spins up the target application and its PostgreSQL database in an isolated Docker Compose lab with synthetic seed data.
2. Runs deterministic concurrency, retry, and fault-injection scenarios against live HTTP endpoints.
3. Evaluates business invariants deterministically by inspecting **authoritative database state** (never relying on HTTP status codes or LLM judgment alone).
4. Confirms deterministic reproduction of any violated invariant.
5. Uses an Omega-orchestrated diagnosis agent and **Tirion** (headless coding agent) on an isolated Git branch to author a targeted repair.
6. Rebuilds the application from the repaired branch against a **fresh** PostgreSQL database and verifies both the failing scenario and normal/distinct-key regression behavior.
7. Runs **SonarQube Cloud** quality checks and emits a reviewable Pull Request plus a complete, auditable evidence report.

### 1.2 MVP Boundaries (Due December 23, 2026)

To stay realistic for a solo developer within a 5-day hackathon window, scope is strictly partitioned into **MVP**, **Stretch**, and **Explicit Non-Goals**.

| Category | Scope |
|---|---|
| **MVP (Must Ship)** | - **Reference target app:** Fastify + PostgreSQL e-commerce service (`POST /orders`, `GET /orders`, `GET /inventory/:sku`, `GET /health`) with realistic seeded concurrency/idempotency/fault bugs (starting with non-atomic check-then-insert on `POST /orders`, plus stock-oversell / lost-response / restart-safety scenarios).<br>- **Isolated lab manager:** Deterministic Docker Compose lifecycle (`up`, health wait, DB seed/reset, fault injection via container restart/network abort, `down -v` fresh teardown).<br>- **Deterministic scenario runner & DB inspector:** Concurrent barrier bursts, sequential replays, distinct-key regression tests, lost-response retries, and direct PostgreSQL state assertions.<br>- **Invariant approval & freeze gate:** Developer reviews and approves invariants; SHA-256 digest is frozen before any repair runs.<br>- **Omega durable workflow orchestrator:** Multi-step campaign graph using `@future-agi/omega-core` with `SqliteWorkflowRunStore` + `createWorkflowCheckpointer` supporting `SIGKILL` interruption and clean resumption.<br>- **Diagnosis + Tirion repair loop:** Omega `agentStep` diagnoses persisted evidence; deterministic tool step invokes Tirion CLI headlessly on an isolated Git branch/worktree (bounded retry attempts).<br>- **Independent fresh-lab verification:** Rebuilds target container from repaired branch + fresh Postgres volume; verifies original bug is gone AND distinct-key/normal behavior is preserved.<br>- **SonarQube Cloud integration:** Passing quality gate on SecondRun and verification check for repaired branches.<br>- **PR & evidence output:** Structured JSON/Markdown campaign report + `gh pr create` (host-side credentials only).<br>- **6-hour genuine unattended campaign:** Continuous multi-scenario overnight sweep writing append-only JSONL run logs and periodic summaries without synthetic sleeps or faked results. |
| **Stretch (Only if MVP is green by Dec 22)** | - **Next.js read-only dashboard:** Displays campaign timeline, checkpoints, findings, before/after DB diffs, Tirion repair diffs, and 6-hour run metrics from SQLite + JSON artifacts.<br>- **Second target app / endpoint:** E.g., `POST /payments/refund` or `POST /wallets/transfer` demonstrating transfer conservation under concurrency. |
| **Explicit Non-Goals (Out of Scope)** | - Testing production or staging environments (isolated local Docker labs only).<br>- Automatic discovery of arbitrary codebases without an operation/invariant manifest.<br>- Multi-tenant SaaS hosting, auth, billing, or distributed Kubernetes orchestration.<br>- Non-PostgreSQL databases (MySQL, MongoDB, Redis-backed app state) in MVP.<br>- Using an LLM as the pass/fail oracle.<br>- Auto-merging Pull Requests without human review. |

### 1.3 Hackathon Requirements Mapping

| Night Shift Requirement | How SecondRun Satisfies It |
|---|---|
| **Tirion as primary coding tool** | 1. Used as the developer's primary coding agent while building SecondRun.<br>2. Invoked programmatically via headless CLI (`tirion --prompt ... --format result-json`) as the automated repair engine inside SecondRun's Omega workflow. |
| **Omega for agent orchestration** | `@future-agi/omega-core` drives the durable campaign workflow (`defineWorkflow`, `toolStep`, `agentStep`, `approvalStep`, `decisionStep`) backed by `SqliteWorkflowRunStore` and `createWorkflowCheckpointer`. |
| **Passing SonarQube quality gate** | Public repo connected to SonarQube Cloud with CI scanning and a pre-PR quality gate check; zero committed secrets; open-source license (Apache-2.0 or MIT). |
| **>= 6 hours genuine unattended operation** | Overnight campaign runner executes real multi-scenario test/reproduce/diagnose/repair/verify cycles across defect profiles, load levels, and fault injections, emitting timestamped JSONL audit logs and artifacts. |
| **Recovery from an interrupted workflow** | Demonstrated both by an automated `SIGKILL` recovery test and a live demo: killing the orchestrator mid-campaign and restarting on the same `threadId` resumes from the last saved SQLite checkpoint without re-running completed supersteps. |

---

## 2. High-Level Architecture & Component Responsibilities

### 2.1 Trust Boundary & System Diagram

A core architectural rule (Engineering Principle 9) is **strict separation between the Control Plane and the Isolated Target Lab**. Credentials (`GH_TOKEN`, LLM keys, `SONAR_TOKEN`, Tirion config) exist **only** in the host Control Plane and are never passed to the target application container or persisted inside Omega workflow checkpoints.

```mermaid
flowchart TB
    subgraph Operator["Operator / Developer"]
        CLI["SecondRun CLI (start / approve / resume / overnight)"]
    end

    subgraph ControlPlane["Control Plane (Host Process — Holds Credentials & Tools)"]
        Orch["Omega Workflow Orchestrator (@future-agi/omega-core)"]
        Store[("SQLite Campaign & Checkpoint Store (node:sqlite)")]
        Artifacts[("Evidence & Audit Artifacts (artifacts/<campaignId>/)")]

        subgraph DeterministicCore["Deterministic Execution Engine (Zero LLM Involvement)"]
            LabMgr["Lab Manager (Docker Compose + Seed/Reset)"]
            Runner["Scenario Runner (Concurrent Bursts / Retries / Faults)"]
            Inspector["DB State Inspector (pg direct read-only queries)"]
            Eval["Invariant Evaluator (SHA-256 Frozen Spec -> PASS/FAIL)"]
            GitOps["Git & PR Adapter (Worktree, Diff, gh CLI, Sonar Gate)"]
        end

        subgraph AIAssisted["LLM-Assisted Components (Advisory / Repair Only)"]
            DiagAgent["Diagnosis Agent (Omega agentStep)"]
            TirionAdapter["Tirion Repair Adapter (tirion --prompt --format result-json)"]
        end
    end

    subgraph IsolatedLab["Isolated Lab (Docker Network — Zero Host Secrets, Synthetic Data Only)"]
        TargetApp["Reference Target App (Fastify + TypeScript)"]
        TargetDB[("PostgreSQL (Fresh Volume per Run)")]
        TargetApp --> TargetDB
    end

    CLI --> Orch
    Orch <--> Store
    Orch --> Artifacts
    Orch --> LabMgr
    Orch --> Runner
    Orch --> Inspector
    Orch --> Eval
    Orch --> DiagAgent
    Orch --> TirionAdapter
    Orch --> GitOps

    LabMgr -- "docker compose up/down/restart" --> IsolatedLab
    Runner -- "HTTP requests (bursts / retries)" --> TargetApp
    Inspector -- "SQL state snapshots" --> TargetDB
    TirionAdapter -- "Edits isolated git worktree" --> GitOps
```

### 2.2 Component Responsibilities

| Component | Mode | Responsibility | Inputs | Outputs |
|---|---|---|---|---|
| **CLI (`packages/orchestrator`)** | Deterministic | Starts campaigns, lists/approves pending invariant gates, resumes interrupted campaigns, runs 6-hour overnight sweeps. | CLI args, manifest path, campaign ID | Exit codes, console summaries, artifact paths |
| **Omega Orchestrator (`packages/orchestrator`)** | Durable Workflow | Coordinates the campaign state machine as an Omega graph (`defineWorkflow`), checkpoints every superstep to SQLite, handles approval pauses and `SIGKILL` resume. | `CampaignInput`, frozen invariant approval | `CampaignState`, Omega `WorkflowRunRecord` |
| **Lab Manager (`packages/runner/src/lab`)** | Deterministic | Builds, starts, health-checks, seeds, injects service restarts, and destroys (`down -v`) isolated Docker Compose stacks. | Lab profile, target git ref/worktree path | Live base URL + Postgres DSN (ephemeral ports) |
| **Scenario Runner (`packages/runner/src/scenarios`)** | Deterministic | Executes HTTP workloads: barrier-synchronized concurrent bursts, sequential replays, distinct-key baselines, client-timeout/lost-response retries, and mid-flight container restarts. | `ScenarioSpec`, target base URL | Timestamped `HttpAttemptRecord[]` |
| **DB State Inspector (`packages/runner/src/inspector`)** | Deterministic | Queries PostgreSQL directly before and after scenario execution to capture authoritative table state (`orders`, `products`, `idempotency_keys`). | Postgres DSN, scenario keys/SKUs | `DatabaseSnapshot` (pre/post) |
| **Invariant Evaluator (`packages/runner/src/evaluator`)** | Deterministic | Evaluates frozen invariants against `HttpAttemptRecord[]` + `DatabaseSnapshot` using pure functions. Verifies SHA-256 hash matches approved spec before judging. | `FrozenInvariantSet`, `ExecutionEvidence` | `InvariantVerdict[]` (`PASS` / `FAIL` + exact counterexample) |
| **Diagnosis Agent (`packages/orchestrator/src/agents`)** | LLM (`agentStep`, `tools: []`) | Reads persisted evidence + relevant target source files (bounded excerpt) and produces a structured root-cause hypothesis and repair brief. Has **no** write tools and cannot change verdicts. | `Finding`, source excerpts | `DiagnosisBrief` (root cause, suspected files, invariants to satisfy) |
| **Tirion Repair Adapter (`packages/orchestrator/src/repair`)** | Headless Coding Agent (`toolStep`) | Creates an isolated Git branch/worktree, runs `tirion --prompt ... --format result-json` with a strict repair brief and frozen invariants, captures diff and exit metadata, enforces file-scope guardrails (cannot edit test specs or invariants). | `DiagnosisBrief`, `FrozenInvariantSet`, worktree path | `RepairAttempt` (branch, git diff, Tirion JSON result) |
| **Verification & Quality Gate (`packages/orchestrator/src/verify`)** | Deterministic | Rebuilds the target Docker image from the repaired worktree, provisions a **fresh** Postgres DB, runs both the failing scenario (N times) and regression suite, and checks SonarQube quality gate. | Repaired worktree, `FrozenInvariantSet`, scenarios | `VerificationReport` (`VERIFIED` / `REJECTED`) |
| **Evidence & PR Publisher (`packages/orchestrator/src/report`)** | Deterministic | Writes Markdown + JSON campaign reports to `artifacts/<campaignId>/`, records metadata in SQLite, and optionally opens a PR via `gh pr create`. | `CampaignState`, `Finding`, `VerificationReport` | Report files, optional PR URL |

---

## 3. Verified Omega & Tirion Integration Design

All framework APIs below were verified directly against the official `future-agi/omega` repository (`packages/core` v1.5.0, published to npm as `@future-agi/omega-core`) and Tirion CLI documentation (`tirioncode.com`).

### 3.1 Omega (`@future-agi/omega-core`) APIs Used

> **Package warning from Omega README:** Always install and import `@future-agi/omega-core` (Node.js >= 22.18). Never install `@omega/*` from npm (that scope belongs to an unrelated third party).

- **Workflow definition:**
  - `defineWorkflow({ name, outputNodeId, steps, edges })`
  - Step builders: `inputStep()`, `toolStep(id, toolDef, { arguments, retry, timeout })`, `agentStep(id, agentSpec, { input })`, `approvalStep(id, { approvalId, reason, inputFrom })`, `decisionStep(id, { input })`, `outputStep(id, { inputFrom })`
  - Edge builder: `workflowEdge(source, target, { kind: "branch" | "fallback", condition })`
- **Tool and agent builders:**
  - `tool({ name, description, inputSchema, execute })`
  - `agent({ name, instructions, model, tools: [] })` — explicitly passing `tools: []` enforces a strict zero-tool allowlist on the diagnosis agent so it cannot invoke shell or filesystem tools unexpectedly.
- **Runtime & Provider:**
  - `createOmega({ providers: [createProviderFromModel(model)], tools })`
  - Supports keyless offline testing in CI (mock/echo provider) and real model providers via `OMEGA_MODEL=<vendor>:<model>` + provider env vars.
- **Durable persistence & crash recovery:**
  - `const store = await SqliteWorkflowRunStore.open(dbPath);` (uses Node 22+'s built-in `node:sqlite`, requiring zero native compilation dependencies).
  - `const checkpointer = createWorkflowCheckpointer({ store, maxCheckpoints: Infinity });`
  - `await app.runWorkflow(workflow, input, { threadId: campaignId, checkpointer, onEvent });`
  - `await app.getWorkflowState(campaignId, { checkpointer });` and `await app.getWorkflowStateHistory(campaignId, { checkpointer });`
  - **Approval resume semantics:** When a run pauses at `approvalStep`, `app.runWorkflow` returns `status: "waiting"`. A later CLI call invoking `app.runWorkflow(workflow, { approved: true, reason }, { threadId: campaignId, checkpointer })` resumes the same run in place.
  - **Crash (`SIGKILL`) resume semantics:** With default `sync` durability, `createWorkflowCheckpointer` persists each superstep checkpoint to SQLite before the next superstep starts. If the process is killed mid-superstep, the next `app.runWorkflow` on the same `threadId` resumes from the last completed superstep; the interrupted superstep runs again (at-least-once semantics).

### 3.2 Important Omega Constraints Baked Into Our Design

1. **At-least-once superstep re-execution on crash:** Because a killed superstep re-runs on resume, every SecondRun `toolStep` must be **idempotent**:
   - Lab provisioning steps always execute `docker compose down -v` (or uniquely scoped project names) before `up`.
   - Scenario execution writes evidence keyed by `(campaignId, phase, attemptIndex)` using atomic temp-file + `rename`.
   - Repair branch creation checks if the repair worktree/branch already exists and resets cleanly to base commit before re-invoking Tirion.
2. **Plaintext SQLite run stores:** Omega's `SqliteWorkflowRunStore` stores step inputs and outputs unencrypted. Therefore, SecondRun **never** passes tokens (`GH_TOKEN`, `SONAR_TOKEN`, model API keys) through workflow inputs or tool outputs—only file paths, artifact IDs, and sanitized summaries.
3. **Single-process thread ownership:** Omega's thread checkpointer warns that calling the same `threadId` concurrently from two processes can double-run a step. SecondRun enforces a local campaign lockfile (`artifacts/<campaignId>/.lock`) alongside SQLite state.

### 3.3 Tirion CLI Headless Repair Invocation

SecondRun invokes Tirion inside a deterministic `toolStep` (`run_tirion_repair`) operating strictly inside a clean Git worktree of the target repo:

```bash
tirion --prompt "<structured repair brief with frozen invariants and counterexample>" \
  --format result-json
```

- `cwd` is set to the isolated Git worktree for that repair attempt.
- `stdout` yields structured JSON (`final_text`, `exit_classification`, `session_id`, `usage`), saved as an evidence artifact.
- `stderr` (progress/cost telemetry) is captured to `artifacts/<campaignId>/tirion-attempt-<n>.stderr.log`.
- **Post-Tirion deterministic guardrails (before verification):**
  1. `git status --porcelain` verifies at least one allowed source file changed.
  2. Diff allowlist check rejects any edit touching test harnesses, SecondRun invariant specs, or Docker/CI config outside `packages/reference-app/src/` and `packages/reference-app/migrations/`.
  3. TypeScript type-check (`npm run typecheck`) and unit tests must pass before launching fresh-lab verification.
- *(Note: Exact CLI flags will be verified via `tirion --help` during Checkpoint 0 since Tirion is in active beta.)*

---

## 4. Execution Flow for a Complete Test Campaign

### 4.1 Single-Campaign State Machine (Omega Workflow Graph)

```mermaid
flowchart TD
    S0(["inputStep: CampaignInput"]) --> S1["toolStep: load_and_hash_manifest"]
    S1 --> S2{"approvalStep: approve_invariants\n(Developer reviews & freezes SHA-256)"}
    S2 -- "approved == false" --> Abort(["outputStep: aborted"])
    S2 -- "approved == true" --> S3["toolStep: baseline_and_defect_probe\n(Fresh Lab -> Baseline -> Fault/Concurrency Scenarios -> DB Inspect)"]
    S3 --> D1{"decisionStep: defects_found?"}
    D1 -- "no defects" --> Clean(["outputStep: clean_report"])
    D1 -- "defects found" --> S4["toolStep: confirm_reproduction\n(Fresh Lab x3 runs -> Deterministic Repro Check)"]
    S4 --> D2{"decisionStep: reproduced?"}
    D2 -- "flaky / not reproduced" --> Unrepro(["outputStep: inconclusive_report"])
    D2 -- "reproduced (>= threshold)" --> S5["agentStep: diagnose_finding\n(LLM, tools: [] -> Root Cause Brief)"]
    S5 --> S6["toolStep: run_tirion_repair\n(Isolated Git Worktree + Tirion CLI + Scope Guard)"]
    S6 --> S7["toolStep: verify_repair_fresh_lab\n(Rebuild Image + Fresh Postgres + Bug Re-test + Regression Suite)"]
    S7 --> D3{"decisionStep: verified?"}
    D3 -- "failed & attempts < max" --> S5
    D3 -- "failed & attempts >= max" --> Unfixed(["outputStep: repair_failed_report"])
    D3 -- "verified == true" --> S8["toolStep: quality_and_publish\n(SonarQube Check + Markdown/JSON Report + Optional gh PR)"]
    S8 --> Done(["outputStep: verified_and_published"])
```

### 4.2 Step-by-Step Lifecycle Walkthrough

1. **Manifest Load & Digest Calculation (`load_and_hash_manifest`)**  
   Reads the target's `operations`, `scenarios`, and `invariants` JSON/TS manifest, validates schemas, computes `invariantsSha256`, and writes the candidate spec to `artifacts/<campaignId>/invariants.candidate.json`.
2. **Developer Invariant Approval & Freeze (`approve_invariants`)**  
   Omega `approvalStep` pauses the workflow (`status: "waiting"`). The developer inspects the invariants and approves via CLI (`secondrun approve <campaignId>`). Upon approval, the spec and its `invariantsSha256` are written to `invariants.frozen.json`. Every downstream evaluator re-hashes and compares against this frozen digest. (For unattended overnight runs, pre-approved invariant bundles signed with their frozen SHA-256 can be supplied explicitly at launch.)
3. **Baseline & Defect Probe (`baseline_and_defect_probe`)**  
   - Tears down any leftover lab state (`docker compose -p <project> down -v`), starts fresh Postgres + Fastify container, waits for `/health`.
   - Seeds synthetic inventory (e.g., `SKU-WIDGET-01`, `stock = 10`).
   - Runs **baseline normal/distinct-key scenarios** first to prove the app is healthy and distinct keys work normally.
   - Resets DB to clean seed, runs **adversarial scenarios** (e.g., 10 concurrent `POST /orders` with identical `Idempotency-Key` via barrier synchronization).
   - Queries PostgreSQL directly for exact order rows, idempotency rows, and remaining inventory.
   - Evaluates frozen invariants deterministically and persists `ExecutionEvidence` + `Finding[]`.
4. **Deterministic Reproduction (`confirm_reproduction`)**  
   For each candidate finding, runs the failing scenario `reproRuns` times (default `3`) against fresh DB states. A finding is only promoted to `CONFIRMED` if it fails at least `reproThreshold` times (default `3/3`, or `>= 2/3` when configured for timing-sensitive races) with the exact same violated invariant ID.
5. **Root-Cause Diagnosis (`diagnose_finding`)**  
   Omega `agentStep` (strictly `tools: []`) receives the structured `Finding`, HTTP trace summary, pre/post DB diff, and bounded source excerpts from the target endpoint/repository. Outputs a structured `DiagnosisBrief` (root cause, concurrency/DB mechanism, recommended atomic SQL/transaction fix).
6. **Isolated Repair via Tirion (`run_tirion_repair`)**  
   Creates a clean Git worktree on branch `secondrun/fix-<campaignId>-attempt-<n>`, passes `DiagnosisBrief` + `FrozenInvariantSet` to `tirion --prompt ... --format result-json`, captures the git diff, and enforces file-scope + typecheck guardrails.
7. **Fresh-Lab Verification (`verify_repair_fresh_lab`)**  
   Builds a **brand-new Docker image** from the repaired worktree, starts a **fresh PostgreSQL volume** (`down -v && up -d --build`), and runs:
   - The previously failing adversarial scenario `3` times (must pass `3/3`).
   - The full regression suite (sequential retries, distinct idempotency keys creating independent orders, insufficient stock rejection, concurrent distinct-key oversell prevention).
   - If verification fails and `attempt < maxRepairAttempts` (default `3`), feeds the new failure evidence back to `diagnose_finding` for the next attempt.
8. **SonarQube Quality Gate & Publication (`quality_and_publish`)**  
   Runs tests/coverage, verifies SonarQube Cloud quality gate status, writes `artifacts/<campaignId>/report.md` and `campaign.json`, and (when `--open-pr` is enabled) pushes the verified branch and opens a PR via `gh pr create` with full before/after evidence.

### 4.3 Designing the Genuine 6-Hour Unattended Overnight Run

To satisfy the hackathon's 6-hour autonomous operation requirement **honestly** (Principle 11: no fake sleeps or simulated passes), SecondRun runs an **Overnight Verification Suite** composed of real, finite work cycles over a catalog of seeded defect scenarios and stress profiles:
- **Catalog of real backend failure scenarios (4+ defect profiles on the reference app):**
  1. `duplicate-order-race`: Non-atomic check-then-insert on `POST /orders` under concurrent identical idempotency keys.
  2. `inventory-oversell-race`: Concurrent distinct-key orders racing on remaining stock (`stock = 5`, 10 concurrent distinct requests for qty `1`) causing negative stock or oversold inventory.
  3. `lost-response-retry`: Server commits order and deducts stock, then client connection drops / times out before response arrives; client retries with same idempotency key.
  4. `mid-flight-restart`: `docker compose kill` / restart of the Fastify app during an active burst followed by client retries once `/health` recovers.
  5. `payload-mismatch-conflict`: Same idempotency key replayed with a different SKU or quantity (must reject with `409 Conflict` rather than silently returning or duplicating).
- **Overnight Scheduler Loop (6+ hours):**
  - Continuously executes scheduled campaign cycles across target branches/profiles (including controlled unfixed-defect repair cycles, varying concurrency levels `N = 5, 10, 25, 50`, randomized inter-arrival jitter, regression soak tests against repaired branches, and one scheduled mid-campaign crash-and-resume check).
  - Every cycle writes append-only structured records to `artifacts/overnight-<runId>/run.jsonl` (timestamps, cycle ID, scenario, Docker container IDs, HTTP stats, DB snapshots, verdict, Tirion session ID/diff hash if repaired, Sonar gate status) plus an hourly rollup summary.
  - Hard spend and time guardrails cap total LLM/Tirion calls per hour so the 6-hour run stays safe and cost-bounded while continuously exercising real Docker labs and PostgreSQL state inspections.

---

## 5. Repository Structure

Kept flat and modular using **npm workspaces** (Node.js 22.18+, zero extra monorepo tooling like Turborepo/Nx needed):

```text
secondrun/
├── package.json                      # Root npm workspace & convenience scripts
├── tsconfig.base.json                # Shared strict TypeScript config (ESM, Node22)
├── vitest.config.ts                  # Unified Vitest runner config
├── sonar-project.properties          # SonarQube Cloud project configuration
├── LICENSE                           # Apache-2.0 or MIT (required by hackathon)
├── README.md                         # Setup, architecture overview, demo & submission links
├── .github/
│   └── workflows/
│       └── ci.yml                    # Typecheck, Vitest, SonarQube Cloud scan
├── docs/
│   ├── architecture.md               # This document
│   ├── roadmap.md                    # Incremental checkpoints (CP0–CP8) & acceptance criteria
│   └── engineering-notes.md          # Concurrency, Postgres guarantees, Omega durability, risks
├── lab/
│   └── docker-compose.yml            # Isolated Postgres + Reference App stack (project-scoped)
├── scenarios/
│   └── ecommerce-orders.manifest.json # Operations, scenarios & invariants manifest
├── packages/
│   ├── shared/                       # Pure TypeScript data models, schemas, SHA-256 canonicalizer
│   │   ├── package.json
│   │   └── src/
│   │       ├── types.ts              # Operation, Scenario, Invariant, Finding, CampaignState
│   │       ├── hash.ts               # Canonical JSON + SHA-256 invariant freezing
│   │       └── index.ts
│   ├── reference-app/                # Target Fastify + PostgreSQL e-commerce backend
│   │   ├── package.json
│   │   ├── Dockerfile
│   │   ├── migrations/
│   │   │   └── 001_init.sql          # products, orders, idempotency_keys tables
│   │   └── src/
│   │       ├── server.ts             # Fastify app bootstrap & /health
│   │       ├── db.ts                 # pg Pool configuration
│   │       ├── routes/orders.ts      # POST /orders, GET /orders, GET /inventory/:sku
│   │       └── seed.ts               # Deterministic synthetic data seeder
│   ├── runner/                       # 100% deterministic lab, workload, inspector & evaluator
│   │   ├── package.json
│   │   └── src/
│   │       ├── lab/docker-lab.ts     # Docker Compose up/health/reset/restart/down -v
│   │       ├── scenarios/executor.ts # Barrier burst, retry, lost-response, distinct-key runners
│   │       ├── inspector/pg-inspector.ts # Direct PostgreSQL pre/post snapshot queries
│   │       ├── evaluator/invariants.ts   # Pure deterministic PASS/FAIL invariant functions
│   │       └── cli.ts                # Standalone vertical-slice runner CLI
│   └── orchestrator/                 # Omega durable workflow, diagnosis agent, Tirion & PR
│       ├── package.json
│       └── src/
│           ├── workflow.ts           # Omega defineWorkflow graph & step bindings
│           ├── agents/diagnoser.ts   # Omega agent (tools: []) for root-cause brief
│           ├── repair/tirion.ts      # Git worktree + headless Tirion CLI + diff guardrails
│           ├── verify/verifier.ts    # Fresh-lab rebuild + regression + SonarQube check
│           ├── report/publisher.ts   # Markdown/JSON evidence reports + gh pr create
│           ├── store/campaign-db.ts  # SQLite campaign index (alongside Omega run store)
│           ├── overnight.ts          # 6-hour unattended sweep scheduler & JSONL logger
│           └── cli.ts                # secondrun start | approve | resume | status | overnight
└── artifacts/                        # Git-ignored runtime outputs (checkpoints, logs, reports)
    └── .gitkeep
```

---

## 6. Data Models

All domain entities live in `packages/shared/src/types.ts` as plain, serializable JSON-safe TypeScript interfaces (compatible with both Omega workflow checkpoints and SQLite storage).

### 6.1 Operation Specification (`OperationSpec`)

```ts
export interface OperationSpec {
  id: string;                         // e.g. "create-order"
  method: "POST" | "PUT" | "PATCH" | "DELETE";
  path: string;                       // e.g. "/orders"
  idempotencyHeader: string;          // e.g. "Idempotency-Key"
  requestSchema: {
    sku: string;
    quantity: number;
    customerId: string;
  };
  expectedSuccessStatuses: number[];  // e.g. [200, 201]
  expectedConflictStatuses: number[]; // e.g. [409]
}
```

### 6.2 Scenario Specification (`ScenarioSpec`)

```ts
export type ScenarioKind =
  | "sequential_baseline"       // Distinct keys sent one-by-one (normal behavior)
  | "sequential_duplicate_retry"// Same key retried sequentially
  | "concurrent_same_key"       // N barrier-synchronized requests sharing 1 key
  | "concurrent_distinct_keys"  // N concurrent requests with distinct keys (oversell / regression)
  | "lost_response_retry"       // Abort client socket / timeout mid-request, then retry same key
  | "service_restart_retry"     // Restart app container mid-flight, wait /health, retry same key
  | "same_key_payload_mismatch";// Replay same key with altered quantity/sku

export interface ScenarioSpec {
  id: string;
  name: string;
  operationId: string;
  kind: ScenarioKind;
  isRegression: boolean;              // True for scenarios that must ALWAYS pass
  seed: {
    sku: string;
    initialStock: number;
  };
  workload: {
    concurrency: number;              // e.g. 10 for burst, 1 for sequential
    requestCount: number;
    quantityPerRequest: number;
    jitterMs?: number;                // Optional randomized launch jitter for soak tests
    timeoutMs?: number;               // Used for lost_response_retry
  };
  invariantIds: string[];             // Subset of frozen invariants to evaluate
}
```

### 6.3 Invariant Specification & Frozen Snapshot (`InvariantSpec` / `FrozenInvariantSet`)

```ts
export type InvariantRuleId =
  | "EXACTLY_ONE_ORDER_PER_KEY"       // For a given key, COUNT(orders) == 1
  | "INVENTORY_DEDUCTED_EXACTLY_ONCE" // initialStock - finalStock == committedOrderQty
  | "NO_NEGATIVE_INVENTORY"           // finalStock >= 0
  | "DISTINCT_KEYS_INDEPENDENT"       // K distinct valid keys (within stock) create K orders
  | "CONFLICT_ON_PAYLOAD_MISMATCH"    // Reusing key with different payload never mutates state
  | "CONSISTENT_REPLAY_RESPONSE";     // Duplicate key returns same orderId as original

export interface InvariantSpec {
  id: InvariantRuleId;
  description: string;
  severity: "critical" | "high";
  params?: Record<string, string | number | boolean>;
}

export interface FrozenInvariantSet {
  version: number;
  approvedBy: string;
  approvedAt: string;                 // ISO-8601 UTC timestamp
  sha256: string;                     // SHA-256 over canonical JSON of `invariants`
  invariants: InvariantSpec[];
}
```

### 6.4 Execution Evidence & Findings (`ExecutionEvidence` / `Finding`)

```ts
export interface HttpAttemptRecord {
  attemptId: string;
  idempotencyKey: string;
  sentAtIso: string;
  durationMs: number;
  statusCode: number | null;          // null on network reset / timeout
  responseBody: unknown;
  networkError?: string;
}

export interface DatabaseSnapshot {
  capturedAtIso: string;
  products: Array<{ sku: string; stock: number }>;
  orders: Array<{
    id: string;
    idempotency_key: string;
    sku: string;
    quantity: number;
    status: string;
  }>;
  idempotencyKeys: Array<{
    key: string;
    order_id: string | null;
    request_hash: string;
  }>;
}

export interface ExecutionEvidence {
  evidenceId: string;
  campaignId: string;
  scenarioId: string;
  phase: "baseline" | "probe" | "repro" | "verify";
  runIndex: number;
  gitCommit: string;
  frozenInvariantsSha256: string;
  httpAttempts: HttpAttemptRecord[];
  dbBefore: DatabaseSnapshot;
  dbAfter: DatabaseSnapshot;
}

export interface InvariantVerdict {
  invariantId: InvariantRuleId;
  passed: boolean;
  expected: string;
  actual: string;
  counterexample?: Record<string, unknown>;
}

export interface Finding {
  findingId: string;
  campaignId: string;
  scenarioId: string;
  status: "CANDIDATE" | "CONFIRMED" | "INCONCLUSIVE" | "VERIFIED_FIXED" | "UNFIXED";
  violatedInvariants: InvariantVerdict[];
  reproductionRate: { failed: number; total: number };
  evidencePaths: string[];
  diagnosis?: {
    summary: string;
    suspectedFiles: string[];
    rootCauseMechanism: string;
    recommendedFix: string;
  };
  repairAttempts: RepairAttempt[];
}

export interface RepairAttempt {
  attemptNumber: number;
  branchName: string;
  baseCommit: string;
  repairedCommit?: string;
  tirionSessionId?: string;
  tirionExitClassification?: string;
  diffPath: string;
  guardrailPassed: boolean;
  guardrailFailureReason?: string;
  verificationPassed: boolean;
  verificationSummaryPath?: string;
  sonarGateStatus?: "OK" | "ERROR" | "SKIPPED";
}
```

### 6.5 Campaign State & SQLite Schema (`CampaignState`)

```ts
export type CampaignStatus =
  | "INITIALIZED"
  | "AWAITING_INVARIANT_APPROVAL"
  | "RUNNING_PROBES"
  | "CONFIRMING_REPRODUCTION"
  | "DIAGNOSING"
  | "REPAIRING"
  | "VERIFYING"
  | "PUBLISHING"
  | "COMPLETED_CLEAN"
  | "COMPLETED_FIXED"
  | "COMPLETED_UNFIXED"
  | "ABORTED"
  | "FAILED";

export interface CampaignState {
  campaignId: string;                 // Also used as Omega `threadId`
  omegaRunId?: string;
  manifestPath: string;
  targetRepoPath: string;
  baseGitCommit: string;
  status: CampaignStatus;
  frozenInvariantsSha256?: string;
  findings: Finding[];
  prUrl?: string;
  reportPath?: string;
  createdAt: string;
  updatedAt: string;
}
```

**SQLite Persistence Layout (`artifacts/secondrun.sqlite`):**
- **Omega-managed tables** (`SqliteWorkflowRunStore.open("artifacts/omega-runs.sqlite")`): stores workflow run records, superstep checkpoints, approval states, and thread indices.
- **SecondRun metadata tables** (`artifacts/secondrun.sqlite`, via `node:sqlite`):
  - `campaigns(campaign_id PRIMARY KEY, status, manifest_path, frozen_sha256, omega_run_id, pr_url, report_path, created_at, updated_at)`
  - `findings(finding_id PRIMARY KEY, campaign_id, scenario_id, status, violated_json, repro_failed, repro_total, created_at)`
  - `repair_attempts(id PRIMARY KEY, finding_id, attempt_no, branch_name, tirion_session_id, verified, sonar_status, created_at)`
  - `overnight_cycles(cycle_id PRIMARY KEY, overnight_run_id, campaign_id, scenario_id, outcome, started_at, finished_at, duration_ms)`

Keeping Omega's run store in its own SQLite file (`omega-runs.sqlite`) avoids any schema collisions with SecondRun's campaign index while keeping everything inspectable with standard SQLite tools.

---

## 7. Smallest End-to-End Vertical Slice (Implement First)

Before touching Omega, Tirion, SonarQube automation, or any UI, we will build and prove the **core deterministic value proposition** end-to-end (Checkpoints 1 & 2):

1. **Buggy Reference App (`packages/reference-app`):**
   - Fastify server with `POST /orders`, `GET /orders`, `GET /inventory/:sku`, `GET /health`.
   - PostgreSQL tables (`products`, `orders`, `idempotency_keys`) **without** a `UNIQUE` constraint on `idempotency_key` and **without** row locking (`FOR UPDATE` / atomic conditional `UPDATE`).
   - Intentional check-then-insert bug:
     1. `SELECT * FROM orders WHERE idempotency_key = $1`
     2. If not found, read `products.stock`, sleep a tiny/realistic async tick or perform a separate `UPDATE products SET stock = stock - $1` and `INSERT INTO orders ...`.
   - Notice: **Sequential duplicate test PASSES**, giving the exact false confidence seen in real codebases.
2. **Isolated Docker Compose Lab (`lab/docker-compose.yml`):**
   - One command brings up PostgreSQL + Fastify, waits for `/health`, and seeds `SKU-WIDGET-01` with `stock = 20`.
3. **Deterministic Runner + DB Inspector + Evaluator (`packages/runner`):**
   - Runs `sequential_duplicate_retry` → **PASSES** (1 order, stock = 19).
   - Resets DB, runs `concurrent_same_key` (`concurrency = 10`, barrier-synchronized) → **FAILS**!
   - Direct PostgreSQL inspection proves `orders_count > 1` (e.g., 4–10 duplicate orders) and `stock < 19` (inventory deducted multiple times).
   - Emits a structured JSON `ExecutionEvidence` + `Finding` artifact.
4. **Why this slice first?**
   - It proves the hardest real-world technical core (real Docker lab + real Postgres race + deterministic SQL-verified detection) in ~1 day with zero LLM/API key dependency.
   - Once this vertical slice is rock-solid, wrapping it in Omega checkpoints (CP3–CP4) and wiring Tirion repair + fresh-lab verification (CP5–CP6) becomes clean, testable composition rather than debugging five systems simultaneously.

---

## 8. Explicit Limitations (Engineering Principle 12)

1. **Isolated Local Labs Only:** SecondRun executes against Docker Compose stacks on a single host. It does not test live distributed multi-region clusters or network partitions across physical hosts.
2. **Manifest-Driven Target Interface:** MVP requires a `scenarios/*.manifest.json` describing target operations, seed assumptions, and invariants. Zero-config auto-discovery of arbitrary codebases is out of scope.
3. **Concurrency Timing Sensitivity:** Concurrency bugs are probabilistic by nature. SecondRun uses barrier synchronization (`Promise.all` with pre-warmed connections) and multi-run confirmation (`3/3`), which makes check-then-insert races reproduce reliably, but subtle microsecond-window races on heavily overloaded hardware may require higher concurrency counts.
4. **Single-Process Workflow Ownership & At-Least-Once Supersteps:** Per `@future-agi/omega-core` limits, checkpoints occur between supersteps (not mid-function), and only one orchestrator process should drive a `threadId` at a time. SecondRun mitigates this with idempotent `toolStep` implementations and a per-campaign lockfile.
5. **Plaintext Checkpoints:** Omega's `SqliteWorkflowRunStore` writes checkpoint payloads in plaintext; secrets are kept strictly out of workflow inputs/outputs.
6. **Tirion CLI Beta Surface:** Tirion is in active beta; exact CLI flag ergonomics and JSON schema fields will be pinned and verified against the installed version in Checkpoint 0.
7. **Repair Scope Guardrails:** MVP restricts automated Tirion edits to the target app's source and SQL migration directories so the repair agent cannot tamper with SecondRun's invariants or test harness.
