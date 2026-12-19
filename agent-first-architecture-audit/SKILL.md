---
name: agent-first-architecture-audit
description: >-
  Audits a codebase from an agent-first, post-human-ergonomics perspective to
  eliminate "human-DX tax" (bloated frameworks, wrappers, ORMs, utility libraries,
  and convenience infrastructure) in favor of maximum runtime performance, minimal
  bundle size, and lower operational cost. Produces a measured baseline and tiered
  architectural proposal, pauses for explicit user decisions, and then executes
  approved changes behind black-box tests with before/after benchmark proof.
  Use when the user asks to rethink architecture, shrink bundles, strip human-DX
  abstractions, or audit a repo assuming agents write and maintain all code.
  DO NOT trigger for routine feature work, single-file bug fixes, or standard
  in-stack code quality reviews.
---

# Agent-First Architecture & Stack Audit

## Core Principle

Assume **agents write, modify, and ship all code**—humans do not need to hand-author or comfortably read it. Optimize ruthlessly for **runtime efficiency** (latency, bundle size, memory, cold start, infra cost) and **agent verifiability** (strict compilers, static types, deterministic black-box tests), not human keystroke ergonomics.

### Non-Negotiable Guardrails
1. **Measure Before & After:** Never recommend or keep a rewrite based on intuition alone. Every proposal must tie to a measured baseline, and every executed change must prove a real win.
2. **Never Strip Security Primitives:** Do not hand-roll cryptography, authentication/OAuth protocols, JWT verification, TLS, or HTML sanitization just to remove a dependency.
3. **Preserve Agent Feedback Loops:** Keep strict static typing (e.g., strict TypeScript, Rust, Go, SQL schemas), fast compilers/linters, and deterministic tests. Agents rely on these to stay accurate without human review.
4. **Keep Context Locality:** Verbose or low-level code is fine; tangled global state or 5,000-line monoliths that poison agent context windows are not. Keep clean module interfaces.
5. **Mandatory Decision Gate:** Always pause after Phase 2 and let the user choose which tiers and architectural forks to execute.

---

## Phase 0: Baseline Capture & Test Inventory

Before proposing any architectural changes, collect real baseline numbers for the target repository:
1. **Repo & Stack Map:** Identify languages, runtimes, frameworks, package manifests, build configs, and deployment targets (`vercel.json`, `wrangler.*`, `Dockerfile`, Terraform, etc.).
2. **Quantitative Baseline** (capture all that apply to the stack):
   - Production client bundle size (raw + gzip/brotli, largest chunks, top dependencies by weight).
   - Server/worker artifact size, dependency count, and cold-start / startup time.
   - Build & typecheck duration.
   - Runtime latency / memory / Core Web Vitals (if locally runnable or measurable).
3. **Black-Box Test Inventory:** Check what integration, API, or E2E tests exist and how fast they run. Flag any critical user flow or endpoint that lacks black-box test coverage—these **must** be locked with tests before any Tier 2/3 rewrite.

Record results using the **Baseline Snapshot** format in [`./references/report-schema.md`](./references/report-schema.md).

---

## Phase 1: Parallel "Human-DX Tax" Teardown

Audit every layer of the stack against one question:
> *"Does this package, abstraction, framework, or infrastructure layer exist for runtime correctness/performance, or only to save a human keystrokes and mental load?"*

Consult [`./references/teardown-playbook.md`](./references/teardown-playbook.md) for specific patterns to evaluate. For medium or large repositories, fan out read-only reconnaissance across isolated `research` subagents (`Model: 'flash'`) scoped by domain:
- **Client & Styling Scout** *(if frontend exists)*: Heavy client dependencies, VDOM/hydration necessity, CSS-in-JS / UI kits vs. native HTML/CSS primitives, polyfills, dead client code.
- **Backend & Data Scout** *(if backend/DB exists)*: ORM overhead vs. raw parameterized SQL, serialization/validation bloat, interpreted hot paths replaceable by compiled code/WASM, unnecessary indirection layers.
- **Infra & Build Scout**: Over-engineered hosting/compute, container bloat, multi-hop proxies, redundant build toolchains, serverless vs. edge vs. single-binary tradeoffs.

Each scout must report concrete evidence (file paths, package names, measured bytes/overhead) rather than generic advice.

---

## Phase 2: Tiered Proposal & User Decision Gate (STOP HERE)

Synthesize Phase 1 findings into a clear, decision-ready plan following [`./references/report-schema.md`](./references/report-schema.md). Write for a **product/architecture decision-maker who does not want to decode raw implementation details**—lead with plain-English options, clear recommendations, real-world effects, and honest tradeoffs.

Structure the proposal as:
1. **Recommended Paths (2–3 Presets):** Offer clear high-level choices (e.g., *Quick Wins Only*, *Recommended Balanced Rethink*, *Full Zero-Framework Overhaul*), state **which path you recommend and why**, and summarize the combined impact of each.
2. **Tiered Breakdown (Tier 1 / Tier 2 / Tier 3):**
   - **Tier 1 — Surgical / Drop-In (Low Risk, Fast ROI):** Removing convenience dependencies replaceable by native platform APIs or tiny bespoke code; stripping dead abstractions/wrappers; swapping hot ORM queries to raw parameterized SQL.
   - **Tier 2 — Subsystem Replacement (Medium Risk, High Impact):** Replacing client frameworks on static/content routes with static HTML + native primitives/vanilla JS; collapsing CSS-in-JS or UI kits into native CSS; compiling CPU hot paths to WASM/Rust/Go.
   - **Tier 3 — Full Architecture / Runtime / Infra Rethink (High Risk, Transformative):** Language or runtime migrations, collapsing microservices into a single compiled binary, moving compute to edge/static + CDN, or replacing managed wrappers with direct infrastructure.
3. **Plain-English Rationale for Every Item:** Never rely on a dense table alone. For every proposed change, clearly explain:
   - **Why:** What the current stack piece is actually costing (page load, cold start, build time, infra cost, complexity).
   - **Effect:** What measurably improves for end users, deployments, or agent speed (baseline → projected gain).
   - **Tradeoffs & Risks:** What you give up, what could break, reversibility, and any impact on agent verifiability (types, tests, ecosystem).
   - **Verdict:** Explicit `Recommended`, `Optional`, or `Skip for now` tag with a 1-sentence reason.

### Mandatory User Check-In
**STOP before modifying any code.** Present the concise summary of the presets and key tradeoffs directly in chat (linking to the full plan artifact if long), then let the user decide using `ask_question` when discrete forks exist:
1. Which **Preset** (or custom mix of item IDs) to execute.
2. Any **architectural forks** where two valid paths exist (explaining the tradeoff of each option right in the prompt).
3. Whether to execute in a **new git branch** (recommended for Tier 2/3) or on the current branch.

---

## Phase 3: Test-Locked Execution & Benchmark Proof

Only execute items explicitly approved by the user, in order from lowest risk to highest risk (Tier 1 → Tier 2 → Tier 3):

1. **Workspace Isolation:**
   - For Tier 2/3 changes (or dirty working trees), create a dedicated git branch—or delegate to subagents with `Workspace: 'share'` / `'branch'`—so the user's main branch stays clean.
2. **Lock Behavior First:**
   - Before replacing a dependency, framework, or subsystem, verify that black-box tests cover its observable behavior (HTTP responses, DOM/accessibility behavior, DB state, CLI output). If coverage is missing, write and pass those characterization tests *first*.
3. **Execute Incrementally:**
   - Implement one approved item (or cohesive non-overlapping group) at a time.
   - Maintain strict type checking and compiler gates throughout.
   - If working on frontend primitives, activate `modern-web-guidance` (if available) to ensure native HTML/CSS/JS replacements follow current baseline standards.
4. **Verify & Benchmark Gate:**
   - Run the full test suite and typechecker.
   - Re-run the exact **Phase 0 baseline measurements** affected by the change.
   - **Rollback Rule:** If tests fail after 3 targeted fix attempts, *or* if benchmarks show regression / negligible gain relative to complexity added, revert that item cleanly and report the exact measurement to the user.
5. **Final Before/After Proof Report:**
   - Present the **Before/After Verification Table** from [`./references/report-schema.md`](./references/report-schema.md) showing exact deltas (bytes, ms, dependency count, build time) and confirming all tests pass.
