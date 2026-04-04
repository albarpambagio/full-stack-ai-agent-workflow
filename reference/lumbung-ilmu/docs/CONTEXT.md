# PKM System Project Context

## Project Overview
Personal Knowledge Management system based on Blueprint v3's "Librarian-Engineer" architecture. Four-role system: Vacuum (ingestion), Brain (vector memory), Librarian (compilation), Library (Obsidian vault).

**Key philosophy:** Frozen core, dynamic adapters. Knowledge stays in local Markdown; every AI layer is replaceable.

## Architecture Decisions

### Storage
- **Raw sources:** `raw/` (write-once, YAML frontmatter)
- **Compiled wiki:** `wiki/concepts/` (Librarian output, human-editable in Obsidian)
- **Human zone:** `curated/` (never touched by automation)
- **State:** `.librarian/processed.json` (single source of truth)

### Memory
- **Vector DB:** Qdrant (Docker, `localhost:6333`)
- **Abstraction:** `memory/` package with `MemoryBackend` ABC; Qdrant implementation default
- **Embedding model:** `gemini-embedding-001` (768 dims, from Google AI Studio)
- **No Supermemory:** Qdrant chosen for simplicity and reliability

### LLM
- **Source:** OpenRouter free models only (no local)
- **Primary:** `meta-llama/llama-3.3-70b-instruct[:free]`
- **Fallback:** `microsoft/wizardlm-2-7b[:free]`
- **Rate limit handling:** Exponential backoff, fallback chain
- **Budget:** Strictly free tier; no paid allowance

### Ingestion
- **Stack:** BeautifulSoup4 (HTML), pdfminer.six (PDF), pypandoc (DOCX)
- **Frontmatter schema:** title, source, date_captured, domain, tags, staleness_profile
- **Output:** `raw/YYYY-MM-DD_slug.md`
- **Future upgrade:** `unstructured[local-inference]` only if needed

### Core Scripts (Frozen)
- `core/ingest.py` — extract text + frontmatter
- `core/push_to_brain.py` — push to Qdrant with embeddings
- `core/compile.py` — orchestrate Librarian loop, conflict handling
- `core/state.py` — processed.json CRUD (authoritative state)
- `core/query.py` — search, ask, gaps, timeline
- `core/lint.py` — broken links, missing citations, staleness

### Conflict Resolution Protocol
1. Librarian classifies: `EXTEND` | `CONTRADICT` | `DUPLICATE` | `NONE`
2. Output includes code block: ```conflict\nTYPE: X\n```
3. `compile.py` fetches existing wiki page (if any) and provides to Librarian
4. On `CONTRADICT`: flag, stop compilation (interruptive), human review needed
5. On `EXTEND`: append "### Updates YYYY-MM-DD"
6. On `DUPLICATE`: skip write, ensure source cited
7. Never overwrite automatically

### Staleness Model
- **Profiles:** `news` (7d), `software` (90d), `research` (3y), `evergreen` (none)
- **Score:** `days_since_capture / half_life`
- **Action:** >1.0 flagged in lint report (callout not auto-added)

### Query Interface
- `pkm search <query> [--domain] [--since] [--limit]` — semantic search with filters
- `pkm ask <question>` — LLM synthesis over retrieved context
- `pkm gaps <topic>` — list uncompiled raw files with matching tags (backlog reminder)
- `pkm timeline <topic> [--visualize]` — chronological view, optional Mermaid

### Display Adapters (Phase 5, on demand)
- Marp slideshow generator
- Mermaid concept map
- D3.js timeline
- RSS/podcast transcript puller
- Custom PDF extractors

**Rule:** Adapters throwaway until human review proves utility.

---

## Implementation Phases

### Phase 1 (2 weeks): Minimum Viable Loop
- Goal: Validate Librarian editorial quality
- Deliverable: Manual process (ingest → memory context → LLM → wiki)
- Success rubric: 5 test sources, avg score ≥3.5/5 on 4 criteria AND total time <150 min
- Go/No-Go: If fail after 3 prompt iterations, reconsider architecture

### Phase 2 (3 weeks): Stable Core
- Goal: Full automation
- Deliverables: push_to_brain.py, compile.py, state.py, `pkm compile` CLI
- Conflict protocol working (interruptive)
- Success: `pkm compile` processes uncompiled files; wiki pages appear

### Phase 3 (2 weeks): Query Interface
- Goal: Retrieval > Obsidian search
- Deliverables: search, ask, gaps, timeline commands
- Success: Relevance benchmark passes

### Phase 4 (1 week): Health Layer
- Goal: Maintain consistency
- Deliverables: lint.py, `pkm lint`, weekly health report
- Success: actionable issue list

### Phase 5 (ongoing): Display Adapters
- Generate visualizations on demand

### Phase 6 (6+ months): Scale & Refinement
- MOC auto-generation, incremental recompilation, ontology tuning, advanced gaps

---

## Technical Stack

- **Language:** Python 3.10+
- **Package manager:** UV (lockfile, `uv run`)
- **Vector DB:** Qdrant (Docker)
- **LLM API:** OpenRouter (free models)
- **Embedding API:** Google AI Studio (Gemini embeddings)
- **CLI:** Click
- **Testing:** pytest, pytest-mock, pytest-cov
- **Obsidian:** New vault at `./obsidian-vault`

---

## Risk Log

| Risk | Status | Mitigation |
|------|--------|------------|
| OpenRouter rate limits | Active | Fallback chain, batch calls, free-only budget |
| Librarian quality insufficient | Phase 1 gate | Objective rubric, 3-iteration max |
| Embedding API instability | Phase 0 test | Test both models; have backup candidate |
| PDF extraction quality | Medium | Start lightweight; upgrade if needed |
| Conflict misclassification | Low | Existing page in LLM context; conservative defaults |
| State drift | Low | processed.json only; ignore frontmatter status |

---

## Environment Variables (.env)

```env
GOOGLE_API_KEY=...  # Google AI Studio API key for embeddings
OPENROUTER_API_KEY=sk-or-v1-...
QDRANT_URL=http://localhost:6333
OBSIDIAN_VAULT_PATH=./obsidian-vault
GEMINI_EMBEDDING_MODEL=gemini-embedding-001  # or gemini-embedding-2-preview
CHAT_MODEL_PRIMARY=stepfun/step-3.5-flash:free
CHAT_MODEL_FALLBACK=meta-llama/llama-3.3-70b-instruct:free,qwen/qwen-3.6-plus:free,nvidia/nemotron-3-super-ib:free
```

---

## File Conventions

- **Raw file paths:** `raw/YYYY-MM-DD_slug.md`
- **Wiki paths:** `wiki/concepts/YYYY-MM-DD_slug.md` (slug from title)
- **State entry:** `{"raw_path": "...", "compiled_at": "...", "wiki_path": "..."}`
- **Conflict flag:** `.librarian/flagged_conflicts.json` with `{"wiki_page", "conflict_source", "flagged_at", "summary", "resolved"}`
- **Log format:** `YYYY-MM-DD HH:MM:SS compiled raw/... → wiki/... (conflict: TYPE)`

---

## Testing Strategy

- **Unit:** `tests/unit/` — ingest, state, memory mocks, query outputs, lint logic
- **Integration:** `tests/integration/` — full pipeline with fixture files + Qdrant container
- **Checkpoints:** Phase-end pytest runs + manual validation (Phase 1 rubric)

---

## Next Steps

1. Phase 0: Test embedding APIs, pick model
2. Phase 1 Day 1: Scaffold with UV, create folders, write README
3. Begin ingest.py implementation
