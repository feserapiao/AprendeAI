# Roadmap: Aprende AI

**Core Value:** O aluno descobre exatamente onde estão suas lacunas e recebe uma recomendação de estudo precisa e rastreável — sem se sentir avaliado, e sim guiado.

**Mode:** MVP (Vertical) — each phase delivers an end-to-end, runnable user capability where possible.
**Granularity:** Coarse (3-5 phases)

## Phases

- [ ] **Phase 1: Content Model & Deterministic Recommendation Engine** - Seeded content table + closed subtopic taxonomy + a proven, unit-tested, zero-LLM matching engine with defined empty-match behavior
- [ ] **Phase 2: Diagnostic Chat End-to-End** - Aluno escolhe disciplina, conversa com a IA por 5-8 perguntas, cada resposta é classificada em background, e a conversa termina em transição automática — sessão persistida server-side
- [ ] **Phase 3: Recommendation Results & Progress Panel** - Aluno vê a tela de resultado com cards de recomendação, resumo em IA, pode marcar itens revisados, e acompanha evolução entre disciplinas no Painel de Progresso
- [ ] **Phase 4: Design System & Accessibility Compliance** - Todos os tokens do design system, a Trilha, o tom de voz acolhedor e o padrão AA 4.5:1/mobile-first aplicados de forma consistente nas três superfícies (chat, resultado, painel)
- [ ] **Phase 5: Demo Readiness** - Fluxo completo funciona em modo offline/seeded, sem depender da API ao vivo, pronto para o Demo Day

## Phase Details

### Phase 1: Content Model & Deterministic Recommendation Engine
**Goal**: There exists a seeded, well-tagged content table and a closed subtopic taxonomy, plus a deterministic recommendation engine (pure function, zero LLM calls) that reliably turns a set of subtopic gaps into ordered, traceable material recommendations — including a defined behavior when no material matches a gap.
**Mode:** mvp
**Depends on**: Nothing (first phase)
**Requirements**: CONT-01, CONT-02, REC-01, REC-06, PROG-04
**Success Criteria** (what must be TRUE):
  1. A content table exists locally with discipline, subtópico, tipo, título, referência exata, link, nível de dificuldade, and tags, seeded with data for at least 2 disciplines
  2. A closed enum of subtópicos per discipline exists, derived from the content table, ready to validate any future AI classification output
  3. Given a list of subtopic gaps (parcial/não dominado), the deterministic engine returns matching content ordered by increasing difficulty, with zero LLM calls in the decision path — verified by unit tests
  4. Given a gap with no matching content row, the engine returns an explicit "no material available" result rather than an empty/broken response
  5. A server-side session store keyed by session_id exists and survives a page refresh (foundation for later phases, verified with a minimal read/write round-trip)
**Plans**: TBD
**UI hint**: no

### Phase 2: Diagnostic Chat End-to-End
**Goal**: An aluno can pick a discipline, hold a full 5-8 question diagnostic conversation with the AI, have each answer classified in the background against the Phase 1 taxonomy, and land automatically on the results transition — with the conversation state persisted server-side under their session_id.
**Mode:** mvp
**Depends on**: Phase 1
**Requirements**: CHAT-01, CHAT-02, CHAT-03, CHAT-04, CHAT-05, CHAT-06, CHAT-07
**Success Criteria** (what must be TRUE):
  1. Aluno can choose a discipline/tema at the start of the flow via buttons or dropdown
  2. AI conducts a 5-8 question diagnostic (open or multiple choice) about the chosen tema, shown as chat bubbles with a typing indicator and a progress trail ("Pergunta 3 de 7")
  3. Each answer is classified (subtópico + nível de domínio) via a stateless, structured-output call validated against the Phase 1 closed taxonomy — no score or mastery signal is ever shown to the aluno during the conversation
  4. If the aluno asks the AI to explain/teach content mid-diagnostic, the AI warmly deflects and continues the diagnostic instead of teaching
  5. When the diagnostic ends, the app transitions automatically to the results screen without manual navigation
**Plans**: TBD
**UI hint**: yes

### Phase 3: Recommendation Results & Progress Panel
**Goal**: After a diagnostic, the aluno sees a results screen with per-subtopic recommendation cards (backed exclusively by the Phase 1 deterministic engine) plus an AI-authored encouraging summary, can mark items reviewed, and can check a Progress Panel that accumulates mastery across every diagnostic they run in the session.
**Mode:** mvp
**Depends on**: Phase 1, Phase 2
**Requirements**: REC-02, REC-03, REC-04, REC-05, PROG-01, PROG-02, PROG-03
**Success Criteria** (what must be TRUE):
  1. Results screen shows one card per subtopic gap, each with recommended material (tipo, título, referência exata, link), and an AI-written natural-language summary of what the aluno understood well and where to focus — the recommendation list itself comes only from the deterministic engine
  2. Aluno can tap "Marcar como revisado" on a card; the card stays visible with a check and reduced opacity instead of disappearing
  3. When a diagnostic finds zero gaps, the aluno sees a positive reinforcement message instead of an empty screen
  4. Aluno can open a Progress Panel at any time showing every tema diagnosed this session, subtópicos dominados vs. pendentes, and materials marked reviewed
  5. Aluno can start a new diagnostic in a different discipline without losing the current session's history, and can reset the session entirely (clears everything, generates a new session_id)
**Plans**: TBD
**UI hint**: yes

### Phase 4: Design System & Accessibility Compliance
**Goal**: The chat, results, and progress panel surfaces built in Phases 2-3 consistently express the Aprende AI design system — CSS-variable tokens, the signature Trilha with its 4 states, an acolhedor tone throughout the copy, and AA 4.5:1/mobile-first behavior — so nothing in the product ever reads as "prova" or feels punitive.
**Mode:** mvp
**Depends on**: Phase 2, Phase 3
**Requirements**: UX-01, UX-02, UX-03, UX-04
**Success Criteria** (what must be TRUE):
  1. Every color and spacing value across chat, results, and progress panel comes from the design-system CSS variables defined in `design-system/aprende-ai/MASTER.md` — no hardcoded colors, and red never appears in any state
  2. The Trilha component shows all 4 states (pendente/ativo/dominado/parcial) with color transitions on both the chat progress trail and the progress panel, and collapses to a textual counter below 400px viewport width
  3. All AI and system copy across every screen and error/empty state uses acolhedor language — no instance of "errado"/"erro"/"nota baixa"
  4. Every interactive element has visible keyboard focus, text meets AA 4.5:1 contrast, and the app is usable at 360px width with no horizontal scroll
**Plans**: TBD
**UI hint**: yes

### Phase 5: Demo Readiness
**Goal**: The complete flow (chat → resultado → painel) can run end-to-end in a pre-seeded, fully offline mode that looks and feels identical to the live version, so the Demo Day presentation never depends on live LLM API availability.
**Mode:** mvp
**Depends on**: Phase 1, Phase 2, Phase 3, Phase 4
**Requirements**: DEMO-01
**Success Criteria** (what must be TRUE):
  1. Aluno can complete the full chat → resultado → painel flow with the offline/seeded demo mode enabled and zero live calls to the AI API
  2. The offline/seeded flow is visually and behaviorally indistinguishable from the live flow (same bubbles, typing indicator, trail, cards, panel)
  3. Switching between live and offline/seeded mode does not require code changes to run during the Demo Day presentation
**Plans**: TBD
**UI hint**: no

## Progress

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Content Model & Recommendation Engine | 0/TBD | Not started | - |
| 2. Diagnostic Chat End-to-End | 0/TBD | Not started | - |
| 3. Recommendation Results & Progress Panel | 0/TBD | Not started | - |
| 4. Design System & Accessibility Compliance | 0/TBD | Not started | - |
| 5. Demo Readiness | 0/TBD | Not started | - |

## Coverage

**v1 Requirements:** 24 total (CONT: 2, CHAT: 7, REC: 6, PROG: 4, UX: 4, DEMO: 1)
**Mapped:** 24/24 ✓
**Orphaned:** 0 ✓

| Requirement | Phase |
|--------------|-------|
| CONT-01 | Phase 1 |
| CONT-02 | Phase 1 |
| REC-01 | Phase 1 |
| REC-06 | Phase 1 |
| PROG-04 | Phase 1 |
| CHAT-01 | Phase 2 |
| CHAT-02 | Phase 2 |
| CHAT-03 | Phase 2 |
| CHAT-04 | Phase 2 |
| CHAT-05 | Phase 2 |
| CHAT-06 | Phase 2 |
| CHAT-07 | Phase 2 |
| REC-02 | Phase 3 |
| REC-03 | Phase 3 |
| REC-04 | Phase 3 |
| REC-05 | Phase 3 |
| PROG-01 | Phase 3 |
| PROG-02 | Phase 3 |
| PROG-03 | Phase 3 |
| UX-01 | Phase 4 |
| UX-02 | Phase 4 |
| UX-03 | Phase 4 |
| UX-04 | Phase 4 |
| DEMO-01 | Phase 5 |

## Notes

- **REQUIREMENTS.md header discrepancy:** REQUIREMENTS.md states "22 total" in its Coverage summary, but the actual v1 requirements list contains 24 distinct REQ-IDs (CONT-01/02, CHAT-01..07, REC-01..06, PROG-01..04, UX-01..04, DEMO-01). This roadmap maps all 24 REQ-IDs present in the document; the count has been corrected in REQUIREMENTS.md's traceability section.
- **Research alignment:** Phase order follows research/SUMMARY.md's "Implications for Roadmap" — content/taxonomy and the deterministic engine come first (the real dependency bottleneck), AI chat integration follows once the engine is proven, and Demo Readiness is a dedicated final phase rather than an afterthought. Session persistence (PROG-04) was pulled forward into Phase 1 per research's explicit recommendation to avoid retrofitting cost.
- **Vertical MVP framing:** Phase 1 is not "just backend" — it produces a runnable, testable artifact (engine + seed data + unit tests) even though it has no UI. Phase 2 and Phase 3 each deliver a complete, demoable slice of the user journey. Phase 4 is a deliberate cross-cutting compliance pass (not a "polish at the end" anti-pattern) because UX-01..04 apply identically across all three surfaces and are best verified together, once all three surfaces exist.
- **Research flags carried into planning:** Phase 2 (Diagnostic Chat) will likely warrant `--research-phase` for classification rubric and "don't teach" guardrail prompt design. Phase 5 (Demo Readiness) will likely warrant `--research-phase` for offline/seeded mode design patterns.

---
*Roadmap created: 2026-07-02*
*Last updated: 2026-07-02*
