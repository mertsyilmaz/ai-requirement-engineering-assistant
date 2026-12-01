# Decisions
Append-only. Format: `YYYY-MM-DD · decision · rationale · supersedes (if any)`

- before-2026-04-04 · Providers implement only `generate(prompt) -> str`; prompts are built outside providers; parsing/normalization happens in the service layer · swap providers without touching business logic
- before-2026-04-04 · Frontend always receives the same response schema regardless of provider/version · stable UI, comparable results
- before-2026-04-04 · Mock is the default provider and the fallback target; Gemini for real analysis · develop without API cost; resilience
- before-2026-04-04 · V4 multi-agent feedback loop postponed · needs orchestration, state, iteration limits, more LLM calls/cost, frontend changes
- 2026-05-04 · V2 added incrementally on top of V1, no redesign · keep V1 as a comparable baseline
- 2026-05-11 · V3 uses semantic-similarity type scoring (spaCy transformers + sentence-transformers) · rationale unverified · supersedes the earlier "rule-based first, avoid HuggingFace/BERT" plan
- 2026-05-11 · V3 prompt only when type context is reliable, else V2, else V1 · avoid injecting unreliable context
- before-2026-05-11 · Secondary type requires supporting V2 evidence (mapped ambiguity category or concrete measurement context), not just a close score · reduce over-classification
- before-2026-05-11 · Generic `quality` ambiguity is not mapped to Interaction Capability · would over-classify "appropriate / adequate / suitable" as usability
- before-2026-05-11 · Close detection gaps with structural NLP / semantic checks, not by adding single words to the ambiguity JSON · generalizes; avoids one-off keyword lists
- before-2026-05-11 · Action-based timing contexts do not repeat the action object as `measured` · cleaner measurement context
