# Architecture — Lumbung Ilmu (PKM)

## Tech Stack Overview

- **Language:** Python 3.10+
- **Package manager:** UV
- **Vector DB:** Qdrant (Docker)
- **LLM API:** OpenRouter (free models)
- **Embedding API:** Google AI Studio (Gemini embeddings)
- **CLI:** Click
- **Testing:** pytest
- **Obsidian:** Vault at `./obsidian-vault`

## Entry Points

- **CLI:** `pkm` — commands: `compile`, `search`, `ask`, `gaps`, `timeline`, `lint`
- **Manual scripts:** `scripts/manual_librarian.py` (Phase 1)

## Directory Structure

```
pkm/
├── raw/                      # Ingestion input (write-once, YAML frontmatter)
├── wiki/
│   └── concepts/             # Compiled wiki pages (Obsidian)
├── curated/                  # Human-only zone (never automated)
├── core/                     # Frozen scripts (human-written)
│   ├── ingest.py            # Text extraction + frontmatter
│   ├── push_to_brain.py     # Push to Qdrant with embeddings
│   ├── compile.py           # Orchestration, conflict handling
│   ├── state.py             # processed.json CRUD
│   ├── query.py             # Search, ask, gaps, timeline
│   └── lint.py              # Health checks
├── memory/                   # Vector DB abstraction
│   ├── interface.py         # MemoryBackend ABC
│   └── qdrant_backend.py    # Qdrant implementation
├── .librarian/              # State files
│   ├── processed.json       # Single source of truth
│   ├── flagged_conflicts.json
│   └── compile.log
├── tests/                   # Unit and integration tests
├── docs/                    # Project documentation (this file lives here in the reference)
├── AGENTS.md                # Agent behavior rules
├── DECISIONS.md             # Decision log
├── pyproject.toml
└── README.md
```

## Data Flow

```mermaid
flowchart TD
    A[Raw Sources<br/>Markdown, PDFs] --> B[Librarian AI<br/>Classification & Extraction]
    B --> C{Conflict Check}
    C -->|CONTRADICT| D[❌ Stop - Manual Review]
    C -->|EXTEND| E[✅ Append to Existing]
    C -->|NONE| F[✅ Create New Page]
    E --> G[Qdrant Vector DB]
    F --> G
    G --> H[Obsidian Wiki]
    G --> I[Search & Query]
    I --> J[Results]
    
    style A fill:#e1f5fe
    style B fill:#f3e5f5
    style C fill:#fff3e0
    style D fill:#ffebee
    style E fill:#e8f5e8
    style F fill:#e8f5e8
    style G fill:#f1f8e9
    style H fill:#e0f2f1
    style I fill:#f5f5f5
    style J fill:#fafafa
```

## Key Patterns

- **Frozen core:** Files in `core/` are never modified without a DECISIONS.md entry.
- **Single source of truth:** `.librarian/processed.json` tracks compiled state; frontmatter status ignored.
- **Conflict protocol:** Librarian classifies as EXTEND/CONTRADICT/DUPLICATE/NONE; CONTRADICT stops compilation and flags for human review.
- **Idempotency:** All operations safe to re-run; state checks use set lookups.

## External Dependencies

- **Qdrant:** Docker container at `http://localhost:6333`
- **OpenRouter:** API key for LLM calls
- **Google AI Studio:** API key for embeddings
