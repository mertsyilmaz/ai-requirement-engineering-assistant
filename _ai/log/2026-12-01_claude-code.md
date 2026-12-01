# 2026-12-01 · Claude Code · Opus 5.5

## Done
- Onboarded the project to context protocol v1 (`_ai/`, AGENTS.md, CLAUDE.md, .gitignore additions).
- Consolidated the old untracked context file (`.local_context.md`) into STATE.md and decisions.md, then removed it
  (single source of truth). Git history and code were treated as authoritative.

## Conflicts resolved (old context file vs Git/code)
- Version status: file said "V1 current, V2 next"; Git shows V3 done (f728e24).
- Architecture: file described `use_cases/llm/services` layers; code uses `api/application/domain/infrastructure`.
- V3 approach: file planned rule-based / no HuggingFace; code uses semantic similarity with transformers → recorded as superseded.

## Pending
- Web conversation summaries (ChatGPT / Claude web) to be added later.

## Next
- Coding paused; resume from STATE.md Next Steps.
