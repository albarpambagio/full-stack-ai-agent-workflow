# DSPy Feasibility Assessment

**Date:** 2026-04-04  
**Status:** Not adopted (recommended for future evaluation)

---

## Executive Summary

DSPy (Declarative Self-improving Python) is **feasible** for the PKM system but **not recommended** for immediate integration. Current architecture is working well (Phase 1 score: 4.5/5) and Phase 2-4 timeline is tight. Recommended to evaluate after v1 stable (Phase 5+).

---

## Technical Compatibility

| Aspect | Assessment |
|--------|------------|
| **License** | MIT — compatible |
| **Python** | 3.10+ requirement — matches stack |
| **LLM Integration** | Supports OpenRouter via LiteLLM — ✓ |
| **Maturity** | v3.1.3 (Feb 2026), 33.4k stars — production-ready |
| **Community** | Active, Stanford NLP origin, 250+ contributors |

---

## Current Architecture Alignment

DSPy would map well to existing components:

| PKM Component | DSPy Equivalent | Value Potential |
|---------------|-----------------|-----------------|
| Librarian (raw→wiki) | `dspy.Signature` + `dspy.Predict`/`dspy.ChainOfThought` | High: Systematic prompt optimization (MIPROv2) |
| Query `ask` (RAG) | `dspy.Retrieve` + `dspy.Predict` | Medium: Could improve multi-hop reasoning |
| Memory search | `dspy.ColBERTv2` or custom retriever | Low: Qdrant already works |
| Ingestion | No LLM component | N/A |

---

## Benefits

1. **Systematic optimization** — Replace manual prompt tuning with MIPROv2, BootstrapFewShot, etc.
2. **Portability** — Abstract LM layer; swap models without code changes
3. **Composability** — Easy experimentation with ReAct agents, multi-stage pipelines
4. **Research-backed** — Demonstrated gains on knowledge-intensive tasks (e.g., +27% absolute on HotPotQA)
5. **Self-improving** — Could bootstrap from successful compilations over time

---

## Costs & Risks

| Risk | Impact | Mitigation |
|------|--------|------------|
| **Free tier budget overruns** | Optimizers need 500-2000+ LM calls; OpenRouter free tier has rate limits | Use "light" mode, limit training examples, monitor usage |
| **Timeline pressure** | Learning curve + integration could add 1-2 weeks | Defer until after Phase 4 |
| **Complexity** | Adds dependency (~10MB) and abstraction layer | Keep current architecture as fallback; implement as adapter |
| **Model quality ceiling** | Free models may limit optimization gains | May need paid models for significant improvement (budget conflict) |

---

## Where DSPy Would Help Most

### 1. Librarian Optimization (High Value)
- Replace current prompt engineering with MIPROv2
- Use compiled pages (with human validation marks) as training signal
- Could improve conflict classification accuracy, reduce NONE→EXTEND errors
- Estimated effort: 3-5 days to prototype + optimization run (~$2-5 in API costs even with free tier limits)

### 2. Query Synthesis with Multi-Hop (Medium Value)
- Replace simple context→answer with ReAct or ChainOfThought
- Could handle complex "what are the connections between X and Y?" questions
- But current `ask` works for straightforward Q&A; only 20% of queries may benefit
- Estimated effort: 2-3 days to prototype

### 3. Retrieval Augmentation (Low Value)</h3>
- ColBERTv2 or dense retrieval tuning
- Qdrant works well; no strong need to change
- Would add complexity without clear ROI

---

## Integration Approach (If Pursued)

**Phase: 5 (after core stable)**

1. **Adapter pattern** — Create `adapters/dspy_librarian.py` that wraps current Librarian logic
2. **Signatures**:
   ```python
   class CompileSignature(dspy.Signature):
       raw_content: str = dspy.InputField()
       context: list[dict] = dspy.InputField()
       existing_page: str = dspy.InputField()
       output: str = dspy.OutputField()
       conflict_type: str = dspy.OutputField()
   ```
3. **Optimizer setup**:
   - Collect 50-100 high-quality compilations as training set
   - Define metric: rubric-based scoring (could use LLM-as-judge)
   - Run `dspy.MIPROv2` with `auto="light"` to minimize costs
4. **A/B test** — Compare optimized vs current Librarian on 10 new files
5. **Decision** — Adopt if improvement >10% and cost/time acceptable

---

## Recommendation

**Do NOT adopt for Phases 2-4.** Reasons:

1. **Current system works** — Phase 1 validation shows 4.5/5 quality at 9 min total; hard to beat
2. **Budget constraints** — Free tier limits may make optimization runs slow or impossible
3. **Timeline** — Phase 2-4 already scoped for 8 weeks; adding DSPy adds risk
4. **Complexity** — Introduces new abstraction when simplicity is valuable

**Do evaluate in Phase 5** as an optional enhancement:
- Build adapter, run optimization, compare outputs
- If significant improvement with manageable cost, consider merging
- If not, discard adapter and keep current approach

---

## Next Steps if Pursuing

1. Create `adapters/dspy_librarian.py` proof-of-concept (3 days)
2. Build training dataset from existing `wiki/concepts/` + `raw/` pairs (2 days)
3. Run `dspy.MIPROv2` on a Friday (cost monitoring, expect throttling) (1 day)
4. A/B test results (1 day)
5. Decision: adopt, iterate, or abandon (1 day)

**Total exploration cost:** ~8 days of engineering time + potential API costs (keep under $10 by using free models and limiting experiments)

---

## References

- [DSPy Official Docs](https://dspy.ai)
- [DSPy Paper (ICLR 2024)](https://arxiv.org/abs/2310.03714)
- [MIPROv2 Paper (2024)](https://arxiv.org/abs/2406.11695)
- PKM Implementation Plan: `docs/IMPLEMENTATION_PLAN.md`
- Decision log entry: `DECISIONS.md` (2026-04-04 — DSPy Assessment)
