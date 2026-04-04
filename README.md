# Full-Stack AI Agent Workflow

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Repository:** https://github.com/albarpambagio/full-stack-ai-agent-workflow

A playbook for building full-stack apps with an AI coding agent: **context first**, **clear boundaries**, **verify before ship**, **docs stay true**. Bundled [reference docs](reference/jadi-mahir/README.md) show a concrete **JadiMahir** example (replace paths with your own project root when you adapt this workflow).

**Reference implementation (example):** point agents at the **live** `docs/` + `AGENTS.md` in your app repo (e.g. a project nicknamed JadiMahir in this bundle). Paths in §3 use `…\JadiMahir\…` as a shorthand — substitute your checkout.

**Bundled copies:** [`reference/jadi-mahir/`](reference/jadi-mahir/README.md) holds an offline-friendly snapshot. Refresh those files from your real project when they drift.

---

## 1. Purpose

Use this document when you:

- Start a new coding session with an agent
- Onboard a new AI tool or IDE and want the same habits
- Clone this workflow into a new repo (copy the `docs/` + `AGENTS.md` pattern)
- Need a checklist so the agent does not hallucinate constraints or leave `CONTEXT.md` stale

---

## 2. Core loop

One tight cycle, repeated:

```
Spec (wireframe / Figma / ticket) → Build → Verify → Feedback → Repeat
```

| Phase        | What it means                                                                                           |
| ------------ | ------------------------------------------------------------------------------------------------------- |
| **Spec**     | Single source for layout and content: Figma if linked, else wireframes or written spec                  |
| **Build**    | Implement in the right layer (see §4); prefer library primitives over one-offs                          |
| **Verify**   | Lint (`npm run lint` and project CSS lint if any), smoke in browser, screenshot or tests as appropriate |
| **Feedback** | You give **specific** deltas; agent applies in one pass when possible                                   |

This matches the screen-build loop documented in each project’s `docs/WORKFLOW.md` — see [bundled WORKFLOW.md](reference/jadi-mahir/WORKFLOW.md) or the live repo.

```mermaid
---
config
theme: tokyo-night
---
graph LR
    S[Spec] --> B[Build]
    B --> V[Verify]
    V --> F[Feedback]
    F --> S
    
    style S fill:#7aa2f7,color:#fff,stroke:#bb9af7,stroke-width:2px,rx:8,ry:8
    style B fill:#9ece6a,color:#fff,stroke:#7dcfff,stroke-width:2px,rx:8,ry:8
    style V fill:#ff9e64,color:#fff,stroke:#f7768e,stroke-width:2px,rx:8,ry:8
    style F fill:#bb9af7,color:#fff,stroke:#7dcfff,stroke-width:2px,rx:8,ry:8
```

---

## 3. Context protocol (agent + human)

Before suggesting code changes, the agent should read the project’s **context protocol** (order matters for mental model):

| File                   | Role                                                                 | Live (JadiMahir)                   | Bundled copy                                            |
| ---------------------- | -------------------------------------------------------------------- | ---------------------------------- | ------------------------------------------------------- |
| `docs/CONTEXT.md`      | **North star** — current focus, what’s done, constraints, next steps | `…\JadiMahir\docs\CONTEXT.md`      | [CONTEXT.md](reference/jadi-mahir/CONTEXT.md)           |
| `docs/TECH_STACK.md`   | Standards, UI rules, component patterns                              | `…\JadiMahir\docs\TECH_STACK.md`   | [TECH_STACK.md](reference/jadi-mahir/TECH_STACK.md)     |
| `docs/ARCHITECTURE.md` | Map: folders, data flow, where things live                           | `…\JadiMahir\docs\ARCHITECTURE.md` | [ARCHITECTURE.md](reference/jadi-mahir/ARCHITECTURE.md) |
| `docs/TODO.md`         | Backlog and ordering                                                 | `…\JadiMahir\docs\TODO.md`         | [TODO.md](reference/jadi-mahir/TODO.md)                 |
| `docs/WORKFLOW.md`     | How you collaborate (prompts, review loop, file layout)              | `…\JadiMahir\docs\WORKFLOW.md`     | [WORKFLOW.md](reference/jadi-mahir/WORKFLOW.md)         |
| `VISUAL-SPEC.md`       | Visual rules (also summarized in TECH_STACK)                         | `…\JadiMahir\VISUAL-SPEC.md`       | [VISUAL-SPEC.md](reference/jadi-mahir/VISUAL-SPEC.md)   |
| `AGENTS.md`            | Agent rules and doc-sync table                                       | `…\JadiMahir\AGENTS.md`            | [AGENTS.md](reference/jadi-mahir/AGENTS.md)             |

**Human habit:** Glance at `CONTEXT.md` when you open the repo so your instructions match what the agent will read.

**Rule:** Never let `CONTEXT.md` go stale after a meaningful session — it is the primary file every AI session should read first.

```mermaid
---
config
theme: tokyo-night
---
graph LR
    A[docs/CONTEXT.md] --> B[docs/TECH_STACK.md]
    B --> C[docs/ARCHITECTURE.md]
    C --> D[docs/TODO.md]
    D --> E[docs/WORKFLOW.md]
    E --> F[VISUAL-SPEC.md]
    F --> G[AGENTS.md]
    
    style A fill:#7aa2f7,color:#fff,stroke:#bb9af7,stroke-width:2px,rx:8,ry:8
    style B fill:#7dcfff,color:#fff,stroke:#7aa2f7,stroke-width:2px,rx:8,ry:8
    style C fill:#bb9af7,color:#fff,stroke:#f7768e,stroke-width:2px,rx:8,ry:8
    style D fill:#9ece6a,color:#fff,stroke:#7dcfff,stroke-width:2px,rx:8,ry:8
    style E fill:#ff9e64,color:#fff,stroke:#e0af68,stroke-width:2px,rx:8,ry:8
    style F fill:#f7768e,color:#fff,stroke:#ff9e64,stroke-width:2px,rx:8,ry:8
    style G fill:#e0af68,color:#fff,stroke:#9ece6a,stroke-width:2px,rx:8,ry:8
```

---

## 4. Full-stack boundaries

Keep **domain and persistence** stable; iterate **UI and wiring** frequently.

| Layer                    | Typical location (JadiMahir) | Change frequency                               |
| ------------------------ | ---------------------------- | ---------------------------------------------- |
| Business logic / engines | `src/lib/engines/`           | Low — only when rules change                   |
| Storage / adapters       | `src/lib/storage/`           | Low                                            |
| Data hooks               | `src/lib/hooks/`             | Medium — expose data to pages                  |
| Pages / routes           | `src/pages/`                 | High                                           |
| UI primitives + patterns | `src/components/ui/`         | Medium — extend with shadcn + project patterns |

```mermaid
---
config
theme: tokyo-night
---
graph TB
    UI[UI Components<br/>shadcn/ui] --> Pages[Pages / Routes<br/>src/pages/]
    Pages --> Hooks[Data Hooks<br/>src/lib/hooks/]
    Hooks --> Storage[Storage / Adapters<br/>src/lib/storage/]
    Hooks --> Engines[Business Logic<br/>src/lib/engines/]
    
    style UI fill:#9ece6a,color:#fff,stroke:#7dcfff,stroke-width:2px,rx:8,ry:8
    style Pages fill:#ff9e64,color:#fff,stroke:#f7768e,stroke-width:2px,rx:8,ry:8
    style Hooks fill:#7aa2f7,color:#fff,stroke:#bb9af7,stroke-width:2px,rx:8,ry:8
    style Storage fill:#bb9af7,color:#fff,stroke:#7aa2f7,stroke-width:2px,rx:8,ry:8
    style Engines fill:#bb9af7,color:#fff,stroke:#7aa2f7,stroke-width:2px,rx:8,ry:8
```

**Page-level data rule (from JadiMahir workflow):** call data hooks **once at the page** and pass props down — avoids duplicate fetches and keeps child components presentational.

**During UI-heavy work:** treat engines and storage as **don’t touch unless the spec requires it** — reduces merge pain and keeps reviews small.

For directory detail and data flow, always defer to that project’s `docs/ARCHITECTURE.md` — [bundled](reference/jadi-mahir/ARCHITECTURE.md) or live.

---

## 5. Design sources of truth

| Priority | Source                                               | Agent behavior                                                         |
| -------- | ---------------------------------------------------- | ---------------------------------------------------------------------- |
| 1        | **Figma** (if URL in request or `CONTEXT.md`)        | Fetch design context first; layout, hierarchy, spacing, custom visuals |
| 2        | **Wireframes / specs** (e.g. `docs/wireframes/*.md`) | Layout and content hierarchy                                           |
| 3        | **Tickets / chat**                                   | Fill gaps only — do not contradict Figma or wireframes                 |

Never invent visuals that contradict the design inputs. If something is ambiguous, resolve it in spec or Figma, not ad hoc in code.

---

## 6. Implementation standards

- **shadcn/ui (or project equivalent) before hand-rolling** primitives (button, input, card, dialog, table, select, …).
- **Design tokens** — follow `TECH_STACK.md` and project visual spec (e.g. `VISUAL-SPEC.md`); avoid one-off hex colors and off-grid spacing where the project forbids it.
- **Focused diffs** — only change what the task needs; avoid drive-by refactors that blur review.

Project-specific rules (4px grid, accents, shadows, copy rules) stay in **`docs/TECH_STACK.md`** — [bundled](reference/jadi-mahir/TECH_STACK.md) or live — link, don’t duplicate the full list into this playbook.

---

## 7. Specialized agent modes

| Mode                     | When to use                                                        | In JadiMahir repo                  | Bundled copy                                                              |
| ------------------------ | ------------------------------------------------------------------ | ---------------------------------- | ------------------------------------------------------------------------- |
| **UX copy**              | Labels, errors, empty states, CTAs, confirmations, onboarding text | `.agents/skills/ux-copy/SKILL.md`  | [skills/ux-copy/SKILL.md](reference/jadi-mahir/skills/ux-copy/SKILL.md)   |
| **Strategy / grill-me**  | Roadmap, positioning, strategy docs, pre-implementation vetting    | `.agents/skills/grill-me/SKILL.md` | [skills/grill-me/SKILL.md](reference/jadi-mahir/skills/grill-me/SKILL.md) |
| **Browser / screenshot** | Visual review, responsive checks, “does it match the wireframe?”   | `docs/WORKFLOW.md`                 | [WORKFLOW.md](reference/jadi-mahir/WORKFLOW.md)                           |

Cursor rules under `.cursor/rules/` can mirror these so the right skill applies automatically.

---

## 8. Decision Logging

Every significant technical or architectural decision should be recorded in a `DECISIONS.md` file at the project root. This provides a historical record, helps onboard new contributors, and makes it clear why certain trade‑offs were made.

**Decision record format** (minimum fields):

- **Date and short ID** — e.g., `2026-04-04 — Qdrant over Supermemory`
- **Decision** — what was chosen
- **Context** — problem or goal that prompted the decision
- **Alternatives** — other options considered, with **specific rejection reasons** (which constraint failed and evidence)
- **Rationale** — why this solution addresses the constraints
- **Consequences** — trade‑offs, risks, future implications
- **Verification** — how we'll detect that the decision was wrong (escalation triggers)
- **Agent identity** (if AI‑made) — model, tools, prompt version, session

See the [Lumbung Ilmu reference](reference/lumbung-ilmu/DECISIONS.md) for a comprehensive example.

## 9. Escalation Triggers

Define measurable thresholds that, when exceeded, require immediate human review. Escalation triggers protect the project from silent failures and ensure timely intervention.

Common triggers (adapt to your project):

- **OpenRouter rate limits:** >3 failures in 1 hour → escalate to consider paid tier or alternative models
- **Embedding API instability:** Both test models fail during initial test → escalate to reconsider embedding strategy
- **Document extraction quality:** >50% of sample docs produce unreadable text → escalate to upgrade extraction stack
- **Conflict misclassification:** Wrong TYPE on >2 consecutive documents → escalate to prompt revision
- **State drift:** Duplicate processing OR skipped files detected → escalate to state management review
- **Frozen core modification:** Need to change core/ files → escalate; these are frozen
- **Quality gate failure:** Phase rubric fails after 3 prompt iterations → escalate to architecture reconsideration

When an escalation trigger fires, stop the automated process, log the issue, and notify a human maintainer.

## 10. Verification Standards

When verifying that a task is complete, provide concrete evidence rather than generic claims.

- **Test results:** Instead of "tests pass", report the exact output: `✅ All 23 unit tests passed (pytest)`.
- **Performance metrics:** If performance is relevant, include a measurement: `✅ Bundle size < 200KB (measured with webpack‑bundle‑analyzer)`.
- **Visual checks:** After UI changes, include a screenshot or a link to a deployed preview. Annotate any notable details.
- **Manual validation:** When manually testing, provide specific observations: `✅ Form submission works, error messages appear for invalid fields, focus order correct.`
- **Integration tests:** Prefer tests that use real services (Docker containers, test databases) instead of mocks, to ensure realism.
- **Rubric scoring:** If using a quality rubric (e.g., for a design review), document the scores for each criterion and show the calculation.

The goal is to make verification repeatable and trustworthy.

---

## 11. Tooling (at a glance)

| Tool                                 | Use                                                                           |
| ------------------------------------ | ----------------------------------------------------------------------------- |
| **Figma MCP**                        | Read nodes, screenshots, design context when a Figma URL exists               |
| **Library docs MCP** (e.g. context7) | Current API for frameworks and libraries when behavior or types are uncertain |

Setup lives in your IDE/MCP config — this playbook only reminds you *when* to use them.

---

## 12. Quality gates

- **Before commit:** `npm run lint && npm run lint:css` (adjust if the project uses different scripts — see [AGENTS.md](reference/jadi-mahir/AGENTS.md) / `package.json`).
- **Collaboration:** Prefer one coherent feedback message over many tiny ones when the agent can batch changes.
- **Verify:** After non-trivial UI work, ask for a screenshot or run the app locally at least once before merging.

---

## 13. Documentation sync

After changes that affect structure, shipped work, or active constraints, update docs **in the same session** before committing:

| What changed                        | Update                                                          |
| ----------------------------------- | --------------------------------------------------------------- |
| File added, moved, renamed, deleted | `docs/ARCHITECTURE.md`                                          |
| Feature / engine / screen completed | `docs/TODO.md` (Completed), `docs/CONTEXT.md` (What’s Complete) |
| Current WIP changed                 | `docs/CONTEXT.md` (Current Focus + Next Steps)                  |
| Dependency added or removed         | `docs/TECH_STACK.md`, `docs/ARCHITECTURE.md`                    |
| New constraint or convention        | `docs/TECH_STACK.md` or `AGENTS.md`                             |
| Strategy / roadmap shift            | `docs/strategy/…` as used by the project                        |

```mermaid
---
config
theme: tokyo-night
---
graph TD
    A[Change detected] --> B{What changed?}
    
    B --> C[File added/moved/renamed/deleted]
    B --> D[Feature/screen completed]
    B --> E[Current WIP changed]
    B --> F[Dependency added/removed]
    B --> G[New constraint/convention]
    B --> H[Strategy/roadmap shift]
    
    C --> I[docs/ARCHITECTURE.md]
    D --> J[docs/TODO.md + docs/CONTEXT.md]
    E --> K[docs/CONTEXT.md]
    F --> L[docs/TECH_STACK.md + docs/ARCHITECTURE.md]
    G --> M[docs/TECH_STACK.md or AGENTS.md]
    H --> N[docs/strategy/...]
    
    style A fill:#ff9e64,color:#fff,stroke:#f7768e,stroke-width:2px,rx:8,ry:8
    style B fill:#bb9af7,color:#fff,stroke:#7aa2f7,stroke-width:2px,rx:8,ry:8
    style I fill:#7aa2f7,color:#fff,stroke:#bb9af7,stroke-width:2px,rx:8,ry:8
    style J fill:#9ece6a,color:#fff,stroke:#7dcfff,stroke-width:2px,rx:8,ry:8
    style K fill:#ff9e64,color:#fff,stroke:#e0af68,stroke-width:2px,rx:8,ry:8
    style L fill:#e0af68,color:#fff,stroke:#f7768e,stroke-width:2px,rx:8,ry:8
    style M fill:#7dcfff,color:#fff,stroke:#9ece6a,stroke-width:2px,rx:8,ry:8
    style N fill:#f7768e,color:#fff,stroke:#ff9e64,stroke-width:2px,rx:8,ry:8
```

(Full table: [bundled AGENTS.md](reference/jadi-mahir/AGENTS.md).)

---

## 14. Copy-paste prompt starters

**Minimum viable screen build (JadiMahir style):**

```text
Build the <name> screen — wireframe: docs/wireframes/<file>.md
```

**With Figma:**

```text
Build the <name> screen — Figma: https://figma.com/design/...
```

**After implementation:**

```text
Screenshot the <name> screen
```

```text
Run lint and fix any errors
```

```text
Screenshot and compare against the wireframe
```

```text
Screenshot at 375px width
```

**Feedback that works (specific):**

```text
The answer card padding is too tight — use p-6 instead of p-4.
Move the progress counter to the top-right.
```

**Prompts by goal (short list):**

| Goal                 | Example prompt                                                |
| -------------------- | ------------------------------------------------------------- |
| Start a new screen   | `Build screen-02 session screen`                              |
| See current state    | `Screenshot the current app`                                  |
| Apply a pattern      | `Use StepCounter for question progress on the session screen` |
| Fix spacing          | `The answer card padding is too tight, increase to p-6`       |
| Dark / theme variant | `Screenshot the dashboard with dark-precision mode`           |

---

## 15. Reference implementations

Two complete reference implementations are bundled, demonstrating different levels of agentic workflow maturity.

### JadiMahir (basic)

| Item             | Live repo path                 | Bundled                                                                                                            |
| ---------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| Agent rules      | `…\JadiMahir\AGENTS.md`        | [AGENTS.md](reference/jadi-mahir/AGENTS.md)                                                                        |
| Context protocol | `…\JadiMahir\docs\`            | [reference/jadi-mahir/](reference/jadi-mahir/README.md)                                                            |
| Wireframes       | `…\JadiMahir\docs\wireframes\` | (not copied — large; open live repo)                                                                               |
| Skills           | `…\JadiMahir\.agents\skills\`  | [ux-copy](reference/jadi-mahir/skills/ux-copy/SKILL.md), [grill-me](reference/jadi-mahir/skills/grill-me/SKILL.md) |

### Lumbung Ilmu (advanced)

Lumbung Ilmu is a Personal Knowledge Management system that showcases advanced patterns: decision logging, escalation triggers, verification standards, risk management, and phase‑specific quality gates.

| Item               | Live repo path                    | Bundled |
|--------------------|------------------------------------|---------|
| Agent rules        | `…\lumbung-ilmu\AGENTS.md`         | [AGENTS.md](reference/lumbung-ilmu/AGENTS.md) |
| Decision log       | `…\lumbung-ilmu\DECISIONS.md`      | [DECISIONS.md](reference/lumbung-ilmu/DECISIONS.md) |
| Context protocol   | `…\lumbung-ilmu\docs\`             | [docs/](reference/lumbung-ilmu/docs/) |
| Architecture       | —                                 | [ARCHITECTURE.md](reference/lumbung-ilmu/docs/ARCHITECTURE.md) |
| Visual spec        | —                                 | [VISUAL-SPEC.md](reference/lumbung-ilmu/VISUAL-SPEC.md) |
| Workflow details   | `…\lumbung-ilmu\docs\WORKFLOW.md` | [WORKFLOW.md](reference/lumbung-ilmu/docs/WORKFLOW.md) |
| Task tracking      | `…\lumbung-ilmu\docs\TODO.md`     | [TODO.md](reference/lumbung-ilmu/docs/TODO.md) |
| Technical stack    | `…\lumbung-ilmu\docs\TECH_STACK.md` | [TECH_STACK.md](reference/lumbung-ilmu/docs/TECH_STACK.md) |

**Suggested layout for a new project:** copy the `docs/` + `AGENTS.md` pattern from either reference to suit your needs. For advanced projects, study Lumbung Ilmu's DECISIONS.md and AGENTS.md for rigorous practices.

---

*Bundled reference snapshots: refreshed 2026-04-04 — check each reference's README for latest.*