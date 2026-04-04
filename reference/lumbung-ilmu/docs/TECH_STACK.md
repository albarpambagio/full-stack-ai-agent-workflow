# PKM System — Technical Stack

## Core Technologies

- **Language:** Python 3.10+
- **Package manager:** UV (lockfile, `uv run`)
- **Vector DB:** Qdrant (Docker)
- **LLM API:** OpenRouter (free models)
- **Embedding API:** OpenRouter
- **CLI:** Click
- **Testing:** pytest, pytest-mock, pytest-cov
- **Obsidian:** New vault at `./obsidian-vault`

## Libraries (pyproject.toml)

```toml
dependencies = [
    "openai>=1.0.0",
    "pydantic-ai>=0.0.14",
    "python-frontmatter>=1.0.0",
    "beautifulsoup4>=4.12.0",
    "pdfminer.six>=20221105",
    "pypandoc>=1.14",
    "watchdog>=4.0.0",
    "qdrant-client>=1.7.0",
    "python-dotenv>=1.0.0",
    "click>=8.1.0",
    "tabulate>=0.9.0",
]
```

## Component Boundaries

- **`core/`** — Frozen scripts (human-written, versioned). Never modify without DECISIONS.md entry.
- **`memory/`** — Vector DB abstraction layer (MemoryBackend ABC + Qdrant implementation)
- **`adapters/`** — Throwaway, on-demand scripts for visualizations and special ingest cases
- **`tests/`** — Unit and integration tests (pytest)
- **`.librarian/`** — State files (processed.json, flagged_conflicts.json, compile.log)

## File Conventions

- **Raw files:** `raw/YYYY-MM-DD_slug.md` (YAML frontmatter)
- **Wiki pages:** `wiki/concepts/YYYY-MM-DD_slug.md`
- **State entry:**
  ```json
  {
    "raw_path": "raw/2025-07-14_paper.md",
    "compiled_at": "2025-07-14T10:30:00",
    "wiki_path": "wiki/concepts/Vector_Databases.md"
  }
  ```
- **Conflict flag:**
  ```json
  {
    "wiki_page": "wiki/concepts/Vector_Databases.md",
    "conflict_source": "raw/2025-07-15_new_paper.md",
    "flagged_at": "2025-07-15T14:20:00",
    "summary": "New source contradicts existing content...",
    "resolved": false
  }
  ```

## Environment Variables (.env)

```env
OPENROUTER_API_KEY=sk-or-v1-...
QDRANT_URL=http://localhost:6333
OBSIDIAN_VAULT_PATH=./obsidian-vault
EMBEDDING_MODEL=openai/text-embedding-3-small[:free]
CHAT_MODEL_PRIMARY=meta-llama/llama-3.3-70b-instruct[:free]
CHAT_MODEL_FALLBACK=microsoft/wizardlm-2-7b[:free]
```

## Quality Standards

- **Idempotency:** All operations safe to re-run
- **Single source of truth:** `.librarian/processed.json` only (ignore frontmatter status)
- **Conflict protocol:** Never overwrite; append or flag
- **Staleness scoring:** `days_since_capture / half_life` with domain-specific profiles

---

*See IMPLEMENTATION_PLAN.md for full phase-by-phase details.*
