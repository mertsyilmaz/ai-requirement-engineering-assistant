# Project State
As of commit: f728e24 · Updated: 2026-12-01

## Goal
Web app that analyzes natural-language software requirements (user story, ambiguities,
suggestions, improved text, requirement type). Version-based prototype comparing
LLM-only (V1) with NLP-assisted (V2) and type-aware (V3) analysis.
Started as a course project; now the implementation basis for an MSc thesis and a related paper.

## Current Status
- V1 direct LLM analysis — done (2026-04-04).
- V2 NLP pre-analysis + prompt enrichment — done (2026-05-04, refactored 2026-05-08).
- V3 type-aware semantic analysis — done (f728e24, 2026-05-11).
  Prompt fallback chain: V3 → V2 → V1.
- Providers: Mock (default) and Gemini; automatic fallback to Mock.
- No automated tests (only the default CRA `App.test.js`).
- Coding paused since 2026-05-11.

## Active Work
- None on the code. Focus moved to thesis, paper and literature review (separate projects, not created yet).

## Last Session
2026-12-01 · Claude Code · Opus 5.5 · onboarded to context protocol v1 → log/2026-12-01_claude-code.md

## Next Steps (when coding resumes; priority unverified)
- [ ] Review V1/V2 prompt fairness
- [ ] Rate-style measurement gap detection (structural NLP)
- [ ] Secondary type detection for broad quality adjectives ("effortless")
- [ ] Security access-control pre-analysis (actor / asset / action relation)
- [ ] Type-specific ambiguity dimensions
- [ ] Frontend comparison between versions
- [ ] Evaluate a fine-tuned BERT/transformer on a requirement-ambiguity dataset
- [ ] Later: V4 multi-agent feedback loop (postponed)

## Open Questions
- Evaluation method / dataset for comparing V1, V2, V3. (unverified)

## Constraints
- Providers only implement `generate(prompt) -> str`.
- Response schema stays stable across providers and versions.
- Incremental changes; no architecture redesign.
- Public repo: no internal evaluations or unpublished research ideas in `_ai/`.

## Important References
- [decisions](decisions.md)
- README "Development Notes" (flows), "Backend Setup", "Run Backend" — see INDEX
