# Project State: Aprende AI

*Last updated: 2026-07-02 (roadmap created)*

## Project Reference

**Core value:** O aluno descobre exatamente onde estão suas lacunas e recebe uma recomendação de estudo precisa e rastreável — sem se sentir avaliado, e sim guiado.

**Current focus:** Phase 1 — Content Model & Deterministic Recommendation Engine

**Mode:** MVP (Vertical) | **Granularity:** Coarse (5 phases)

## Current Position

**Phase:** 1 of 5 — Content Model & Deterministic Recommendation Engine
**Plan:** Not yet planned
**Status:** Roadmap created, awaiting `/gsd-plan-phase 1`

**Progress:**
```
Phase 1: [----------] 0% (not started)
Phase 2: [----------] 0% (not started)
Phase 3: [----------] 0% (not started)
Phase 4: [----------] 0% (not started)
Phase 5: [----------] 0% (not started)
```

## Performance Metrics

- Requirements defined: 24 (v1) + 4 (v2 deferred)
- Phases planned: 5
- Plans executed: 0
- Phases complete: 0/5

## Accumulated Context

### Decisions

| Decision | Rationale | Source |
|----------|-----------|--------|
| IA generativa só na conversa; matching determinístico por regras/tags | Recomendação precisa e rastreável, sem alucinação do modelo | PROJECT.md |
| Design system definido antes do código (MASTER.md) | Brief de design detalhado do usuário; evita deriva visual | PROJECT.md |
| Classificação em background, nota só ao final | Aluno não deve se sentir avaliado em tempo real | PROJECT.md |
| Âmbar como pior estado (nunca vermelho) | Vermelho carrega conotação de erro/prova, contraria o tom do produto | PROJECT.md |
| Base local para o MVP | Stack ainda não definido; velocidade para o Demo Day | PROJECT.md |
| Next.js 16 (App Router) single full-stack app | Collapses chat frontend + diagnostic/matching backend into one deployable; local-first fit | research/SUMMARY.md |
| Claude Sonnet 5 via @anthropic-ai/sdk + Zod zodOutputFormat() | Schema-guaranteed classification output; grammar-constrained, not prompt-compliance | research/SUMMARY.md |
| Content/session storage: JSON or better-sqlite3, no hosted DB | Zero-network local data store; avoids demo-day failure surface (wifi, cold starts) | research/SUMMARY.md |
| Session persistence pulled into Phase 1 (not deferred) | Research flags in-memory-only state as a pitfall that looks fine in dev but fails silently later | research/SUMMARY.md |
| Phase 4 (UX compliance) sequenced after Phases 2-3 as cross-cutting pass | UX-01..04 apply identically across all 3 surfaces; verify once all exist rather than duplicate per-phase | ROADMAP.md |

### Open Todos

- [ ] Resolve better-sqlite3 vs. node:sqlite vs. plain JSON — check Node version on demo machine before committing (research gap)
- [ ] Finalize exact subtopic taxonomy granularity per discipline during Phase 1 content modeling — validate against sample diagnostic transcripts before locking the enum
- [ ] Confirm Tailwind v4 CSS-first `@theme` config approach against current docs before writing design-token integration (Phase 4)
- [ ] Consider `--research-phase` for Phase 2 (classification rubric + "don't teach" guardrail prompt design)
- [ ] Consider `--research-phase` for Phase 5 (offline/seeded demo mode design)

### Blockers

None currently.

### Known Gaps / Notes

- REQUIREMENTS.md's Coverage section previously stated "22 total" v1 requirements; the actual list contains 24 distinct REQ-IDs. Corrected during roadmap creation — see REQUIREMENTS.md traceability table for the authoritative count.

## Session Continuity

**Next command:** `/gsd-plan-phase 1`

**What Phase 1 needs to deliver:** content table schema + seed data (>=2 disciplines), closed subtopic taxonomy enum, pure/unit-tested `recommendForGaps()`-style deterministic engine, defined empty-match fallback, and a minimal server-side session store keyed by session_id that survives page refresh.

---
*This file is updated by `/gsd-plan-phase`, `/gsd-execute-plan`, `/gsd-transition`, and `/gsd-complete-milestone`.*
