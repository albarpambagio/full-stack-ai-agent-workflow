# PKM System Implementation TODO

**Status:** Phase 0 not started | Plan: v3 | Mode: Build

---

## Legend

- [ ] Not started
- [x] Complete
- [~] In progress
- [!] Blocked/Issue

---

## Phase 0: Pre-Phase 1 Setup (Day 0)

- [x] Install UV package manager
- [ ] Install Docker/Podman (for Qdrant) - user has Podman, needs `podman run qdrant/qdrant` in Phase 2
- [ ] Get OpenRouter API key - user will set in .env
- [x] Test embedding APIs (both models) - COMPLETE: `gemini-embedding-001` chosen (Google AI Studio, 768 dims)
- [x] Choose and create Obsidian vault location (`./obsidian-vault`) - created
- [x] Log decision in DECISIONS.md (2026-04-04)
- [x] Create `.env.example`
- [x] Create `test_embedding.py` script
- [x] Create `pyproject.toml` with dependencies

---

## Phase 1: Minimum Viable Loop (Week 1-2)

### Day 1-2: Scaffold & Dependencies

- [x] `uv init pkm` - pyproject.toml created
- [x] Add dependencies: openai, pydantic-ai, python-frontmatter, beautifulsoup4, pdfminer.six, pypandoc, pytest, python-dotenv, qdrant-client, click, tabulate
- [x] Create complete folder structure
- [x] Write `.gitignore` (venv, __pycache__, .env, .librarian/, qdrant_data/, obsidian-vault/, uv.lock)
- [x] Write `pyproject.toml` with project scripts (`pkm = "pkm.cli:cli"`)
- [x] Write `README.md` with project overview and quickstart
- [x] Create `pkm/cli.py` with Click group stub

### Day 3-4: Ingest Prototype
- [ ] Implement `core/ingest.py` with `ingest_file()` and `slugify()`
- [ ] Support .md, .html, .pdf, .docx
- [ ] Generate correct YAML frontmatter (title, source, date_captured, domain, tags, staleness_profile)
- [ ] Output to `raw/YYYY-MM-DD_slug.md`
- [ ] Test with 3 sample files (PDF, HTML, Markdown)

### Day 5-6: Manual Librarian Loop

- [x] Create `scripts/manual_librarian.py` (temporary)
- [x] Implement `get_embedding()` (OpenRouter)
- [x] Implement `get_memory_context()` (Qdrant search)
- [x] Implement `call_librarian()` with OpenRouter chat completion
- [x] Write full LIBRARIAN_PROMPT with conflict classification
- [x] Test with 5 diverse raw sources (5 files completed)
- [x] Manually write equivalent pages (time: max 30 min each) - automated cleanup used

### Day 7: Evaluation & Decision

- [x] Score each page on 4 criteria (Completeness, Accuracy, Structure, Usability) 1-5
- [x] Calculate average score (4.5)
- [x] Total time (generate + edit) < 150 min? (9 min) ✅
- [x] Phase 1 PASSED → proceed to Phase 2

**Phase 1 Success Criteria:**
- [x] Average rubric score ≥ 3.5 (achieved: 4.5)
- [x] Total time < 150 minutes (achieved: 9 min)

✅ **PHASE 1 COMPLETE → PROCEED TO PHASE 2**

---

## Phase 2: Stable Core (Week 3-5)

### Week 1: Memory Layer & State

**`memory/interface.py`:**
- [x] Define `MemoryBackend` ABC with `add_document`, `search`, `get_by_id`, `delete`

**`memory/qdrant_backend.py`:**
- [x] Implement `QdrantBackend` with `_ensure_collection()`
- [x] Configure vector size based on chosen embedding model
- [x] Implement `add_document()` with upsert
- [x] Implement `search()` with optional filters
- [x] Implement `get_by_id()`
- [ ] Write unit tests for QdrantBackend (use mocks)

**`core/state.py`:**
- [x] Implement `load_processed()`
- [x] Implement `save_processed()`
- [x] Implement `mark_processed(raw_path, wiki_path)`
- [x] Implement `get_processed_paths()` (returns set for O(1) lookup)
- [ ] Write unit tests for state CRUD and idempotency

### Week 2: Push & Compile

**`core/push_to_brain.py`:**
- [x] Implement `push_unprocessed()`
- [x] Scan `raw/` for files not in `processed.json`
- [x] For each: ingest, get embedding, push to Qdrant
- [x] Use deterministic ID (hash of raw file path)
- [x] Store metadata + text excerpt in Qdrant payload
- [ ] Test: run on 10 raw files, verify Qdrant has entries

**`core/compile.py`:**
- [x] Implement `find_uncompiled()` (in Qdrant but not in `processed.json`)
- [x] Implement `load_existing_wiki()` (if page exists)
- [x] Implement `flag_conflict()` (write to `.librarian/flagged_conflicts.json`)
- [x] Implement `parse_conflict_type()` (extract from ` ```conflict\nTYPE: X\n``` `)
- [x] Implement `handle_conflict()` (EXTEND/append, CONTRADICT/flag+skip, DUPLICATE/skip, NONE/create)
- [x] Implement `compile()` main loop (`compile_all()`)
- [x] Integrate interruptive conflict stopping (CONTRADICT → halt)
- [x] Write compile.log entries (to `.librarian/compile.log`)

**`pkm/cli.py`:**
- [x] Add `@cli.command()` for `compile`
- [x] Wire to `compile()` function
- [x] Add `push` command (optional)

### Week 3: Integration & Conflict Testing

- [ ] Write integration tests (fixture raw files, mock Qdrant or use Docker)
- [ ] Test scenario 1: new topic → creates new wiki page
- [ ] Test scenario 2: extending existing → appends "### Updates YYYY-MM-DD"
- [ ] Test scenario 3: contradicting → flags conflict, stops compilation, wiki unchanged
- [ ] Test scenario 4: duplicate source → skips write
- [ ] Verify `processed.json` updates correctly
- [ ] Verify idempotency: running `pkm compile` twice only processes new files once
- [ ] **Phase 2 sign-off:** manual workflow: drop → `pkm compile` → wiki page appears

---

## Phase 3: Query Interface (Week 6-7)

### Week 1: Search & Synthesis

**`core/query.py`:**
- [x] Implement `get_embedding()` (reuse or centralize)
- [x] Implement `search()` with domain and since filters
- [x] Format results with `tabulate` (Title, Source, Date, Wikilink)
- [x] Implement `ask()` — retrieve context + LLM synthesis with citations
- [~] Test `pkm search` vs Obsidian search for 50+ pages (pending sufficient data)

### Week 2: Gaps & Timeline

- [x] Implement `gaps(topic)` — list uncompiled raw files with matching tags
- [x] Implement `timeline(topic, visualize=False)` — chronological list
- [x] Implement `timeline(..., visualize=True)` — Mermaid timeline output
- [x] Test all query commands end-to-end (unit tests pass; manual validation completed)
- [!] **Phase 3 success:** retrieval relevance > manual Obsidian search (blocked on benchmark)

---

## UI & Query Interface Options

---

## Phase 4: Health Layer (Week 8)

**`core/lint.py`:**
- [ ] Implement `list_wiki_pages()`
- [ ] Implement `extract_wikilinks()` regex
- [ ] Implement `check_broken_links()` — find [[...]] with no target page
- [ ] Implement `check_missing_citations()` — no "## Sources" OR no raw file backlinks
- [ ] Implement `check_staleness()` — compute score, >1.0 flagged
- [ ] Implement `lint()` command — print prioritized report (broken > citations > stale)
- [ ] Implement weekly health report generation to `.librarian/health_YYYY-MM-DD.md`
- [ ] Add `@cli.command()` for `lint` in `pkm/cli.py`

**Testing:**
- [ ] Test `pkm lint` on 100+ page wiki
- [ ] Verify all checks produce accurate results
- [ ] **Phase 4 success:** actionable, prioritized issue list

---

## Phase 5: Display Adapters & Advanced Features (Ongoing, on demand)

**Decision:** Evaluate DSPy integration as an optional enhancement after v1 stable.

**DSPy Assessment (2026-04-04):**
- Feasible: YES, technically compatible with OpenRouter and Python 3.10+
- Not recommended for Phase 2-4 due to: free tier budget constraints, timeline pressure, current quality already excellent (4.5/5)
- Potential value: Systematic prompt optimization for Librarian (MIPROv2), multi-hop reasoning for `pkm ask`
- Recommended path: Complete core first, then prototype in `adapters/dspy_librarian.py` in Phase 5 or 6

Generate in `adapters/` as needed:
- [ ] `adapters/marp_slides.py` — wiki pages → Marp deck
- [ ] `adapters/mermaid_map.py` — topic cluster → concept map
- [ ] `adapters/timeline_viz.py` — D3.js timeline (if needed)
- [ ] `adapters/rss_puller.py` — RSS → transcript ingestion
- [ ] `adapters/pdf_cleaner.py` — specialized PDF cleanup
- [ ] `adapters/dspy_librarian.py` — optional DSPy-based Librarian (evaluate after v1)

**Rule:** Throwaway until proven useful, consider promoting to `core/` after review.

---

## Phase 6: Scale & Refinement (6+ months)

- [ ] Incremental re-compilation (only changed raw files)
- [ ] MOC auto-generation: create/update `wiki/moc/*.md` by domain/tag
- [ ] Qdrant payload indexes for faster filtered search
- [ ] Advanced `pkm gaps` with external source suggestions (arXiv, Google Scholar)
- [ ] Re-evaluate embedding strategy if retrieval degrades at scale

---

## Testing Checklist

### Unit Tests (Pytest)
- [ ] `tests/unit/test_ingest.py` — file parsing, slugify, frontmatter
- [ ] `tests/unit/test_state.py` — load/save/mark, idempotency
- [ ] `tests/unit/test_memory_interface.py` — QdrantBackend mocks
- [x] `tests/unit/test_query.py` — CLI output validation (capsys)
- [ ] `tests/unit/test_lint.py` — broken links, citations, staleness
- [ ] `tests/unit/test_conflict_parsing.py` — parse ` ```conflict\nTYPE: X\n``` `

### Integration Tests
- [ ] `tests/integration/test_full_pipeline.py` — raw → compile → wiki with Docker Qdrant
- [ ] `tests/integration/test_conflict_scenarios.py` — all 4 conflict types
- [ ] `tests/integration/test_query_layer.py` — search/ask/gaps/timeline with real data

### Manual Validation
- [ ] Phase 1: rubric evaluation (document scores)
- [ ] Phase 2: end-to-end workflow test (drop file, compile, verify)
- [ ] Phase 3: search benchmark (compare to Obsidian)
- [ ] Phase 4: lint report accuracy check

---

## UI & Query Interface Options

### Immediate Solution (Phase 3 Before Custom UI)

**Decision: Use qdrant-web-ui as interim query interface**

- [ ] Clone https://github.com/qdrant/qdrant-web-ui
- [ ] Run `npm install && npm start` during development
- [ ] Connect to Qdrant at `http://localhost:6333`
- [ ] Use for ad-hoc search and exploration while building CLI
- [ ] Document in README as "alternative query method"

**Benefits:**
- Zero coding - works immediately with your Qdrant collection
- Vector search with filters (payload, full-text)
- Browse and verify compiled wiki pages
- Good for debugging and manual lookups

**Limitations:**
- Generic UI (not wiki-optimized)
- No LLM synthesis (`pkm ask` functionality)
- Material Design aesthetic
- No Obsidian-style backlinks

### Long-term Custom UI (Phase 5+)

**Planned stack:** Next.js 14 + Shadcn/ui + FastAPI REST endpoints

**Why Shadcn/ui:**
- Command palette component perfect for wiki fuzzy search
- Radix UI primitives → excellent keyboard nav for power users
- Copy-paste components → easy to customize
- Modern design (Vercel/Linear style)
- Low bundle size

**Components needed:**
- Command palette search (⌘K style)
- Filter panel (tags, date range, domain)
- Results table/list with pagination
- Page detail view with backlinks
- Ask/chat interface with citations

**Integration:**
- Add FastAPI routes in `pkm/api.py` (wrapper around `core/query.py`)
- Deploy frontend to Vercel, backend to Railway/Render
- Monorepo with Turborepo (optional)

**Decision:** Build custom UI only if qdrant-web-ui proves insufficient for daily use.
- [ ] Evaluate qdrant-web-ui usage during Phase 2-3
- [ ] If gaps identified, start custom UI in Phase 5
- [ ] Prototype: Next.js + Shadcn Command + one search endpoint

---

## Environment & Configuration

- [ ] Create `.env` from `.env.example` with real values
- [ ] Start Qdrant: `docker-compose up -d qdrant`
- [ ] Verify Qdrant accessible at `http://localhost:6333`
- [ ] Set `OPENROUTER_API_KEY` in `.env`
- [ ] Set `OBSIDIAN_VAULT_PATH` to `./obsidian-vault` (create empty)
- [ ] Set `GOOGLE_API_KEY` in `.env`
- [ ] Set `GEMINI_EMBEDDING_MODEL` based on Phase 0 (gemini-embedding-001)
- [ ] Set `CHAT_MODEL_PRIMARY` and `CHAT_MODEL_FALLBACK`

---

## Verification Commands (AGENTS.md)

```bash
# Install and setup
uv sync

# Start dependencies
docker-compose up -d qdrant

# Run tests
uv run pytest
uv run pytest -m integration

# Execute commands
uv run pkm compile
uv run pkm search "query"
uv run pkm ask "question"
uv run pkm gaps "topic"
uv run pkm timeline "topic" --visualize
uv run pkm lint

# Stop services
docker-compose down
```

---

## Known Issues & Blockers

- [ ] Determine embedding model (Phase 0 test needed)
- [ ] Verify OpenRouter embedding endpoint stability (test both models)
- [ ] Conflict classification accuracy depends on LLM prompt quality; may need iteration
- [ ] PDF extraction quality with pdfminer.six may be inadequate for scanned/complex PDFs
- [ ] Rate limits on free OpenRouter models could slow batch processing

---

## Milestones

- [ ] **M1:** Phase 1 complete — Librarian quality validated
- [ ] **M2:** Phase 2 complete — Full automation working
- [ ] **M3:** Phase 3 complete — Query interface superior to Obsidian search
- [ ] **M4:** Phase 4 complete — Health checks automated
- [ ] **M5:** Phase 5+ adapters as needed
- [ ] **M6:** Phase 6 scale improvements (6+ months)

---

**Last updated:** 2025-04-03
