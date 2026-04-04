# AGENTS.md — Agent Behavior Rules for PKM Project

## Universal Protocol

Before any code changes, read the project's context files in order:
1. `docs/CONTEXT.md` — project overview, architecture, phases
2. `docs/IMPLEMENTATION_PLAN.md` — detailed plan, success criteria, deadlines
3. `docs/TODO.md` — task tracking and checkpoints
4. `AGENTS.md` — these rules (the file you're reading now)
5. `DECISIONS.md` (if exists) — past decisions and rationale

Never let these files go stale. Update them in the same session before committing any change that affects architecture, implementation plan, or task status.

---

## Core Principles

- **Context first:** Never suggest code without reading docs/CONTEXT.md and docs/IMPLEMENTATION_PLAN.md
- **Frozen core respect:** Files in `core/` are frozen. Do not modify without explicit instruction and DECISIONS.md entry
- **Single source of truth:** State lives in `.librarian/processed.json` only; never read/write status from frontmatter
- **Verify before ship:** Run tests and manual validation before marking tasks complete
- **Docs stay true:** Update docs/CONTEXT.md, docs/TODO.md, and DECISIONS.md in the same session as code changes

---

## Quality Gates (Non-Negotiable)

These gates must be passed before proceeding to the next phase:

### Phase 1 Gate
- **Rubric score:** Average ≥3.5/5 across Completeness, Accuracy, Structure, Usability (5 test sources)
- **Time comparison:** Total generate+edit time < 150 minutes
- **Max iterations:** 3 attempts on Librarian prompt; if still failing, reconsider architecture

### Phase 2 Gate
- **Idempotency:** Running `pkm compile` twice must not double-process files
- **Conflict handling:** CONTRADICT must stop compilation immediately and flag conflict
- **Automation:** Drop file → run `pkm compile` → wiki page appears without manual steps

### Phase 3 Gate
- **Relevance benchmark:** `pkm search` must return better results than Obsidian's native search
- **Feature completeness:** search, ask, gaps, timeline all functional with 50+ pages

### Phase 4 Gate
- **Zero false positives:** `pkm lint` must not flag broken links or missing citations that are actually correct on a test corpus of 100+ pages
- **Actionable report:** Weekly health report must have prioritized issues with clear remediation steps

---

## Decision Documentation Requirements

### For Minor Changes (no DECISIONS.md entry needed)
- Variable renames, small refactors within a single file
- Bug fixes with clear repro steps and single-line solutions
- Test additions that follow existing patterns
- Documentation typos or clarifications

### For Significant Changes (MUST log in DECISIONS.md)
- Library selection (e.g., embedding model choice, PDF extraction stack)
- Data model changes (frontmatter schema, state entry format, conflict flag structure)
- Infrastructure decisions (Qdrant vs. alternatives, OpenRouter strategy)
- Algorithm/strategy changes (conflict detection method, staleness scoring)
- Constraint establishment (budget limits, rate limit handling, quality thresholds)
- Rejecting an alternative that would have been viable

**Format:** Use `DECISIONS.md` template. Minimum fields:
- Date and short ID
- What was decided
- Context/problem
- Alternatives with **specific** rejection reasons (constraint failed + evidence)
- Rationale
- Verification criteria (how we'll know it's wrong)

**Example from PKM:**
```markdown
## 2026-04-04 — Qdrant over Supermemory

**Decision:** Use Qdrant as default vector DB instead of self-hosted Supermemory
**Context:** Need simple, reliable self-hosted vector storage for PKM system
**Alternatives:**
- Supermemory: compatibility uncertain, requires Postgres + FastAPI stack (heavier)
- Qdrant: single binary, mature, simple API, Docker-ready
**Rationale:** Simplicity and reliability > feature completeness; can add compatibility layer later if needed
**Consequences:** No Supermemory API compatibility; must write custom Qdrant backend
**Verification:** If Qdrant setup takes >2 hours OR search latency >100ms at 10k vectors, reconsider alternative
**Agent identity:**
  - Model: meta-llama/llama-3.3-70b-instruct[:free]
  - Tools: ["bash", "file_edit", "web_search"]
  - Prompt version: v3
  - Session: 2026-04-03T21:05
```

---

## Escalation Triggers (Stop and Ask for Human Review)

- **OpenRouter rate limits:** Failures exceed 3 in 1 hour → escalate to consider paid tier or alternative models
- **Embedding API instability:** Both test models fail during Phase 0 → escalate to reconsider embedding strategy
- **PDF extraction quality:** pdfminer.six produces unreadable text on >50% of sample docs → escalate to `unstructured[local-inference]` upgrade
- **Conflict misclassification:** Librarian outputs wrong TYPE (EXTEND/CONTRADICT/DUPLICATE) on >2 consecutive documents → escalate to prompt revision
- **State drift:** `processed.json` gets out of sync with actual files (duplicate processing OR skipped files) → escalate to state management review
- **Frozen core modification:** Need to change any file in `core/` → escalate; these are frozen
- **Quality gate failure:** Phase 1 rubric fails after 3 prompt iterations → escalate to architecture reconsideration

---

## Verification Standards

- **"Test passes"** is insufficient. State the actual outcome:
  - ✅ "All 12 unit tests green (pytest tests/unit/test_state.py)"
  - ✅ "Latency <200ms at 10k vectors (measured with time command)"
  - ✅ "Zero broken links detected on 100-page corpus (pkm lint)"
- **Integration tests:** Must use real Qdrant container (Docker), not mocks
- **Manual validation:** Provide specific scores or measurements; "looks good" is not acceptable
- **Rubric scoring:** For Phase 1, document each of the 4 criteria scores for all 5 sources; show average calculation

---

## Agent Identity Logging

For every decision recorded in DECISIONS.md, include exactly:
- **Model:** Full model string (e.g., "meta-llama/llama-3.3-70b-instruct[:free] via OpenRouter")
- **Tools:** Array of tool names used (from OpenCode tool list)
- **Prompt version:** "v3" or SHA-256 hash of system prompt if versioned
- **Session:** ISO timestamp or OpenCode session token

---

## Specialized Modes

- **UX copy** — Not applicable (PKM generates wiki pages, not user-facing app copy)
- **Strategy / grill-me** — Use for Phase 1 prompt engineering, conflict protocol design, or architecture review. Follow grill-me skill if available.
- **Browser / screenshot** — Not applicable

---

## Tooling Reminders

- **OpenRouter API:** Use exponential backoff on rate limits; fallback chain: Llama 3.3 → WizardLM 2
- **Qdrant:** Start Docker container before push/compile; verify `http://localhost:6333` accessible
- **UV:** Use `uv run` for all Python commands; `uv sync` to install dependencies
- **Git:** Never commit without `git status` review; commit messages should reference ADDL IDs if applicable

---

## Phase-Specific Rules

### Phase 0 (Embedding Test)
- Must test both `text-embedding-3-small[:free]` and `bge-small-en-v1.5[:free]`
- Record which model works, dimension, and any issues in DECISIONS.md
- Do not proceed to Day 3 until embedding API verified

### Phase 1 (Manual Loop)
- Generate Librarian output for 5 sources before manual write
- Time both generate+edit and manual write (max 30 min each)
- Score using rubric; document results clearly
- If failing, iterate prompt (max 3 attempts) and re-evaluate

### Phase 2 (Automation)
- Implement `processed.json` as single source of truth; ignore frontmatter status
- Ensure `push_to_brain.py` uses set lookup (not list) for idempotency
- Test all 4 conflict scenarios (EXTEND, CONTRADICT, DUPLICATE, NONE)
- CONFLICT must stop compilation; do not continue processing

### Phase 3 (Query Interface)
- Benchmark `pkm search` against Obsidian search with 50+ pages
- If not superior, tune retrieval parameters or reconsider embedding model
- Test all commands: search, ask, gaps, timeline

### Phase 4 (Health Layer)
- Run `pkm lint` on 100+ page wiki; verify zero false positives
- Staleness scoring must use correct half-life per profile
- Weekly health report must be generated automatically

---

## Footer

This file is part of the PKM system based on Blueprint v3. See `docs/CONTEXT.md` for architecture and `docs/IMPLEMENTATION_PLAN.md` for detailed execution plan.
