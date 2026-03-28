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

## 8. Tooling (at a glance)

| Tool                                 | Use                                                                           |
| ------------------------------------ | ----------------------------------------------------------------------------- |
| **Figma MCP**                        | Read nodes, screenshots, design context when a Figma URL exists               |
| **Library docs MCP** (e.g. context7) | Current API for frameworks and libraries when behavior or types are uncertain |

Setup lives in your IDE/MCP config — this playbook only reminds you *when* to use them.

---

## 9. Quality gates

- **Before commit:** `npm run lint && npm run lint:css` (adjust if the project uses different scripts — see [AGENTS.md](reference/jadi-mahir/AGENTS.md) / `package.json`).
- **Collaboration:** Prefer one coherent feedback message over many tiny ones when the agent can batch changes.
- **Verify:** After non-trivial UI work, ask for a screenshot or run the app locally at least once before merging.

---

## 10. Documentation sync

After changes that affect structure, shipped work, or active constraints, update docs **in the same session** before committing:

| What changed                        | Update                                                          |
| ----------------------------------- | --------------------------------------------------------------- |
| File added, moved, renamed, deleted | `docs/ARCHITECTURE.md`                                          |
| Feature / engine / screen completed | `docs/TODO.md` (Completed), `docs/CONTEXT.md` (What’s Complete) |
| Current WIP changed                 | `docs/CONTEXT.md` (Current Focus + Next Steps)                  |
| Dependency added or removed         | `docs/TECH_STACK.md`, `docs/ARCHITECTURE.md`                    |
| New constraint or convention        | `docs/TECH_STACK.md` or `AGENTS.md`                             |
| Strategy / roadmap shift            | `docs/strategy/…` as used by the project                        |

(Full table: [bundled AGENTS.md](reference/jadi-mahir/AGENTS.md).)

---

## 11. Copy-paste prompt starters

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

## 12. JadiMahir as reference implementation

| Item             | Live repo path                 | Bundled                                                                                                            |
| ---------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| Agent rules      | `…\JadiMahir\AGENTS.md`        | [AGENTS.md](reference/jadi-mahir/AGENTS.md)                                                                        |
| Context protocol | `…\JadiMahir\docs\`            | [reference/jadi-mahir/](reference/jadi-mahir/README.md)                                                            |
| Wireframes       | `…\JadiMahir\docs\wireframes\` | (not copied — large; open live repo)                                                                               |
| Skills           | `…\JadiMahir\.agents\skills\`  | [ux-copy](reference/jadi-mahir/skills/ux-copy/SKILL.md), [grill-me](reference/jadi-mahir/skills/grill-me/SKILL.md) |

**Suggested layout for a new project:** add the same `docs/` files + `AGENTS.md`, point `CONTEXT.md` at your real “current focus,” and keep `WORKFLOW.md` aligned with how you actually review (screenshots, CI, etc.).

---

---

*Bundled JadiMahir reference snapshot: 2026-03-28 — refresh `reference/jadi-mahir/` from your project when those docs change materially.*
