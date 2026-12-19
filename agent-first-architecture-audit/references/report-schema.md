# Audit Report & Decision Gate Schemas

Use these compact, consistent formats across Phase 0, Phase 2, and Phase 3 so the user can make fast, data-backed decisions without wading through raw logs.

---

## 1. Phase 0: Baseline Snapshot

```markdown
## Baseline Snapshot
- **Stack:** <languages, frameworks, DB, hosting/infra>
- **Client Bundle:** <raw KB> raw / <gzip or brotli KB> compressed (Top weights: `pkgA` XX KB, `pkgB` YY KB) *(or N/A)*
- **Server / Artifact Size:** <MB or binary size>, <N> prod dependencies
- **Build / Typecheck Time:** <Xs> build, <Ys> typecheck
- **Runtime Metrics:** <cold start / p95 latency / memory / CWV — or "Not measured locally">
- **Black-Box Test Coverage:** <pass/fail count, runtime, and any untested critical paths>
```

---

## 2. Phase 2: Tiered Architectural Proposal (Decision Gate)

Lead with **high-level options and a clear recommendation**, then follow with plain-English **Why / Effect / Tradeoffs** breakdowns per item so the user can make confident decisions without decoding terse table cells.

```markdown
## Executive Recommendation & Options

> **Recommended Path: Option B (Balanced Rethink)** — Cuts client JS by ~70% and removes 30+ dependencies with low regression risk, while keeping interactive routes well-tested and easy for agents to evolve.

| Option | Includes | Expected Effect | Main Tradeoff | Effort / Risk |
| :--- | :--- | :--- | :--- | :--- |
| **Option A — Quick Wins** | `T1-01`, `T1-02` | -35 KB gz JS, -18 deps, faster builds | Keeps framework overhead on static pages | Low / Very safe |
| **Option B — Balanced Rethink (Recommended)** | Option A + `T2-01` | -120 KB gz JS, ~150ms faster load/cold start | Drops ORM convenience; requires DB integration tests first | Medium / Reversible |
| **Option C — Full Zero-Framework Overhaul** | Option B + `T3-01` | Near-zero JS (~5 KB gz), instant static loads | Leaves React/Next ecosystem; future rich interactivity needs bespoke JS or islands | High / Major rewrite |

---

### Tier 1 — Surgical / Drop-In (Low Risk)

#### `T1-01`: Replace `axios` with native `fetch` (`Recommended`)
- **Why:** `axios` (14 KB gz) is only used for 6 standard JSON GET/POST calls in `src/lib/http.ts`; it exists purely for older human ergonomics.
- **Effect:** Drops 14 KB gz from the client bundle and removes 1 runtime dependency with zero behavior change.
- **Tradeoffs & Risks:** None meaningful. Strict TypeScript typing is preserved in a ~25-line native wrapper; easily reversible.
- **Test Prerequisite:** Contract tests covering JSON parsing, error status handling, and timeouts.

### Tier 2 — Subsystem Replacement (Medium Risk)

#### `T2-01`: Replace Prisma runtime on serverless routes with raw parameterized SQL (`Recommended`)
- **Why:** Prisma ships a ~45 MB query engine binary and adds 120–250ms to serverless cold starts, while only 12 straightforward queries run in production.
- **Effect:** Cuts deployment artifact by ~45 MB, trims cold starts by ~150ms+, and makes query plans explicit and tunable.
- **Tradeoffs & Risks:** Loses Prisma's auto-generated migration/query DX; agents will write SQL directly. Mitigated by keeping strict generated SQL types (`pgtyped`/`sqlc`) and locking all 12 queries behind DB integration tests first.

### Tier 3 — Full Architecture / Runtime / Infra Rethink (High Risk)

#### `T3-01`: Replace Next.js React hydration on static pages with Static HTML + Native CSS + View Transitions (`Optional`)
- **Why:** Marketing and portfolio pages ship ~95 KB gz of React hydration JS just to render static content and simple transitions.
- **Effect:** Cuts client JS by ~90 KB gz, delivers near-instant LCP/INP, and eliminates framework upgrade churn.
- **Tradeoffs & Risks:** Gives up React component reuse across static/dynamic pages and framework-managed image/routing plugins. Worth doing if these pages are mostly static; skip if you plan to add heavy client-side interactivity soon.
- **Test Prerequisite:** Playwright visual + navigation + accessibility checks before cutting over.
```

Always finish with a crisp **Decisions Needed** prompt:
- Ask which Option (**A / B / C**, or specific IDs) to proceed with.
- Surface any mutually exclusive forks (e.g., hosting target, keeping vs. dropping a framework) with a 1-line tradeoff for each choice.
- Confirm branch isolation preference.

---

## 3. Phase 3: Before / After Verification Proof

Present after executing approved items:

```markdown
## Execution & Benchmark Proof
- **Branch / Worktree:** `<branch-name>`
- **Items Executed:** `T1-01, T1-02, T2-01`
- **Items Rolled Back / Skipped:** `<ID + reason, or None>`

| Metric | Baseline | After | Delta |
| :--- | :--- | :--- | :--- |
| Client Bundle (gzip) | 184 KB | 62 KB | -66% (-122 KB) |
| Prod Dependencies | 48 | 11 | -37 |
| Build Time | 24.2s | 6.8s | -72% |
| Cold Start / p95 | 410ms | 85ms | -79% |
| Test Suite | 42/42 pass | 56/56 pass | +14 characterization tests, 0 regressions |
```
