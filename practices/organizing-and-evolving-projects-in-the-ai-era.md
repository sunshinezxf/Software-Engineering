# Organizing and Evolving Software Projects in the Era of AI

> **Core Thesis:** AI has collapsed the cost of *producing syntax*, making *comprehension, verification, architectural coherence, and entropy control* the primary bottlenecks of software engineering. A well-run project in the AI era is no longer just a collection of source files—it is a **self-documenting, deterministically verified harness** designed for both human intuition and stateless machine execution.

---

## 1. The Fundamental Shift: Where the Bottleneck Moved

For decades, translating human intent into working code was slow and expensive. That friction acted as a natural governor on complexity: teams could only accumulate technical debt as fast as humans could type it.

Autonomous coding agents removed that governor. Today, generating thousands of lines of plausible-looking code takes minutes. Without new engineering discipline, teams hit the **AI Productivity Paradox**: individual pull-request velocity spikes, while system-level delivery metrics—change failure rate, architectural stability, incident recovery time, and onboarding speed—quietly degrade.

### The Four-Stage Progression of AI-Assisted Engineering

Software teams typically mature through four levels of abstraction:

1. **Prompt Engineering:** Crafting better conversational instructions in a chat window. Useful for isolated snippets; fails at system scale.
2. **Context Engineering:** Structuring repository knowledge so agents see the exact right constraints, architecture, and domain definitions at the right moment without drowning in noise.
3. **Harness Engineering (`Agent = Model + Harness`):** Wrapping stochastic models in deterministic **feedforward guides** (specs, types, `AGENTS.md`, skills) and **feedback sensors** (fast tests, architectural linters, static analysis) so agents self-correct before humans ever review a diff.
4. **Supervisory (Loop) Engineering:** Operating *on* the loop rather than *in* every line of syntax—designing specifications, governing domain boundaries, auditing verification evidence, and continuously upgrading the harness whenever a failure slips through.

```mermaid
flowchart LR
    Intent["Human Intent & Specs"] --> Guides["Feedforward Guides (AGENTS.md, Types, ADRs)"]
    Guides --> Agent["Coding Agent Execution"]
    Agent --> Sensors["Feedback Sensors (Compiler, Linters, Tests)"]
    Sensors -- "Violation / Failure (Self-Correction Loop)" --> Agent
    Sensors -- "All Checks Green" --> Review["Human Architectural Review"]
    Review -- "Recurring Lesson" --> Guides
```

---

## 2. Part I: Organizing a Project (Static Structure & Context Architecture)

Every modern repository now serves **two fundamentally different readers**:
- **Humans** carry rich cross-session intuition and product empathy, but read code slowly and suffer from review fatigue.
- **AI Agents** read files and run tools rapidly, but start every session with **total amnesia**, have finite effective attention budgets (context rot sets in long before token limits are reached), and faithfully mimic whatever patterns—good or bad—already exist in the repo.

Good project organization optimizes for *both* simultaneously.

### 2.1 Progressive Context Disclosure (`AGENTS.md` as a Map, Not an Encyclopedia)

Early AI adopters made two opposite mistakes: leaving zero machine-readable context in the repo, or dumping 3,000 lines of contradictory rules into fragmented config files (`.cursorrules`, `CLAUDE.md`, `.github/copilot-instructions.md`) that immediately drifted out of sync and polluted every prompt.

**Best practices:**
- **Single Root Entrypoint (`AGENTS.md`):** Maintain one concise, vendor-neutral `AGENTS.md` at the repository root. If specific tools require their own filenames (e.g., `CLAUDE.md`), make them one-line pointers (`@AGENTS.md`) so there is never more than one source of truth.
- **Keep the Root Lean (~100–150 lines):** Every line in root `AGENTS.md` competes for attention on *every* task. Include only universal facts:
  1. One-paragraph system purpose and tech stack.
  2. Top-level directory map and ownership boundaries.
  3. Exact, copy-pasteable commands to build, typecheck, lint, and run a single test file.
  4. Non-negotiable architectural and security invariants.
  5. Pointers to deeper documentation in `docs/`.
- **Hierarchical, Scoped Context:** Place local `AGENTS.md` or `README.md` files inside complex subsystems (e.g., `src/billing/AGENTS.md`, `infra/AGENTS.md`) containing rules relevant *only* when modifying that subtree. Context should load progressively, just in time.

### 2.2 Externalize Institutional Memory Into the Repository (`docs/`)

Knowledge trapped in Slack threads, meeting recordings, Notion pages, or a tech lead's memory is **invisible to an agent** inspecting your codebase—and even when connected via external integrations, out-of-repo docs rarely stay synchronized with git branches.

Treat repo-local Markdown as first-class infrastructure:

- **`docs/ARCHITECTURE.md` & Ubiquitous Glossary:** High-level component topology, trust boundaries, state machines, and a strict domain glossary (one domain concept = one canonical noun across specs, database columns, API schemas, and code). Naming ambiguity ("account" vs. "workspace" vs. "organization" used interchangeably) causes systemic hallucinations.
- **`docs/adr/` (Architecture Decision Records):** **More critical now than ever.** Source code shows *what* exists, never *why* or *what was tried and rejected*. Without ADRs, agents routinely propose "cleanups" that re-introduce subtle race conditions, vendor quirks, or architectural dead-ends your team painfully escaped six months ago.
- **`docs/specs/`:** Structured feature specifications, interface contracts, and active implementation plans.
- **`docs/runbooks/`:** Step-by-step operational and debugging playbooks so humans and agents follow deterministic diagnostic paths during incidents.

### 2.3 Agent-Friendly Codebase Topology

Architectural qualities we always valued in theory—modularity, cohesion, explicit contracts—now carry an immediate, measurable multiplier on agent reliability.

1. **Vertical Domain Slices Over Scattered Horizontal Layers**
   - *Avoid:* Spreading every single feature across `controllers/`, `services/`, `repositories/`, `mappers/`, `dtos/`, and `validators/` at the root. Tracing or editing one behavior forces 10 cross-directory hops and guarantees merge conflicts when multiple developers or subagents work concurrently.
   - *Prefer:* Grouping by bounded domain capability (`src/features/invoicing/{api.ts, service.ts, repository.ts, schema.ts, invoicing.test.ts}`), sharing only genuinely cross-cutting primitives in `src/shared/` or `packages/core/`.
2. **Types and Schemas as Machine-Checked Specifications**
   - Static types (strict TypeScript, Rust, Go, typed Python) and explicit boundary schemas (OpenAPI, Protobuf, Zod, Pydantic) shrink the space of invalid programs an agent can synthesize.
   - Model domain states explicitly using discriminated unions / sum types (*make illegal states unrepresentable*) rather than bags of optional booleans.
3. **Locality of Behavior and Explicitness Over "Magic"**
   - Prefer explicit imports, pure functions, and plain constructor/argument dependency injection over runtime reflection, dynamic metaprogramming, implicit global registries, ambient decorators, or heavy macro magic.
   - Code should be **grep-friendly**: if renaming or tracing a symbol requires executing the runtime in your head, both static analysis tools and LLMs will miss edge cases.
4. **Right-Sized Files (~100–400 Lines) With Narrow Public Surfaces**
   - Avoid 4,000-line "god files" (which exceed read windows, waste context, and invite edit collisions) as well as 15-line pass-through micro-files (which fragment reasoning). Expose clean module entrypoints (`index.ts`, package visibility) and keep internals private.

### 2.4 Codify Workflows Into Deterministic Scripts & Skills

Never rely on an agent re-inventing complex multi-flag shell invocations from memory each session.

- **Canonical One-Command Entrypoints (`scripts/` or `Makefile` / `Justfile`):** Provide idempotent, uniform commands:
  - `./scripts/setup` — bootstrap dependencies and local env deterministically.
  - `./scripts/check` — run formatting, lint, typecheck, architectural boundary checks, and fast unit tests in one shot.
  - `./scripts/test <path>` — run a targeted test file in under a few seconds.
- **Versioned Agent Skills (`.agents/skills/`):** When your project has repeatable multi-step engineering procedures—creating a database migration safely, adding an instrumented API endpoint, triaging performance regressions—package the exact checklist and helper scripts as a version-controlled skill rather than re-typing tribal folklore in chat.

### 2.5 Reference AI-Native Repository Blueprint

```text
project-root/
├── AGENTS.md                        # Concise universal map, commands & hard guardrails
├── README.md                        # Human-facing overview & quickstart
├── docs/
│   ├── ARCHITECTURE.md              # System topology, data flows & domain glossary
│   ├── adr/                         # Architecture Decision Records (why & rejected paths)
│   │   └── 0001-outbox-pattern.md
│   ├── specs/                       # Active & archived feature specifications
│   │   └── 2026-11-usage-billing.md
│   └── runbooks/                    # Operational & debugging procedures
├── .agents/
│   └── skills/                      # Repo-specific reusable agent workflows & scripts
├── scripts/
│   ├── setup                        # Deterministic environment bootstrap
│   ├── check                        # Fast all-in-one lint + typecheck + arch + unit test
│   └── eval                         # Regression evals (if system contains AI components)
├── src/
│   ├── shared/                      # Strictly cross-cutting primitives (auth, logging, db)
│   └── features/                    # Self-contained vertical domain slices
│       ├── billing/
│       │   ├── AGENTS.md            # Optional local invariants (e.g., idempotency rules)
│       │   ├── index.ts             # Explicit public module contract
│       │   ├── schema.ts            # Boundary types & validation
│       │   ├── service.ts           # Pure domain logic
│       │   └── billing.test.ts      # Co-located fast deterministic tests
│       └── notifications/
└── .github/workflows/               # CI enforcing identical ./scripts/check + integration
```

#### Minimal `AGENTS.md` Starter Template

```markdown
# AGENTS.md

## Overview
B2B usage-based billing engine (TypeScript, Node 22, PostgreSQL, Drizzle ORM).

## Essential Commands
- Bootstrap: `./scripts/setup`
- Full local verification (run before finishing any task): `./scripts/check`
- Run single test: `pnpm vitest run <path/to/file.test.ts>`
- DB migration generate: `pnpm db:generate` (never hand-edit generated SQL without updating schema)

## Architecture & Module Boundaries
- `src/features/<domain>/`: Vertical slices. Features may ONLY import another feature's `index.ts`, never its internal files (enforced by `dependency-cruiser`).
- `src/shared/`: Infrastructure primitives. Must never import from `src/features/`.
- Deep context: See `docs/ARCHITECTURE.md` and `docs/adr/` before altering cross-cutting patterns.

## Hard Invariants
- All monetary values use integer minor units (`bigint` cents) + ISO currency code—never `number` floats.
- All external webhook & billing mutations MUST carry an idempotency key.
- Never mock the database in billing ledger tests; use the hermetic test database helper in `src/shared/testing/db.ts`.
```

---

## 3. Part II: Evolving a Project Over Time (Lifecycle, Harnesses & Entropy Control)

Greenfield projects always feel magical with AI. The true test of engineering maturity is **commit #5,000**—preventing architectural drift, duplicated abstractions, and test rot when most code is machine-generated.

### 3.1 Separate "Exploration Mode" From "Production Mode"

Treat casual conversational prompting ("vibe coding") and production engineering as two strictly separate modes:

| Dimension | Exploration Mode (Spikes) | Production Mode (Spec-Driven) |
| :--- | :--- | :--- |
| **Goal** | Answer unknowns fast (UX feel, API quirks, feasibility) | Ship maintainable, auditable, resilient behavior |
| **Where it lives** | Scratchpad directory, throwaway repo, or `spike/*` branch | Mainline feature branches governed by full CI |
| **Primary artifact** | Working demo + lessons learned | Written specification + verified incremental commits |
| **Fate of the code** | **Deleted or quarantined**—never merged directly | Hardened, tested, reviewed, and merged |

> **Golden Rule of Spikes:** Keep the insight; throw away the prototype code. Merging unguided exploratory AI code into production is the fastest path to structural decay.

### 3.2 Specification-Driven Development (`Spec -> Plan -> Slice -> Verify`)

For any non-trivial change, shift human effort **upstream** before code generation begins:

1. **Co-Author the Spec (`docs/specs/`):** Define the problem, explicit non-goals, data models, API/type signatures, failure modes, security constraints, and testable acceptance criteria. Ask an agent to *grill the spec*—surfacing edge cases, race conditions, and underspecified states while changing a decision still costs 30 seconds instead of 3,000 lines of rework.
2. **Generate & Approve the Plan:** Have the agent inspect the codebase and output a concrete execution plan: exact files to create/modify, existing helpers to reuse (preventing duplicate utilities!), migrations needed, and how each step will be verified.
3. **Converge on Interfaces Sequentially, Fan Out on Implementation:** Lock shared types, schemas, and module interfaces *first* in a tiny commit. Once contracts compile, implementation slices (or parallel subagents in isolated git worktrees) can proceed safely without stepping on each other.
4. **Verify Deterministically Before Human Review:** No diff reaches human eyes until `./scripts/check` passes cleanly.

```mermaid
flowchart TD
    Idea["Feature / Change Request"] --> Spec["1. Write & Grill Spec (Contracts, Edge Cases, Non-Goals)"]
    Spec --> Plan["2. Produce Implementation Plan (Files, Reuse, Test Strategy)"]
    Plan --> Contracts["3. Commit Shared Types & Interface Contracts First"]
    Contracts --> Slice["4. Implement Bounded Vertical Slice"]
    Slice --> Check{"5. Deterministic Harness (./scripts/check)"}
    Check -- "Fails" --> Slice
    Check -- "Passes" --> PR["6. Small PR + Verification Evidence"]
```

### 3.3 Build Self-Teaching Feedback Sensors

In Harness Engineering, compiler errors, linter output, and test failures are not merely pass/fail gates—they are **prompts automatically fed back to the agent during its repair loop**.

- **Write Remediation Hints Into Custom Lint & Architecture Rules:**
  - *Weak error:* `Import violation: forbidden dependency.` (The agent guesses randomly or tries to disable the rule.)
  - *Self-teaching error:* `ArchRule[ADR-007]: src/features/orders cannot import src/features/payments/db.ts directly. Import from src/features/payments/index.ts or emit an OrderPlaced domain event.`
- **Enforce Structural Architecture Mechanically:** Use tools like `dependency-cruiser`, ESLint AST selectors, `import-linter`, `ArchUnit`, or `clippy` lints to ban layer violations, raw `process.env` reads outside config modules, unparameterized SQL, or forbidden APIs. Prose rules in `AGENTS.md` are ~90% reliable; AST/compiler rules are **100% reliable**.
- **Optimize Local Feedback Latency (<10 Seconds):** Autonomous loops compound latency. If unit and boundary checks take 5 seconds, an agent can iterate 6 times in 30 seconds and hand you a clean solution. If checks take 12 minutes in remote CI, developers bypass local verification and review broken code.

### 3.4 High-Leverage Testing: Defeating the "Tautological Test" Trap

The single most dangerous failure mode in AI-assisted development is **tautological testing**: asking the same agent in the same context pass to write a feature *and* write unit tests for it, resulting in mock-heavy tests that faithfully assert the buggy code does whatever the buggy code was written to do.

**How to build tests you can actually trust:**
- **Anchor Tests to the Spec, Not the Implementation:** Generate failing acceptance/contract tests directly from the specification *before* writing implementation code (Red-Green TDD), or have a separate verification pass write tests strictly from the public interface and spec without reading private implementation internals. Treat agent edits to existing test assertions during a bugfix or refactor as high-scrutiny changes.
- **Prefer Real Local State Over Heavy Mocking:** Mocks encode assumptions—and AI-generated mocks encode AI hallucinations. Test against real in-memory or ephemeral local instances (SQLite, PGlite, Testcontainers, local S3/queue emulators) and pure functional cores.
- **Invest in Property-Based, Fuzz, and Metamorphic Testing:** One 20-line property test (`fast-check`, `Hypothesis`, `proptest`) checking invariants across 1,000 generated edge-case inputs (empty strings, Unicode, timezone boundaries, concurrent interleavings, round-trip serialization `decode(encode(x)) == x`) catches far more subtle AI logic bugs than 200 lines of happy-path example tests.
- **Golden / Snapshot & Differential Tests:** Ideal for parsers, compilers, query builders, data pipelines, and refactors where legacy vs. new behavior must match byte-for-byte.
- **Evaluation Harnesses for AI Features (`./scripts/eval`):** If your application itself calls LLMs, treat prompts, tool schemas, and retrieval pipelines as versioned code gated by golden evaluation datasets, deterministic graders, and latency/cost budgets.

### 3.5 Reinventing Git Hygiene and Code Review

Human attention is the scarcest resource on an engineering team. Protect it fiercely.

- **Ban "Mega-Diffs":** Just because an agent can produce a 2,500-line PR in ten minutes does not mean a human can safely review 2,500 lines. Review quality collapses past ~300–400 lines of logic change. Split work into small, stacked, single-concern PRs.
- **Separate Mechanical Refactors From Behavioral Changes:** Never mix a file rename / formatting / module extraction commit with subtle business-logic changes in the same PR. Pure refactors can be verified mechanically; behavioral diffs demand deep human focus.
- **Demand Verification Evidence, Not Boilerplate Prose:** Discourage 50-bullet AI-generated PR summaries that restate the diff. Require concrete proof: exact commands executed, test output, benchmark deltas, migration dry-runs, or screenshots/traces of the running app.
- **Review Higher Up the Stack:**
  - *Let machines & review agents audit:* Formatting, naming conventions, null-handling, missing imports, localized bug patterns, and test coverage gaps.
  - *Focus human review on:* Specification fidelity, domain modeling, security/authorization boundaries, backwards compatibility, data migrations, concurrency/failure modes, and **whether the tests actually prove the feature works**.

### 3.6 Active Entropy Control: Fighting the "Broken Windows" Amplifier

LLMs are relentless in-context pattern matchers. In a human-only codebase, one messy module with copy-pasted error handling is an isolated nuisance. In an AI-assisted codebase, **every existing file is a few-shot example for future code generation**. If your repository contains three different ways to validate requests or two half-finished migrations, agents will sample and multiply that inconsistency exponentially.

Keep entropy trending downward through two habits:

1. **The Compounding Harness Loop ("Never Fix Just the Instance")**
   Whenever an agent makes a mistake, misunderstands your architecture, or triggers a human review comment, fix the code *and* upgrade the system so that entire class of error cannot recur:
   - Can the type system make this impossible? -> *Tighten the type.*
   - Can static analysis catch it? -> *Add a custom lint/AST rule with a remediation message.*
   - Was it a hidden historical constraint? -> *Record a 20-line ADR.*
   - Was a workflow command ambiguous? -> *Update `AGENTS.md` or a repo skill.*
   Over months, your repository compounds in reliability—even if you don't switch models.

2. **Scheduled "Codebase Gardening" Loops**
   Because generating new helpers is frictionless, agents frequently invent near-duplicate utilities (`formatCurrency`, `toMoneyString`, `renderPrice`), leave orphaned exports after refactors, or let docs drift behind code changes. Run regular, dedicated cleanup passes (weekly or per-milestone, assisted by focused background agents):
   - Consolidate duplicate helpers into canonical shared modules.
   - Delete dead code, unused feature flags, and obsolete spike artifacts.
   - Verify that `AGENTS.md`, `ARCHITECTURE.md`, and `docs/specs/` still match actual file paths and commands.

---

## 4. Diagnostic: Healthy vs. Decaying AI-Era Projects

| Signal | Decaying "Vibe-Driven" Codebase | Healthy "Harness-Driven" Codebase |
| :--- | :--- | :--- |
| **Repo Context** | No `AGENTS.md`, or bloated/stale tool-specific rules | Lean root `AGENTS.md` + scoped module docs + ADRs |
| **Feature Start** | Vague chat prompt -> immediate 1,500-line code dump | Written spec -> reviewed plan -> interface commit -> slices |
| **Module Shape** | Tangled cross-imports, 3,000-line files, duplicate helpers | Vertical slices, enforced module boundaries, explicit exports |
| **Feedback Speed** | Only tested in slow 15-minute remote CI | `./scripts/check` runs types, arch rules & tests in seconds |
| **Test Suite** | Heavy mocks mirroring implementation; breaks on refactor | Spec-anchored behavioral, integration & property-based tests |
| **PR Culture** | Massive multi-concern diffs rubber-stamped with "LGTM" | Atomic PRs (<300 LOC) with concrete verification evidence |
| **Response to Bugs** | Re-prompt until symptoms disappear | Patch bug + add regression test + upgrade type/linter/harness |

---

## 5. Practical Adoption Playbook (Where to Start)

You do not need to pause feature delivery for a month to re-architect an existing repository. Adopt these practices incrementally in order of leverage:

### Day 1: Establish the Floor
1. Create a concise root **`AGENTS.md`** (<150 lines) documenting exact build/lint/test commands, directory layout, and your top 5 architectural invariants.
2. Create a single **`./scripts/check`** command that runs formatter check, linter, typechecker, and fast unit tests sequentially with clear exit codes.
3. Enforce a team norm: **separate throwaway spikes from production PRs**, and cap behavioral PRs to reviewable slices.

### Month 1: Lock Boundaries & Institutional Memory
1. Create `docs/ARCHITECTURE.md` (with a canonical domain glossary) and `docs/adr/` for non-obvious design constraints.
2. Adopt lightweight **Spec-Driven Development** (`docs/specs/`) for any task taking more than half a day: review the 1-page spec and plan *before* reviewing generated code.
3. Add **structural dependency linting** (e.g., `dependency-cruiser`, `import-linter`, `ArchUnit`) with self-explanatory error messages so module boundaries cannot erode silently.

### Ongoing: Compound the Harness
1. Treat every escaped bug or recurring code-review nit as a prompt to **add a deterministic sensor** (type constraint, lint rule, property test, or skill).
2. Dedicate 10–15% of capacity to **continuous gardening**: deduplicating agent-invented utilities, pruning dead code, and keeping repository docs synchronized with reality.

---

## Closing Thought

AI did not make software engineering obsolete; it stripped away the mechanical typing tax and exposed **pure software engineering** underneath: domain modeling, boundary design, clear specification, invariant thinking, and feedback-loop design. Teams that treat their repository as a living, deterministically verified harness don't just move faster in week one—they stay fast in year three.
