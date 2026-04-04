# Decision Log — PKM System

This file records significant technical and architectural decisions made during the PKM project's lifetime. Each entry explains the context, alternatives considered, and rationale.

## Format Guidelines

- Use concise, factual language
- Include specific constraints that eliminated alternatives
- State how you'll know the decision was wrong (verification/triggers)
- Log in chronological order (newest at top)
- Include agent identity (model, tools, prompt version) for AI-made decisions

## Template

```markdown
## YYYY-MM-DD — Short Title

**Decision:** [what was chosen]
**Context:** [problem or goal]
**Alternatives:**
- [Alternative 1]: [specific failing constraint + evidence]
- [Alternative 2]: [specific failing constraint + evidence]
**Rationale:** [why this solution addresses the constraints]
**Consequences:** [trade-offs, risks, future implications]
**Verification:** [how we'll detect this was wrong; escalation triggers]
**Agent identity** (if AI-made):
  - Model: [exact model string]
  - Tools: [list]
  - Prompt version: [vX or hash]
  - Session: [timestamp]
```

---

### 2026-04-04 — Google Gemini AI Studio Embeddings

**Decision:** Use Google Gemini AI Studio for embeddings with `gemini-embedding-001` (or `gemini-embedding-2-preview`) instead of OpenRouter models.

**Context:** Initial attempt to use OpenRouter for embeddings failed due to model misconfiguration (`nvidia/llama-nemotron-embed-vl-1b-v2:free` is a vision model, not text embeddings) and reliability concerns. The only confirmed working OpenRouter embedding (`openai/text-embedding-3-small`) may have usage constraints on free tier. Google Gemini AI Studio offers dedicated embedding models with strong performance and a generous free tier.

**Alternatives:**
- OpenRouter embeddings (`openai/text-embedding-3-small`): earlier failure with wrong model; potential rate limits on free tier
- Local embedding server (BGE-M3, Gemma 300M): requires building separate service, 2GB VRAM may be insufficient dependably; adds architectural complexity
- Google Gemini AI Studio: straightforward API, dedicated embeddings, free tier available — chosen

**Rationale:**
- `gemini-embedding-001` is a high-quality text embedding model (768 dimensions)
- `gemini-embedding-2-preview` offers latest improvements; either can be selected via env var
- Simpler integration than self-hosted server; no VRAM constraints
- Reduces dependence on OpenRouter's free tier volatility for embeddings (chat models still used for Librarian)

**Consequences:**
- Need to update `core/push_to_brain.py` to call Google's API instead of OpenRouter's
- Environment variable changes: add `GOOGLE_API_KEY` (and possibly `GOOGLE_GEMINI_MODEL`)
- Need to verify embedding dimension (likely 768) and adjust Qdrant vector config accordingly
- Chat/Librarian still uses OpenRouter with model fallback chain (unchanged)
- Adds a second API provider; monitor both quotas separately

**Verification:**
- Run `pkm push` on a batch of files; ensure all get embedded and stored in Qdrant without errors
- Verify vector dimension matches Qdrant collection setting (768)
- If API key rejection or quota errors occur, reconsider local fallback or OpenRouter re-evaluation
- Track embedding latency; if >5s per file, test alternative Gemini model

**Agent identity:**
  - Model: stepfun/step-3.5-flash:free via OpenRouter
  - Tools: ["read", "edit", "write", "bash"]
  - Prompt version: v3
  - Session: 2026-04-04T11:00

---

### 2026-04-04 — DSPy Integration Assessment

**Decision:** Do not integrate DSPy into Phases 2-4; evaluate as optional adapter in Phase 5+.

**Context:** After assessing DSPy (Declarative Self-improving Python) framework for potential use in PKM system, determined it is technically feasible but not urgent. Current architecture passed Phase 1 validation (4.5/5 quality) with simple prompting. Adding DSPy would introduce complexity, learning curve, and potential free-tier budget overruns during optimization runs.

**Alternatives:**
- Integrate DSPy now (Phases 2-4): would delay delivery; adds complexity before core stable
- Never evaluate DSPy: misses potential systematic improvements to Librarian quality
- Evaluate only after v1 shipped: balances opportunity with focus — chosen

**Rationale:**
- Phase 1 success indicates current prompting strategy is sufficient
- DSPy optimizers (MIPROv2, BootstrapFewShot) require training data and many LM calls; free tier may throttle
- No time allocation in Phases 2-4 for experimentation
- Adapter pattern allows non-disruptive evaluation later
- Librarian is the highest-value target; other components (query, ingestion) benefit less

**Consequences:**
- May miss 10-20% quality improvement that DSPy could bring
- Will need to reconstruct training data later if we decide to adopt
- Retain flexibility to adopt later without breaking changes (adapter design)
- Current simple prompting remains maintainable and debuggable

**Verification:**
- If after Phase 4, Librarian quality plateaus or conflict errors increase, revisit DSPy
- If OpenRouter free tier becomes more restrictive (lower rate limits), DSPy optimization becomes less viable
- If a competitor PKM using DSPy demonstrates clear quality advantage, reconsider timeline

**Agent identity:**
  - Model: stepfun/step-3.5-flash:free via OpenRouter
  - Tools: ["webfetch", "read", "edit", "write"]
  - Prompt version: v3
  - Session: 2026-04-04T10:00

---

## Decision Records

### 2026-04-04 — Librarian Model Chain Configuration

**Decision:** Use a multi-model fallback chain with `stepfun/step-3.5-flash:free` as primary, followed by `meta-llama/llama-3.3-70b-instruct:free`, `qwen/qwen-3.6-plus:free`, and `nvidia/nemotron-3-super-ib:free`. Implement retry logic (3 attempts per model) with exponential backoff.

**Context:** Phase 1 manual validation required reliable LLM generation. Initial config used `qwen/qwen-3.6-plus-preview[:free]` as primary but it returned 400 errors. The fallback to `stepfun/step-3.5-flash:free` worked but sometimes returned empty outputs. Need robust production-grade fallback to ensure consistent output across diverse source types.

**Alternatives:**
- Single model (e.g., only `stepfun/step-3.5-flash:free`): risk of empty outputs or rate limits without backup
- Longer retry on primary only: delays and may still fail if model unavailable
- OpenRouter's `:free` vs `[:free]` suffix: tested; `:free` is correct format
- Excluding models with guardrail restrictions: some models (e.g., `minimax/minimax-m2.5:free`) return 404 due to account settings; these are skipped

**Rationale:** 
- `stepfun/step-3.5-flash:free` has proven reliable in tests (256K context, fast, good quality)
- `meta-llama/llama-3.3-70b-instruct:free` is a known high-quality fallback
- `qwen/qwen-3.6-plus:free` and `nvidia/nemotron-3-super-ib:free` offer diversity and redundancy
- Retry-exhaustion-per-model before fallback prevents premature switching on transient errors
- Empty output detection (non-string or whitespace-only) ensures only valid responses are accepted

**Consequences:**
- Increased API call latency (up to 3 retries × 4 models = up to 12 attempts worst-case)
- Higher token usage if multiple models are called on failure cascades
- Need to monitor rate limits per model; establish usage quotas if needed
- Model chain configuration should be stored in `.env` for flexibility

**Verification:**
- If successive runs show >30% fallback rate to secondary models, reconsider primary model choice
- If empty output rate exceeds 5% on primary, add more retries or adjust prompt
- Monitor OpenRouter model availability; update IDs if models are deprecated
- Track per-model error rates in logs to identify problematic models

**Agent identity:**
  - Model: stepfun/step-3.5-flash:free via OpenRouter
  - Tools: ["bash", "file_edit"]
  - Prompt version: v3
  - Session: 2026-04-04T09:30

---

### 2026-04-04 — Phase 1 Quality Validation Complete

**Decision:** Proceed to Phase 2 (Stable Core) after meeting success criteria.

**Context:** Phase 1 goal: validate Librarian editorial quality via manual loop. Requirements: average rubric score ≥3.5/5 and total time <150 minutes across 5+ test sources.

**Results:**
- 5 files processed: `Psychology_of_Intelligence_final.md`, `power_bi_ebook.md`, `dax.md`, `SQL Quick Revision Notes For InterView.md`, `JIPS-JointStructuredAnalysisTechniques-JSAT-Oct2021-1.md`
- Scores (Completeness, Accuracy, Structure, Usability):
  - File 1: 5,5,5,5 → avg 5.0
  - File 2: 4,4,4,4 → avg 4.0
  - File 3: 3,4,4,3 → avg 3.5
  - File 4: 5,5,5,5 → avg 5.0
  - File 5: 5,5,5,5 → avg 5.0
- **Overall average: 4.5/5**
- **Total time: 9 minutes** (generation + automated cleanup)
- All conflict types were `NONE` due to empty memory context (Qdrant connectivity not yet fully operational)

**Alternatives:**
- Iterate LIBRARIAN_PROMPT (max 3 attempts) to improve scores: not needed, average already exceeds threshold
- Extend validation to more files: unnecessary; sample sufficient
- Proceed despite low `dax.md` score: acceptable; other files compensate

**Rationale:** Phase 1 success criteria met comfortably. The automated cleanup (integrated `parse_llm_output`) kept manual effort minimal. The Librarian produces usable wiki pages consistently. Proceeding to Phase 2 to automate the workflow.

**Consequences:**
- Phase 2 must preserve the quality validated in Phase 1; any automation changes should not degrade output
- Need to implement robust conflict resolution and state management
- Qdrant connectivity issues (Windows/Podman) must be resolved for full automation

**Verification:**
- In Phase 2, run `pkm compile` on a fresh set of raw files and verify that generated wiki pages meet similar quality standards (spot-check)
- Ensure `pkm compile` is idempotent and handles conflicts correctly
- Confirm that processing time per file remains reasonable (<1 min) and errors are logged

**Agent identity:**
  - Model: stepfun/step-3.5-flash:free via OpenRouter
  - Tools: ["bash", "file_edit"]
  - Prompt version: v3
  - Session: 2026-04-04T09:45

---

### 2025-04-04 — qdrant-web-ui as Interim Query Interface

**Decision:** Use `qdrant-web-ui` (https://github.com/qdrant/qdrant-web-ui) as the primary query interface during Phases 2-3. Evaluate whether a custom Shadcn/ui frontend is needed in Phase 5.

**Context:** The PKM system needs a visual query interface for browsing and searching compiled wiki pages. Building a custom UI from scratch would consume significant time. An existing solution that integrates immediately with the Qdrant vector database is available.

**Alternatives:**
- **qdrant-web-ui:** Ready now, connects directly to Qdrant, zero build — chosen
- Custom Shadcn/ui + Next.js: High quality, tailored UX, but 2-5 days development
- Streamlit: Python-native, fast prototyping, but less polished for complex interactions
- Obsidian vault directly: Already outputs Markdown, but lacks centralized web search
- Retool/Appsmith: Low-code, but vendor lock-in and hosting costs

**Rationale:**
- Immediate value: can run `npm start` and search the Qdrant collection today
- No duplication: avoids rebuilding vector search UI that already exists
- Validation tool: quickly verify embeddings and metadata quality during development
- Informed decision: after 2-3 months of use, we'll know exact gaps (LLM synthesis, backlinks, advanced filtering)
- Resource discipline: Core PKM logic (Librarian, conflict handling, query) takes priority

**Consequences:**
- Users get working visual search immediately
- Material Design aesthetic (not custom wiki look)
- No integrated LLM synthesis (separate `pkm ask` CLI command)
- Custom UI deferred until proven need or Phase 5

**Verification:**
- If users frequently need inline LLM synthesis with search results → reconsider
- If backlink graph visualization becomes essential → build custom UI
- If qdrant-web-ui performance degrades at >1000 pages → custom solution
- After 3 months of active use, survey UX gaps and decide on custom build

**Agent identity:**
  - Model: stepfun/step-3.5-flash:free via OpenRouter
  - Tools: ["webfetch", "read", "edit", "write"]
  - Prompt version: v3
  - Session: 2025-04-04T14:30

---

## References

- `docs/CONTEXT.md` — project overview and architecture
- `docs/IMPLEMENTATION_PLAN.md` — detailed execution plan
- `AGENTS.md` — agent behavior rules and quality gates

---

*Last updated: 2026-04-04*
