# PKM System Implementation Plan (Final v3)

**Based on Blueprint v3** | Qdrant vector DB | OpenRouter free models only | Python + UV | New Obsidian vault

---

## **Design Decisions (Final)**

| Decision | Choice |
|----------|--------|
| Vector DB | Qdrant (Docker) with `MemoryBackend` abstraction |
| LLM source | OpenRouter free models only (no local), with fallback chain |
| Embedding model | Test both `text-embedding-3-small` and `bge-small-en-v1.5` in Phase 1; pick best |
| Package manager | UV (lockfile, script integration) |
| State authority | `.librarian/processed.json` only; ignore frontmatter `status` |
| Conflict detection | Librarian outputs structured `TYPE: EXTEND\|CONTRADICT\|DUPLICATE\|NONE`; `compile.py` fetches existing page and includes in LLM context |
| Conflict workflow | Interruptive: stop on first conflict, notify user immediately |
| `pkm gaps` semantics | List uncompiled raw files whose tags/domain match topic (backlog reminder) |
| Ingestion stack | BeautifulSoup + pdfminer.six + pypandoc; `unstructured` optional upgrade |
| Staleness lint | Report only (Option A); no auto-fix |
| MOC format | One MOC per domain/tag (e.g., `wiki/moc/Vector_Databases.md`) |
| Rate limit budget | Strictly free tier; no paid buffer |
| Phase 1 metric | Rubric: Completeness/Accuracy/Structure/Usability (1-5 each), avg ≥3.5 AND total time <150min |

---

## **Complete File Structure**

```
pkm/
├── raw/                        # Write-once ingestion input
├── wiki/
│   └── concepts/              # Compiled pages (MOC added in Phase 6)
├── curated/                   # Human-only zone
├── assets/
├── adapters/                  # Throwaway scripts
├── core/                      # Frozen, human-written
│   ├── ingest.py             # Text extraction + YAML
│   ├── push_to_brain.py      # Ingest → Qdrant (embeddings + metadata)
│   ├── compile.py            # Orchestration, conflict handling, wiki writes
│   ├── state.py              # processed.json CRUD
│   ├── query.py              # Search, ask, gaps, timeline
│   └── lint.py               # Health checks
├── memory/                    # Vector DB abstraction
│   ├── __init__.py
│   ├── interface.py          # MemoryBackend ABC
│   └── qdrant_backend.py     # Qdrant implementation
├── .librarian/
│   ├── processed.json        # SINGLE SOURCE OF TRUTH
│   ├── flagged_conflicts.json
│   └── compile.log
├── tests/
│   ├── unit/
│   └── integration/
├── .env.example
├── .gitignore
├── pyproject.toml
├── uv.lock
├── docker-compose.yml        # Qdrant only
├── README.md
└── AGENTS.md                 # Verification/commit commands
```

---

## **Phase 0: Pre-Phase 1 Setup (Day 0)**

Before starting Day 1, verify environment:

1. **Install UV:** `pip install uv` (or see https://docs.astral.sh/uv/)
2. **Install Docker:** for Qdrant
3. **Get OpenRouter API key:** from https://openrouter.ai/settings
4. **Choose Obsidian vault location:** will be `./obsidian-vault` (create empty)

**Day 0 tasks:**
```bash
# Test embedding APIs (determine which model to use)
python -c "
import openai, os
client = openai.OpenAI(api_key=os.getenv('OPENROUTER_API_KEY'), base_url='https://openrouter.ai/api/v1')
for model in ['openai/text-embedding-3-small[:free]', 'BAAI/bge-small-en-v1.5[:free]']:
    try:
        r = client.embeddings.create(model=model, input=['test'])
        print(f'{model}: OK, dim={len(r.data[0].embedding)}')
    except Exception as e:
        print(f'{model}: FAILED - {e}')
"
# Record which model works and dimension; decide before Day 3
```

---

## **Phase 1: Minimum Viable Loop (2 weeks)**

**Goal:** Validate Librarian editorial quality with manual process.

**Deliverables:**
- [ ] `core/ingest.py` (manual run)
- [ ] `memory/qdrant_backend.py` (initial version)
- [ ] Manual Librarian invoke script
- [ ] Evaluation via rubric (≥3.5 avg AND <150 min total)

### Day 1-2: Scaffold & Dependencies

```bash
uv init pkm
uv add openai pydantic-ai python-frontmatter beautifulsoup4 pdfminer.six pypandoc pytest python-dotenv qdrant-client click tabulate
```

Create:
- Folder structure (as above)
- `.env.example`:
  ```env
  GOOGLE_API_KEY=...  # Google AI Studio API key
  OPENROUTER_API_KEY=sk-or-v1-...
  QDRANT_URL=http://localhost:6333
  OBSIDIAN_VAULT_PATH=./obsidian-vault
  GEMINI_EMBEDDING_MODEL=gemini-embedding-001  # or gemini-embedding-2-preview
  CHAT_MODEL_PRIMARY=stepfun/step-3.5-flash:free
  CHAT_MODEL_FALLBACK=meta-llama/llama-3.3-70b-instruct:free,qwen/qwen-3.6-plus:free,nvidia/nemotron-3-super-ib:free
  ```
- `pyproject.toml` with project scripts: `pkm = "pkm.cli:cli"`
- `.gitignore`: venv, __pycache__, .env, .librarian/, qdrant_data/, obsidian-vault/, uv.lock

**`README.md`:** project overview, directory map, quickstart.

### Day 3-4: Ingest Prototype

**`core/ingest.py`:**
```python
import frontmatter
from datetime import datetime
import re

def slugify(text: str) -> str:
    # Convert to lowercase, replace spaces/special chars with hyphens, keep alphanum
    slug = re.sub(r'[^a-z0-9]+', '-', text.lower()).strip('-')
    return slug[:50]

def ingest_file(filepath: str) -> tuple[dict, str]:
    """Parse file, extract clean text, generate metadata dict and text content."""
    # Read file based on extension
    # Extract title: from filename or first heading if markdown
    # date_captured: today (YYYY-MM-DD)
    # domain: heuristic (e.g., from folder name or default 'general')
    # tags: simple keyword extraction (top 5 nouns, stopword removal)
    # staleness_profile: default 'research'
    # frontmatter dict: title, source (if available), date_captured, domain, tags, staleness_profile
    # Return (frontmatter_dict, clean_text)
    
def write_ingested_file(metadata: dict, content: str, original_filename: str):
    """Write to raw/ with date-prefixed slugified title"""
    date_str = datetime.now().strftime('%Y-%m-%d')
    title_slug = slugify(metadata['title'])
    out_path = f"raw/{date_str}_{title_slug}.md"
    post = frontmatter.Post(content, **metadata)
    with open(out_path, 'w') as f:
        f.write(frontmatter.dumps(post))
    return out_path
```

**Test:** Process 3 files (PDF paper, HTML article, Markdown docs). Verify YAML frontmatter correct.

### Day 5-6: Manual Librarian Loop

**`scripts/manual_librarian.py`:**
```python
import os
from openai import OpenAI
from google import genai
from pkm.memory.qdrant_backend import QdrantBackend
from pkm.core.state import load_processed

LIBRARIAN_PROMPT = """[The full prompt from final section]"""

# Gemini client for embeddings
genai_client = genai.Client(api_key=os.getenv('GOOGLE_API_KEY'))
GEMINI_EMBEDDING_MODEL = os.getenv('GEMINI_EMBEDDING_MODEL', 'gemini-embedding-001')

def get_embedding(text: str) -> list[float]:
    result = genai_client.models.embed_content(
        model=f"models/{GEMINI_EMBEDDING_MODEL}",
        contents=text,
    )
    return result.embeddings[0].values

def get_memory_context(query_vector, top_k=5):
    backend = QdrantBackend(os.getenv('QDRANT_URL'))
    results = backend.search(query_vector, top_k=top_k)
    return "\n".join([f"Title: {r['title']}\nSource: {r['source']}\nExcerpt: {r['text'][:500]}..." for r in results])

def call_librarian(raw_text: str, context: str, existing_page: str = None) -> str:
    # OpenRouter client for chat
    client = OpenAI(api_key=os.getenv('OPENROUTER_API_KEY'), base_url="https://openrouter.ai/api/v1")
    user_msg = f"Raw content:\n{raw_text[:4000]}\n\n"
    if context:
        user_msg += f"Related context from memory:\n{context}\n\n"
    if existing_page:
        user_msg += f"Existing wiki page to update:\n{existing_page[:2000]}\n\n"
    response = client.chat.completions.create(
        model=os.getenv('CHAT_MODEL_PRIMARY'),
        messages=[
            {"role": "system", "content": LIBRARIAN_PROMPT},
            {"role": "user", "content": user_msg}
        ],
        temperature=0.3,
        max_tokens=2000
    )
    return response.choices[0].message.content
```

**Workflow:**
1. Pick 5 raw sources (diverse)
2. For each:
   - Get embedding, search Qdrant for related (initially empty, but handle gracefully)
   - Call `call_librarian()` manually from Python REPL or script
   - Copy output to `wiki/concepts/YYYY-MM-DD_slug.md`
3. Manually write equivalent pages (time yourself: max 30 min each)

### Day 7: Evaluation

Use rubric (Completeness/Accuracy/Structure/Usability, 1-5 each).

**Pass:** Average ≥3.5 AND total generate+edit time < 150 minutes.

- If fail: iterate prompt (max 3 attempts total), then reassess
- If pass: proceed to Phase 2

---

## **Phase 2: Stable Core (3 weeks)**

**Goal:** Full automation from raw → wiki.

**Deliverables:**
- [ ] `memory/qdrant_backend.py` production-ready
- [ ] `core/state.py` (processed.json CRUD)
- [ ] `core/push_to_brain.py`
- [ ] `core/compile.py`
- [ ] `pkm compile` CLI command
- [ ] Conflict protocol (interruptive, with LLM classification)
- [ ] `pkm` CLI entry point

**Success:** `pkm compile` processes all uncompiled raw files; wiki pages appear; conflicts stop and notify.

### Week 1: Memory & State

**`memory/interface.py`:**
```python
from abc import ABC, abstractmethod
from typing import List, Dict, Optional

class MemoryBackend(ABC):
    @abstractmethod
    def add_document(self, vector: List[float], metadata: dict, id: str): pass

    @abstractmethod
    def search(self, query_vector: List[float], filters: Optional[dict] = None, top_k: int = 10) -> List[dict]:
        """Return list of results with at least: id, score, payload (metadata + text)"""
        pass

    @abstractmethod
    def get_by_id(self, document_id: str) -> Optional[dict]: pass
```

**`memory/qdrant_backend.py`:**
```python
from qdrant_client import QdrantClient
from qdrant_client.http.models import PointStruct, Filter, FieldCondition, MatchValue
from .interface import MemoryBackend

class QdrantBackend(MemoryBackend):
    def __init__(self, url="http://localhost:6333", collection_name="pkm"):
        self.client = QdrantClient(url=url)
        self.collection = collection_name
        self._ensure_collection()

    def _ensure_collection(self):
        collections = self.client.get_collections().collections
        if not any(c.name == self.collection for c in collections):
            self.client.create_collection(
                collection_name=self.collection,
                vectors_config={"size": 1536, "distance": "Cosine"}  # adjust size based on embedding model
            )

    def add_document(self, vector, metadata, id):
        self.client.upsert(
            collection_name=self.collection,
            points=[PointStruct(id=id, vector=vector, payload=metadata)]
        )

    def search(self, query_vector, filters=None, top_k=10):
        query_filter = None
        if filters:
            conditions = []
            for key, value in filters.items():
                conditions.append(FieldCondition(key=key, match=MatchValue(value=value)))
            query_filter = Filter(must=conditions)
        results = self.client.search(
            collection_name=self.collection,
            query_vector=query_vector,
            query_filter=query_filter,
            limit=top_k
        )
        return [
            {"id": r.id, "score": r.score, **r.payload}
            for r in results
        ]

    def get_by_id(self, document_id):
        result = self.client.retrieve(collection_name=self.collection, ids=[document_id])
        return result[0].payload if result else None
```

**`core/state.py`:**
```python
import json
from pathlib import Path
from typing import List, Dict

STATE_FILE = Path(".librarian/processed.json")

def load_processed() -> List[Dict]:
    if STATE_FILE.exists():
        with open(STATE_FILE) as f:
            return json.load(f)
    return []

def save_processed(data: List[Dict]):
    STATE_FILE.parent.mkdir(parents=True, exist_ok=True)
    with open(STATE_FILE, 'w') as f:
        json.dump(data, f, indent=2)

def mark_processed(raw_path: str, wiki_path: str):
    data = load_processed()
    data.append({
        "raw_path": raw_path,
        "compiled_at": datetime.now().isoformat(),
        "wiki_path": wiki_path
    })
    save_processed(data)

def get_processed_paths() -> set:
    return {p['raw_path'] for p in load_processed()}
```

**Tests:** `tests/unit/test_state.py` — load/save/mark_processed idempotency

### Week 2: Push & Compile

**`core/push_to_brain.py`:**
```python
from pkm.core.ingest import ingest_file
from pkm.memory.qdrant_backend import QdrantBackend
from pkm.core.state import get_processed_paths
import hashlib

def push_unprocessed():
    backend = QdrantBackend()
    processed_paths = get_processed_paths()
    
    for raw_file in Path("raw").glob("*.md"):
        if str(raw_file) not in processed_paths:
            metadata, text = ingest_file(str(raw_file))
            # Generate embedding
            embedding = get_embedding(text)  # implement (OpenRouter API call)
            # Use hash of raw file path as ID (deterministic)
            doc_id = hashlib.sha256(str(raw_file).encode()).hexdigest()[:16]
            # Store in Qdrant with metadata (include raw_path for traceability)
            metadata['raw_path'] = str(raw_file)
            metadata['text'] = text[:5000]  # store excerpt for context
            backend.add_document(vector=embedding, metadata=metadata, id=doc_id)
            print(f"Pushed {raw_file} to memory")
```

**`core/compile.py`:**
```python
from pkm.core.state import load_processed, mark_processed
from pkm.memory.qdrant_backend import QdrantBackend
from pkm.core.query import call_librarian  # extract from manual script
from pathlib import Path
import re

def slugify(text: str) -> str:
    # Same as ingest
    ...

def find_uncompiled():
    processed_paths = get_processed_paths()
    uncompiled = []
    for raw_file in Path("raw").glob("*.md"):
        if str(raw_file) not in processed_paths:
            uncompiled.append(str(raw_file))
    return uncompiled

def load_existing_wiki(wiki_path: Path) -> str:
    if wiki_path.exists():
        return wiki_path.read_text()
    return ""

def flag_conflict(wiki_path: Path, raw_file: str, summary: str):
    flag_file = Path(".librarian/flagged_conflicts.json")
    flags = []
    if flag_file.exists():
        with open(flag_file) as f:
            flags = json.load(f)
    flags.append({
        "wiki_page": str(wiki_path),
        "conflict_source": raw_file,
        "flagged_at": datetime.now().isoformat(),
        "summary": summary,
        "resolved": False
    })
    with open(flag_file, 'w') as f:
        json.dump(flags, f, indent=2)
    print(f"CONFLICT FLAGGED: {wiki_path} from {raw_file} — {summary}")

def parse_conflict_type(response: str) -> str:
    match = re.search(r'```conflict\nTYPE: (\w+)\n```', response)
    return match.group(1) if match else 'NONE'

def handle_conflict(wiki_path: Path, raw_file: str, new_content: str, existing_content: str, conflict_type: str):
    if conflict_type == 'EXTEND':
        # Append with date header
        date_str = datetime.now().strftime('%Y-%m-%d')
        section = f"\n\n### Updates {date_str}\n{new_content}"
        with open(wiki_path, 'a') as f:
            f.write(section)
        print(f"Appended to {wiki_path}")
        return True
    elif conflict_type == 'CONTRADICT':
        summary = f"New source contradicts existing content. Librarian detected conflict."
        flag_conflict(wiki_path, raw_file, summary)
        return False  # skip write
    elif conflict_type == 'DUPLICATE':
        print(f"Duplicate source detected for {wiki_path}, skipping content write")
        return False  # skip write (source already cited)
    else:  # NONE or unexpected
        # New page
        wiki_path.parent.mkdir(parents=True, exist_ok=True)
        wiki_path.write_text(new_content)
        print(f"Created {wiki_path}")
        return True

def compile():
    uncompiled = find_uncompiled()
    backend = QdrantBackend()
    for raw_file_str in uncompiled:
        raw_file = Path(raw_file_str)
        print(f"Processing {raw_file}...")
        
        # Get raw content and metadata
        metadata, text = ingest_file(raw_file_str)
        
        # Get memory context
        embedding = get_embedding(text)
        context_results = backend.search(embedding, top_k=5)
        context = "\n".join([f"Title: {r.get('title')}\nSource: {r.get('source')}\nExcerpt: {r.get('text', '')[:500]}..." for r in context_results])
        
        # Check for existing wiki page (topic match)
        title_slug = slugify(metadata['title'])
        wiki_path = Path(f"wiki/concepts/{title_slug}.md")
        existing_content = load_existing_wiki(wiki_path)
        
        # Call Librarian with context + existing page (if any)
        response = call_librarian(text, context, existing_content if existing_content else None)
        
        # Parse conflict type and clean content
        conflict_type = parse_conflict_type(response)
        clean_content = re.sub(r'```conflict.*?```', '', response, flags=re.DOTALL).strip()
        
        # Handle write/append/flag based on conflict_type
        success = handle_conflict(wiki_path, raw_file_str, clean_content, existing_content, conflict_type)
        
        if success:
            mark_processed(raw_file_str, str(wiki_path))
            with open('.librarian/compile.log', 'a') as log:
                log.write(f"{datetime.now().isoformat()} compiled {raw_file_str} → {wiki_path} (conflict: {conflict_type})\n")
        
        # If CONTRADICT flagged, stop compilation (interruptive)
        if conflict_type == 'CONTRADICT':
            print("\n*** COMPILATION STOPPED DUE TO CONFLICT. Review .librarian/flagged_conflicts.json ***\n")
            break

if __name__ == "__main__":
    compile()
```

**`pkm` CLI entry point (`pkm/cli.py`):**
```python
import click
from pkm.core.compile import compile as compile_cmd
from pkm.core.query import search, ask, gaps, timeline
from pkm.core.lint import lint as lint_cmd

@click.group()
def cli():
    pass

@cli.command()
def compile():
    """Process uncompiled raw files into wiki pages"""
    compile_cmd()

@cli.command()
@click.argument('query')
@click.option('--domain', default=None)
@click.option('--since', default=None, type=int)
@click.option('--limit', default=10, type=int)
def search(query, domain, since, limit):
    search(query, domain, since, limit)

@cli.command()
@click.argument('question')
def ask(question):
    ask(question)

@cli.command()
@click.argument('topic')
def gaps(topic):
    gaps(topic)

@cli.command()
@click.argument('topic')
@click.option('--visualize', is_flag=True)
def timeline(topic, visualize):
    timeline(topic, visualize)

@cli.command()
def lint():
    lint_cmd()
```

**Tests:** End-to-end integration test with 10 fixture raw files, mock Qdrant, verify compile produces correct wiki pages.

### Week 3: Integration & Conflict Testing

- **Test scenarios:**
  1. New topic → creates new wiki page
  2. New doc extends existing → append with "### Updates YYYY-MM-DD"
  3. New doc contradicts existing → flag, stop compilation, file remains unchanged
  4. Duplicate source → skip content, no flag
- Verify `processed.json` updates correctly
- Verify idempotency: running `pkm compile` twice processes same set of raw files only once
- **Phase 2 sign-off:** Manual workflow: drop file in `raw/` → `uv run pkm compile` → wiki page appears (or conflict flag)

---

## **Phase 3: Query Interface (2 weeks)**

**Goal:** Retrieval beats Obsidian search.

**Deliverables:**
- [ ] `pkm search` with filters
- [ ] `pkm ask` (LLM synthesis)
- [ ] `pkm gaps` (uncompiled files by topic)
- [ ] `pkm timeline` (chronological)
- [ ] Success: relevance > manual search
- [ ] **Interim UI:** Use qdrant-web-ui (standalone React app) for visual search during development

### Week 1: Search & Synthesis

**`core/query.py`:**
```python
from google import genai
from pkm.memory.qdrant_backend import QdrantBackend
from pkm.core.state import load_processed
from tabulate import tabulate
import re
import os
from datetime import datetime, timedelta
from pathlib import Path

genai_client = genai.Client(api_key=os.getenv('GOOGLE_API_KEY'))
GEMINI_EMBEDDING_MODEL = os.getenv('GEMINI_EMBEDDING_MODEL', 'gemini-embedding-001')

def get_embedding(text: str) -> list[float]:
    result = genai_client.models.embed_content(
        model=f"models/{GEMINI_EMBEDDING_MODEL}",
        contents=text,
    )
    return result.embeddings[0].values

def search(query: str, domain: str = None, since: int = None, limit: int = 10):
    backend = QdrantBackend()
    embedding = get_embedding(query)
    filters = {}
    if domain:
        filters['domain'] = domain
    if since:
        cutoff = (datetime.now() - timedelta(days=since)).isoformat()
        filters['date_captured'] = {'gte': cutoff}
    results = backend.search(embedding, filters=filters, top_k=limit)
    
    # Format as table
    table = []
    for r in results:
        title = r.get('title', 'Untitled')
        source = r.get('source', '')
        date = r.get('date_captured', '')[:10]
        wiki_path = r.get('wiki_path', '')
        wiki_link = f"[[{Path(wiki_path).stem}]]" if wiki_path else ''
        table.append([title, source, date, wiki_link])
    
    print(tabulate(table, headers=["Title", "Source", "Date", "Wiki"]))
    print(f"\nTotal results: {len(results)}")

def ask(question: str):
```

### Week 2: Gaps & Timeline

```python
def gaps(topic: str):
    """List raw files with topic tag that haven't been compiled yet"""
    processed = {p['raw_path'] for p in load_processed()}
    matching_raw = []
    for raw_file in Path("raw").glob("*.md"):
        try:
            meta, _ = ingest_file(str(raw_file))
            tags = meta.get('tags', []) + [meta.get('domain', '')]
            if topic.lower() in [t.lower() for t in tags]:
                matching_raw.append(str(raw_file))
        except:
            continue
    missing = [f for f in matching_raw if f not in processed]
    
    print(f"Uncompiled documents on '{topic}': {len(missing)}")
    for f in missing:
        print(f"- {f}")

def timeline(topic: str, visualize: bool = False):
    """Chronological view of topic evolution"""
    events = []
    # Raw files with topic tag
    for raw_file in Path("raw").glob("*.md"):
        meta, _ = ingest_file(str(raw_file))
        tags = meta.get('tags', []) + [meta.get('domain', '')]
        if topic.lower() in [t.lower() for t in tags]:
            events.append({
                'date': meta['date_captured'],
                'type': 'raw',
                'title': meta['title'],
                'source': meta.get('source', '')
            })
    # Wiki page updates from processed.json
    for entry in load_processed():
        wiki_path = Path(entry['wiki_path'])
        if topic.lower() in wiki_path.stem.lower():
            events.append({
                'date': entry['compiled_at'][:10],
                'type': 'wiki',
                'title': wiki_path.stem,
                'source': ''
            })
    events.sort(key=lambda e: e['date'])
    
    if visualize:
        # Generate Mermaid timeline
        print("```mermaid\ntimeline")
        print(f"    title {topic} Evolution")
        for e in events:
            print(f"    {e['date']} : {e['type']} {e['title']}")
        print("```")
    else:
        for e in events:
            print(f"{e['date']} [{e['type']}] {e['title']}")
```

**Test:** Load with 50+ compiled pages; compare `pkm search` results to Obsidian search for specific queries.

---

## **Phase 4: Health Layer (1 week)**

**Goal:** Keep wiki consistent.

**Deliverables:**
- [ ] `core/lint.py`
- [ ] `pkm lint` command
- [ ] Weekly health report auto-generation

### Week 1: Lint Implementation

**`core/lint.py`:**
```python
import re
from pathlib import Path

WIKI_DIR = Path("wiki/concepts")

def list_wiki_pages():
    return list(WIKI_DIR.glob("*.md"))

def extract_wikilinks(content: str) -> list[str]:
    return re.findall(r'\[\[([^\]]+)\]\]', content)

def check_broken_links():
    all_pages = {p.stem for p in list_wiki_pages()}
    broken = []
    for page in list_wiki_pages():
        content = page.read_text()
        links = extract_wikilinks(content)
        for link in links:
            if link not in all_pages:
                broken.append({"page": page.name, "missing": link})
    return broken

def check_missing_citations():
    incomplete = []
    all_raw_paths = {str(p) for p in Path("raw").glob("*.md")}
    for page in list_wiki_pages():
        content = page.read_text()
        if not re.search(r'## Sources', content):
            incomplete.append({"page": page.name, "issue": "no Sources section"})
        else:
            # Extract URLs between ## Sources and next heading
            sources_section = re.search(r'## Sources\n(.*?)(?:\n##|\Z)', content, re.DOTALL)
            if sources_section:
                urls = re.findall(r'https?://\S+', sources_section.group(1))
                has_raw_backlink = any(any(raw_path in url for raw_path in all_raw_paths) for url in urls)
                if not has_raw_backlink:
                    incomplete.append({"page": page.name, "issue": "Sources lack raw file backlinks"})
    return incomplete

STALENESS_PROFILES = {
    'news': 7,
    'software': 90,
    'research': 365 * 3,
    'evergreen': None
}

def check_staleness():
    stale = []
    for entry in load_processed():
        raw_path = Path(entry['raw_path'])
        try:
            meta, _ = ingest_file(str(raw_path))
            half_life = STALENESS_PROFILES.get(meta.get('staleness_profile', 'research'))
            if half_life:
                captured = datetime.fromisoformat(meta['date_captured'])
                days = (datetime.now() - captured).days
                score = days / half_life
                if score > 1.0:
                    stale.append({
                        "page": Path(entry['wiki_path']).name,
                        "days": days,
                        "profile": meta['staleness_profile'],
                        "score": round(score, 2)
                    })
        except Exception as e:
            print(f"Error checking {raw_path}: {e}")
    return stale

def lint():
    print("Running PKM health checks...\n")
    broken = check_broken_links()
    citations = check_missing_citations()
    stale = check_staleness()
    
    print(f"Broken links: {len(broken)}")
    for b in broken[:10]:  # limit output
        print(f"  - {b['page']}: missing [[{b['missing']}]]")
    if len(broken) > 10:
        print(f"  ... and {len(broken)-10} more")
    
    print(f"\nMissing citations: {len(citations)}")
    for c in citations[:10]:
        print(f"  - {c['page']}: {c['issue']}")
    if len(citations) > 10:
        print(f"  ... and {len(citations)-10} more")
    
    print(f"\nStale pages: {len(stale)}")
    for s in stale[:10]:
        print(f"  - {s['page']}: {s['days']} days ({s['profile']}, score {s['score']})")
    if len(stale) > 10:
        print(f"  ... and {len(stale)-10} more")
    
    # Generate weekly report
    report_path = Path(f".librarian/health_{datetime.now().strftime('%Y-%m-%d')}.md")
    with open(report_path, 'w') as f:
        f.write(f"# Health Report\n\nGenerated: {datetime.now()}\n\n")
        f.write("## Summary\n")
        f.write(f"- Total wiki pages: {len(list_wiki_pages())}\n")
        f.write(f"- Broken links: {len(broken)}\n")
        f.write(f"- Missing citations: {len(citations)}\n")
        f.write(f"- Stale pages: {len(stale)}\n\n")
        if stale:
            f.write("## Stale Pages (review needed)\n")
            for s in stale:
                f.write(f"- [[{s['page']}]] ({s['days']} days, {s['profile']})\n")
    print(f"\nDetailed report: {report_path}")
```

---

## **Librarian System Prompt (Final)**

```
You are the Librarian, an AI editor that converts raw knowledge into structured Obsidian wiki pages.

INPUT:
- Raw content (text from a source file, up to 4000 tokens)
- Related context (list of previously ingested documents with titles, sources, excerpts)
- Existing wiki page content (if this topic already has a page, to handle updates/conflicts)

OUTPUT FORMAT:
1. H1 title: 3-7 words, clear and specific (same as or similar to existing page if updating)
2. Opening summary: 2-3 sentences in your own words (do not copy verbatim from source)
3. ## Key Concepts: 5-8 bullet points of main ideas, each 1-2 sentences
4. ## Sources: numbered list with full URLs, capture dates (YYYY-MM-DD), and 1-sentence descriptions
5. ## Related: bullet list of [[wikilinks]] to existing pages (derived from memory context; if none relevant, write "None yet")

CONFLICT HANDLING:
- Read the existing page (if provided). Determine the relationship:
  - EXTEND: New info adds detail, examples, or nuance without contradicting existing content. Will append new section.
  - CONTRADICT: New info directly opposes or corrects existing claims. Flag for human review; do not overwrite.
  - DUPLICATE: The same source URL is already cited in the existing page. No new content needed.
  - NONE: No existing page, or topic is different.

At the VERY END of your response, include exactly this code block:

```conflict
TYPE: EXTEND | CONTRADICT | DUPLICATE | NONE
```

Choose ONE type based on your analysis.

TONE: Academic, clear, concise. Use [[wikilinks]] for internal links.
OUTPUT ONLY the markdown content followed by the conflict codeblock. No explanations, no preamble.
```

---

## **Testing Strategy**

### Unit Tests (`tests/unit/`)
- `test_ingest.py`: file parsing, slugify, frontmatter generation
- `test_state.py`: load/save/mark_processed, idempotency
- `test_memory_interface.py`: QdrantBackend mocks (use `pytest-mock`)
- `test_query.py`: CLI output validation (use `capsys`)
- `test_lint.py`: broken links, missing citations, staleness detection

### Integration Tests (`tests/integration/`)
- Use `pytest-integration` or custom Docker fixture
- Spin up Qdrant container (`docker-compose up -d qdrant`)
- Load fixture raw files from `tests/fixtures/raw_samples/`
- Run `pkm compile` and verify:
  - Correct wiki pages created
  - `processed.json` updated
  - Conflict scenarios produce expected flags
- Tear down Qdrant after tests

### Validation Checkpoints
- End of Phase 1: Run rubric evaluation manually (no automated test)
- End of Phase 2: `pytest -m integration` passes
- End of Phase 3: `pkm search` benchmark vs Obsidian (subjective but documented)
- End of Phase 4: `pkm lint` runs without errors on test wiki

---

## **Dependencies (pyproject.toml)**

```toml
[project]
name = "pkm"
version = "0.1.0"
requires-python = ">=3.10"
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

[project.scripts]
pkm = "pkm.cli:cli"

[dependency-groups]
dev = [
    "pytest>=8.0.0",
    "pytest-mock>=3.14.0",
    "pytest-cov>=5.0.0",
    "pytest-integration>=0.2.3",
]
```

**UV commands:**
```bash
uv sync              # Install dependencies
uv run pkm compile   # Execute commands
uv run pytest        # Run tests
```

---

## **Risk Mitigation (Final)**

| Risk | Mitigation |
|------|------------|
| OpenRouter free rate limits | Fallback chain (Llama 3.3 → WizardLM 2); batch embedding calls; daily quota monitoring |
| Librarian quality insufficient | Phase 1 objective rubric; max 3 prompt iterations; reject and reconsider if failed |
| Vector search relevance poor | Test both embedding models in Phase 0; tune top_k; add payload indexes later |
| State drift | `processed.json` only; ignore frontmatter; idempotency checks |
| Qdrant data loss | Daily backup: `docker exec pkm-qdrant tar czf /backup/qdrant-$(date +%F).tar.gz /qdrant/storage` |
| PDF extraction poor | Start with pdfminer; upgrade to `unstructured[local-inference]` only if needed |
| Conflict misclassification | Always include existing page in LLM context; conservative: if uncertain, LLM outputs NONE (treated as new page); never overwrite automatically |
| `pkm gaps` imprecise | Document that it's a backlog scanner based on tag matching, not a knowledge gap detector |

---

## **What's Not Included (Yet)**

- MOC auto-generation (Phase 6)
- Display adapters (Phase 5)
- Watchdog file watcher (could add later; not needed for manual `pkm compile`)
- Ontology tuning for Qdrant
- Advanced `pkm gaps` with external source suggestions
- `pkm lint --auto-fix` (consider after manual review validates the staleness callouts)
- **Custom web UI:** Use `qdrant-web-ui` (https://github.com/qdrant/qdrant-web-ui) as interim solution; may build Shadcn/ui frontend in Phase 5+ if needed

---

## **Open Questions (Resolved)**

1. Embedding model: **Test both in Phase 0, pick working + best dimension/quality tradeoff**
2. Staleness lint: **Report only (no auto-fix)**
3. MOC format: **One per domain/tag**
4. Conflict workflow: **Interruptive (stop on first conflict)**
5. Rate limit budget: **Strictly free tier only**

---

## **Phase 1 Success Rubric**

For each of 5 test sources, score 1-5:

| Criterion | What to evaluate |
|-----------|------------------|
| **Completeness** | Are all key concepts from the source captured? Any material omissions? |
| **Accuracy** | Any factual errors, hallucinations, or misrepresentations? |
| **Structure** | Logical organization? Easy to scan? Clear headings? |
| **Usability** | Could you learn the topic from this page alone? Useful after 6 months? |

**Threshold to proceed:**
- Average score across all 4 × 5 pages ≥ **70 points** (3.5 average)
- Total time to generate + edit to final state < **150 minutes** (faster than manual)

---

**Next action:** Confirm plan is ready and say "start execution" to begin writing code.
