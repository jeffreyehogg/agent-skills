# Post-Human-Ergonomics Teardown Playbook

Use this reference during Phase 1 to spot "Human-DX Tax"—dependencies, frameworks, abstractions, and infrastructure chosen primarily to make hand-coding easier or more readable for humans, at the expense of runtime performance, bundle size, or operational cost.

Always **verify with measurements** before proposing a replacement. Some modern DX tools compile away to near-zero runtime cost; only flag what measurably costs bytes, CPU, memory, latency, or infra complexity.

---

## 1. Client Dependencies & Bundle Bloat

| Human-DX Pattern | Why Humans Chose It | Agent-First Alternative | Verify First |
| :--- | :--- | :--- | :--- |
| HTTP wrappers (`axios`, `ky`, `got`) | Shorter syntax, interceptors | Native `fetch` + tiny bespoke typed wrapper (~30 lines) | Confirm no custom Node stream/proxy edge cases |
| Utility grab-bags (`lodash`, `ramda`, `underscore`) | Avoid writing small helpers | Native JS (`Array`, `Object.groupBy`, `structuredClone`) or inline bespoke helpers | Check actual tree-shaken bundle weight |
| Date/time libraries (`moment`, `dayjs`, `date-fns`, `luxon`) | Ergonomic chaining | Native `Intl.DateTimeFormat`, `Intl.RelativeTimeFormat`, `Temporal` (where supported), or tiny bespoke UTC math | Check timezone/i18n requirements |
| Heavy runtime schema validators in client bundles | Ergonomic DSL | Compile-time validation, TypeScript + AOT-compiled validators, or lightweight bespoke guards for client forms | Keep strict server-side input validation |
| State management libraries (`redux`, `mobx`, `zustand`) | Standardized human mental model | Native event targets, URL state, fine-grained signals, or minimal bespoke store (~40 lines) | Ensure no subtle subscription leaks |
| Form libraries (`react-hook-form`, `formik`) | Less boilerplate | Native HTML `<form>`, `FormData`, Constraint Validation API | Check complex multi-step/dynamic field needs |
| Icon packs / animation libraries (`framer-motion`, `gsap` for basic UI) | Quick drop-in polish | Inline SVGs / SVG sprites; native CSS transitions, `@starting-style`, View Transitions, scroll-driven animations | Measure JS KB removed vs. animation fidelity |

---

## 2. Frontend Rendering & Styling

- **VDOM / SPA Hydration Tax:**
  - Audit every route: does it actually need client-side React/Vue/Angular hydration?
  - Content, marketing, docs, dashboards with simple interactions → Static HTML or server-rendered HTML + View Transitions + small vanilla JS / Web Components islands.
  - Highly interactive apps → Evaluate leaner reactive runtimes (Preact/Solid/Svelte/vanilla DOM with fine-grained updates) if hydration/TBT/bundle size is a proven bottleneck.
- **Styling & UI Component Kits:**
  - Runtime CSS-in-JS (`styled-components`, `emotion`) → Zero-runtime native CSS with CSS custom properties, `@layer`, `:has()`, nesting, and container queries.
  - Heavyweight component kits (MUI, AntD, Chakra) → Native HTML primitives (`<dialog>`, Popover API, `<details>`, `<datalist>`) + bespoke lean CSS.
  - Utility CSS (e.g., Tailwind): **Measure before dropping.** Tailwind v4 compiles to minimal CSS; only replace with hand-authored native CSS if it adds measurable build overhead, unused CSS, or DOM bloat.
- **Accessibility Non-Negotiable:** Stripping a UI kit must **never** strip keyboard navigation, focus management, ARIA roles, or contrast. Prefer native semantic HTML elements that give accessibility for free.

---

## 3. Backend, Data Layer & Runtimes

- **ORM & Query Builder Overhead:**
  - Heavy ORMs (`Prisma`, `TypeORM`, `Sequelize`, `SQLAlchemy ORM`, `Mongoose`) add cold-start latency, memory overhead, abstraction leaks, and suboptimal generated SQL.
  - Agent-first alternative: **Raw parameterized SQL** with prepared statements, explicit migrations, and generated/strict static types (e.g., `sqlc`, `pgtyped`, Rust `sqlx`, or typed query wrappers). Agents write exact SQL effortlessly and optimize query plans directly.
- **Enterprise Indirection Layers:**
  - Collapse multi-layer human-chunking abstractions (DI containers, AbstractFactory/Repository/Service/Controller pass-throughs that add zero logic) into direct, flat, well-typed modules.
- **Serialization & IPC:**
  - Replace runtime reflection/decorators (`class-transformer`, `reflect-metadata`, Pydantic v1 hot loops) with AOT-compiled serializers, direct JSON builders, or binary formats (Protobuf/MessagePack/Cap'n Proto) on internal hot paths.
- **Interpreted Runtime Bottlenecks:**
  - CPU-bound, memory-bound, or cold-start-sensitive services in Node.js / Python / Ruby → Evaluate compiling hot paths to **WASM / native extensions** (Tier 2) or rewriting the service in **Rust / Go / Zig** (Tier 3) when profiling shows real CPU/memory/cost savings.

---

## 4. Infrastructure, Build & Deployment Topology

- **Over-Abstracted Hosting & Compute:**
  - Question multi-hop wrappers, heavyweight Docker images (e.g., 1 GB Node base images), or premature microservices/message queues built for human team boundaries.
  - Evaluate: single static compiled binary (distroless/scratch container), edge workers (Cloudflare Workers / edge functions), SQLite/Litestream or embedded replicas for read-heavy workloads, or pure static assets on a CDN.
- **Build & Tooling Bloat:**
  - Strip legacy browser polyfills, redundant transpilation passes (e.g., Babel on top of modern runtimes), and dev-only shims leaking into production artifacts.

---

## 5. Explicit "Do NOT Strip" List

Never propose removing or hand-rolling these purely to cut dependencies:
- **Cryptography, hashing, TLS, password KDFs** (`argon2`, `bcrypt`, Web Crypto, `ring`, etc.)
- **Authentication / OAuth / OIDC / JWT signature verification**
- **HTML / SVG / Markdown sanitization** (e.g., DOMPurify / battle-tested sanitizers)
- **Strict type systems, linters, and schema validators** at trust boundaries
- **Black-box / integration / E2E test harnesses**
