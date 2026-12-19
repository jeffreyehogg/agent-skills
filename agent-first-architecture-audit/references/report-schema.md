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

Group proposals into **Tier 1 (Surgical)**, **Tier 2 (Subsystem Replacement)**, and **Tier 3 (Full Rethink)**. Keep descriptions crisp and evidence-backed:

```markdown
### Tier 1 — Surgical / Drop-In (Low Risk)
| ID | Target | Human-DX Tax Identified | Proposed Replacement | Measured Baseline → Projected Gain | Test Prerequisite | Agent Verifiability |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T1-01 | `package.json`, `src/lib/http.ts` | `axios` (14 KB gz) used only for basic JSON GET/POST | Native `fetch` + 25-line typed wrapper | -14 KB gz client bundle | API client contract tests | Preserved (strict TS) |

### Tier 2 — Subsystem Replacement (Medium Risk)
| ID | Target | Human-DX Tax Identified | Proposed Replacement | Measured Baseline → Projected Gain | Test Prerequisite | Agent Verifiability |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T2-01 | `src/db/*` | Prisma runtime + 45 MB query engine on serverless routes | Raw parameterized SQL (`pg`) + generated SQL types | -45 MB artifact, ~120–250ms faster cold start | DB integration tests for all queries | Preserved (`pgtyped`/`sqlc`) |

### Tier 3 — Full Architecture / Runtime / Infra Rethink (High Risk)
| ID | Target | Human-DX Tax Identified | Proposed Replacement | Measured Baseline → Projected Gain | Test Prerequisite | Agent Verifiability |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T3-01 | Entire marketing + docs frontend | Next.js React hydration runtime (~95 KB gz) on static pages | Static HTML + native CSS + View Transitions | -90 KB gz JS, near-instant LCP/INP | Playwright E2E visual & nav tests | Preserved (HTML/CSS/E2E) |
```

Always follow the tables with a short **Decisions Needed** section listing:
- Recommended default batch (e.g., "Approve all Tier 1 + T2-01")
- Any mutually exclusive architectural forks requiring user choice
- Isolation preference (dedicated branch vs. worktree)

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
