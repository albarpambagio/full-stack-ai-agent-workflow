# PKM System — Development Workflow

## Core Loop

```
Ingest raw source → Push to Qdrant → Compile to wiki → Query & refine
```

Each phase has specific gates and verification steps (see IMPLEMENTATION_PLAN.md).

---

## Collaboration Model

You (human) and the AI agent work in parallel:

- **You:** Provide raw sources, review outputs, resolve conflicts, set direction
- **Agent:** Implement features, write tests, following AGENTS.md rules

**Review cycle:**
1. Agent proposes implementation
2. You review diff and test outputs
3. Specific feedback → agent applies in one pass
4. Lint + verification before merge

---

## Phase Gates

### Phase 1 → Phase 2
- Librarian rubric: avg ≥3.5/5 across 5 sources
- Total generate+edit time <150 min
- Manual → automated decision made

### Phase 2 → Phase 3
- `pkm compile` idempotent (no double-processing)
- CONTRADICT stops immediately and flags
- Drop file → compile → wiki page appears automatically

### Phase 3 → Phase 4
- `pkm search` relevance > Obsidian native search (benchmark documented)
- All query commands functional with 50+ pages

### Phase 4 → Maintenance
- `pkm lint` zero false positives on 100+ page corpus
- Weekly health report auto-generated

---

## Tooling Commands

```bash
# Setup
uv sync                      # Install dependencies
docker-compose up -d qdrant  # Start vector DB

# Development
uv run pkm compile           # Process raw → wiki
uv run pkm search "query"    # Semantic search
uv run pkm ask "question"    # LLM synthesis
uv run pkm gaps "topic"      # Backlog scanner
uv run pkm timeline "topic"  # Chronology
uv run pkm lint              # Health checks

# Testing
uv run pytest                # All tests
uv run pytest -m integration # Integration only

# Verification
npm run lint && npm run lint:css  # Not applicable (Python project) — see phase-specific verification
```

---

## Decision Logging

Significant decisions go in `DECISIONS.md` (root). Include:
- Context and problem
- Alternatives with specific rejection reasons (constraint + evidence)
- Rationale
- Verification criteria (how we'll know it's wrong)

See `AGENTS.md` for full documentation requirements.

---

## Stale Documentation

Never let these files go stale:
- `CONTEXT.md` — update after each session with current focus and completed work
- `TODO.md` — move tasks to Completed, update priorities
- `IMPLEMENTATION_PLAN.md` — revise if architecture changes
- `DECISIONS.md` — add new decisions as they occur

Update these **in the same session** before committing related code changes.

---

*See AGENTS.md for agent behavior rules and escalation triggers.*
