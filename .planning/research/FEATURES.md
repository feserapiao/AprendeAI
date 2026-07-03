# Feature Research

**Domain:** AI-powered diagnostic & study-recommendation tool (not a tutor, not a teaching platform)
**Researched:** 2026-07-02
**Confidence:** MEDIUM-HIGH (patterns verified across multiple product categories; Aprende AI's specific "diagnose-then-route" category has few direct competitors, so synthesis draws from adjacent categories — see Sources)

## Category Framing

Aprende AI sits at the intersection of three existing categories, and it's important to be precise about which patterns transfer and which don't:

1. **AI tutoring (Khanmigo)** — conversational, Socratic, generative. Transfers: conversational UX, non-punitive tone, "won't just give the answer" trust pattern. Does NOT transfer: Khanmigo teaches through dialogue; Aprende AI explicitly does not teach — it diagnoses and routes. Do not let conversational polish drift into content delivery.

2. **Adaptive diagnostic assessment (ALEKS, Duolingo Placement Test)** — algorithmic, question-selection-by-difficulty, mastery-state output. Transfers: diagnostic-first architecture (assess before recommending), efficient question count (25-30 in ALEKS's full domain map, ~10 min in Duolingo — both far more than Aprende AI's 5-8, which is appropriately scoped for a single topic rather than a whole course), state-based mastery classification. Does NOT transfer: these systems select *questions* adaptively via psychometric models; Aprende AI's MVP explicitly asks a fixed-ish 5-8 question arc per topic and classifies retrospectively — simpler by design, which is correct for MVP.

3. **Corporate skill-gap analysis tools (Degreed, Cornerstone, Coursera for Business)** — gap-to-resource matching engines. Transfers directly: the core mechanic of "gap identified → matched to curated resource from a library → tracked as reviewed" is exactly Aprende AI's Recommendation Engine. This is the closest structural analog to Aprende AI's differentiator, even though the domain (corporate L&D) is different.

**The synthesis finding:** No mainstream consumer product does exactly "diagnose, don't teach, then point precisely at curated material with full traceability." This is Aprende AI's genuine white space. Most tutoring products conflate diagnosis and teaching (Khanmigo); most adaptive assessments conflate diagnosis and placement/scoring (ALEKS, Duolingo) without a curated-resource-recommendation step; most gap-analysis tools are B2B/corporate and lack the conversational, encouraging tone needed for students. Aprende AI's differentiation is the *separation of concerns* (diagnose via AI, recommend via deterministic rules) combined with a student-appropriate emotional register.

## Feature Landscape

### Table Stakes (Users Expect These)

Features users assume exist in any diagnostic/quiz-like conversational tool. Missing these makes the product feel broken or untrustworthy, regardless of how good the recommendation engine is.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Progress predictability ("Pergunta 3 de 7") | Every adaptive test (Duolingo ~10min estimate shown, ALEKS session length) and every chat quiz tool sets expectations up front; open-ended "how long will this take" anxiety is a known dropout cause | LOW | Already scoped in Active requirements. Must update live as questions are answered, not just at start. |
| Typing/thinking indicator during AI response generation | Universal chat UX pattern; NN/g and multiple sources confirm indicators are essential for waits >2-3s to prevent users assuming failure | LOW | Standard 3-dot animation; already scoped. Keep response latency in the 2-5s "sweet spot" where possible — if slower, indicator becomes mandatory not optional. |
| Clear question format signaling (multiple-choice vs free text) | Users need to know *how* to answer before they start typing/reading options; ambiguity causes hesitation and abandonment | LOW | UI must visually distinguish MC buttons/chips from an open text input — don't rely on the AI's phrasing alone to signal input mode. |
| Non-punitive language throughout (no "errado", "incorreto", no red) | Already a hard constraint in PROJECT.md; growth-mindset research confirms predominantly negative/evaluative language reduces effort and triggers fixed-mindset withdrawal, especially mid-diagnostic when stakes feel high | LOW-MEDIUM | Applies not just to final results but to every micro-interaction: acknowledgment after each answer, transition text between questions, empty states. |
| Ability to answer and move forward without seeing a running "score" | Table stakes for reducing test anxiety; PROJECT.md already encodes this ("Classificação em background, nota só ao final") — but worth flagging as a feature to defend, not just a decision | LOW | Do not leak partial mastery signals during the chat (no color-coded checkmarks per answer) — save all evaluative framing for the results screen. |
| Session/session-history continuity across topics without losing prior results | If a student diagnoses Topic A then starts Topic B, table-stakes expectation is A's results are still visible — losing them feels like data loss, not a "fresh start" | LOW-MEDIUM | Already scoped as the Progress Panel. Complexity is in state management (in-memory session, not persistence), not UI. |
| "Mark as reviewed" / completion acknowledgment on recommended material | Any resource-recommendation product (Degreed, Cornerstone, Coursera) has an explicit completion action — without it, the loop between "gap found" and "gap addressed" is invisible and the panel can't show real progress | LOW | Already scoped. Keep it a single tap/click — no confirmation modal, no required proof of completion (self-report is the model; this is a study companion, not a compliance tool). |
| Empty/positive state when no gaps are found | Every diagnostic tool needs a "you did well" path — without it, a fully-correct run either shows nothing (feels broken) or shows a results screen designed only for failure | LOW | Already scoped ("mensagem de reforço positivo quando não há lacunas"). Must feel as designed/intentional as the gap-found path, not a fallback afterthought. |
| Mobile-usable chat input (large tap targets, no horizontal scroll, keyboard-safe layout) | Constraint already set (360px mobile-first); table stakes for any chat-based product in Brazil where mobile usage dominates | LOW-MEDIUM | Standard responsive chat UI concerns — sticky input bar above mobile keyboard, MC chips wrap without overflow. |

### Differentiators (Competitive Advantage)

Features that set Aprende AI apart from both generic AI chatbots and generic adaptive-test tools. These should get disproportionate design attention because they *are* the core value proposition.

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Deterministic, rule-based gap→content matching (not LLM-generated recommendations) | This is Aprende AI's central trust claim: recommendations are always traceable to a real chapter/video/excerpt, never hallucinated. No competitor in the "AI tutor" category makes this guarantee — Khanmigo-style tools generate explanations on the fly, which is powerful but not verifiable/citable. Explainable-recommendation research confirms traceability/provenance is a known gap even in mature recommender systems — Aprende AI's rule-based approach solves it by construction rather than by post-hoc explanation | MEDIUM | Requires a well-tagged content table (subtopic, difficulty, format) built ahead of time — this is a content/data-modeling task, not an ML task. The "why this material" framing (subtopic match + difficulty ordering) should be shown explicitly on each card, not just implied. |
| Subtopic-level (not just topic-level) mastery classification | Most consumer quiz tools output a single score or pass/fail per topic. Classifying each answer into a specific subtopic + mastery tier (dominado/parcial/não dominado) is closer to ALEKS's knowledge-space granularity than to a typical quiz app, but delivered through natural conversation rather than a battery of multiple-choice items | MEDIUM | Requires the LLM prompt to reliably map free-text/MC answers to a fixed subtopic taxonomy. This is the highest-risk classification step in the product — accuracy here determines whether recommendations feel "precise" (the stated core value) or arbitrary. |
| Difficulty-ordered recommendation sequencing within a subtopic | Rather than dumping all matched materials at once, ordering by increasing difficulty mirrors how ALEKS sequences practice — respects that a "parcial" student needs reinforcement before stretch material | LOW-MEDIUM | Already scoped in the Active requirement ("ordenado por nível de dificuldade crescente"). Cheap to implement given a difficulty field on content, high perceived value. |
| AI-authored natural-language summary layered on top of deterministic results | Combines the trustworthiness of rule-based matching with the warmth/readability of generative language — the summary interprets the pattern of gaps ("você domina X mas ainda está consolidando Y") rather than just listing raw classifications | LOW-MEDIUM | Already scoped. Keep this strictly a *summary/framing* layer — it must not introduce new recommendations or facts not backed by the deterministic engine, or it breaks the traceability guarantee. |
| Session Progress Panel as a cross-topic mastery map | Corporate gap-analysis tools (Degreed, Skills Base) show this at an org level; almost no consumer study tool shows a student their own accumulating mastery map across a single sitting. This is the visual "proof of value" for Demo Day and reframes the product from "one quiz" to "a session of guided study" | MEDIUM | Already scoped and flagged in PROJECT.md as the Demo Day value-proof. The Trilha (dot-based track) design element is the right pattern — echoes Duolingo's path metaphor without copying gamification (streaks/hearts), which is appropriately excluded per the anti-features below. |
| Non-evaluative diagnostic tone modeled after Socratic/coaching register, not test register | Khanmigo's core trust mechanic is "won't just give the answer, asks what you tried" — Aprende AI's analog is "won't say wrong, says this isn't clear yet." Borrowing the *tone* pattern from AI tutoring without borrowing the *teaching* behavior is a deliberate, differentiated design choice already encoded in Key Decisions | LOW | This is mostly a prompt-engineering and copywriting concern, already well-specified in PROJECT.md's tone-of-voice section. Low technical complexity, high experiential impact — worth investing writing time here disproportionate to its "complexity" rating. |

### Anti-Features (Commonly Requested, Often Problematic)

Features that seem obviously good (and are present in adjacent categories) but would actively work against this product's stated Core Value or its MVP/Demo Day constraints.

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|------------------|-------------|
| Gamification: streaks, hearts/lives, points, leaderboards | Duolingo's success is closely associated with these mechanics; feels like an obvious addition to any learning-adjacent product | Directly conflicts with the "never feel evaluated, feel guided" core value. Streak/heart mechanics are loss-aversion and competition-based — Duolingo itself walked back streak pressure after finding it caused anxiety and burnout for a meaningful share of users. Also: multi-session gamification (streaks) is meaningless in a single-session, no-auth MVP | Keep the Trilha as the sole "gamified-feeling" element — it's descriptive (shows mastery state) not competitive/pressuring. No points, no leaderboard, no countdown timers. |
| AI directly teaching/explaining the content when a gap is found | Feels natural — "if you already have the AI in the chat, why not have it just explain the concept right there?" Users may explicitly ask for this in-session | Violates the foundational architecture decision (IA generativa apenas para conduzir a diagnóstico; conteúdo vem da base curada). If the AI starts teaching ad hoc, it (a) risks hallucinated/uncurated content, (b) undermines the traceability/precision value prop, (c) duplicates the apostila/video's job. This is the single most tempting scope-creep vector for this product | If a student asks the AI to explain during the diagnostic, the AI should acknowledge and defer: "Boa pergunta — isso vai aparecer nas suas recomendações no final." Keeps the separation of concerns intact. |
| Fully adaptive question selection (branching question bank, IRT-style difficulty adjustment like ALEKS/Duolingo CAT) | ALEKS and Duolingo both prove this is "how real adaptive assessment works" and it looks more sophisticated | Massive complexity increase (requires a calibrated item bank, psychometric model, per-subtopic question pools) for a 5-8 question, single-topic diagnostic. Wrong scope for MVP/Demo Day — the value being demonstrated is the recommendation engine, not psychometrics | Fixed or lightly-templated question arc (5-8 questions) driven by the LLM within a topic's subtopic checklist. Adaptivity can be a v2 idea if validated, not a v1 requirement. |
| Confidence/uncertainty indicator on classification ("IA não tem certeza, confirme") | Reasonable engineering instinct — LLM classification isn't perfect, showing confidence feels honest and rigorous | Explicitly already deferred in PROJECT.md ("Considerado para depois"). Adds a whole secondary UI state (confirmation flow) and decision logic (confidence thresholds) that isn't needed to prove the core loop for Demo Day. Also risks undermining user trust in a system whose whole pitch is precision, right when trust is being established | Ship without it for MVP. If real usage shows misclassification is common, add a lightweight "isso não parece certo?" correction affordance post-MVP rather than a probabilistic confidence UI. |
| Resume/save diagnostic mid-session (localStorage or backend persistence) | Users closing a tab mid-quiz is a real, common failure mode in every quiz product | Already correctly deferred in PROJECT.md. For a no-auth, single-session Demo Day MVP, persistence adds real backend/state complexity (serialize session state, handle staleness) for a scenario (tab close) unlikely to occur during a live demo or short validation session | If needed later, keep in-memory session state only (already the plan for the Progress Panel) and extend its lifetime, rather than building full persistence/auth now. |
| PDF export of diagnostic summary | Natural extension — "take this to your tutor/teacher" is a plausible real use case and already listed as a "considered for later" idea | Requires a document-generation step, additional design work for a print/PDF layout, and isn't needed to prove the core diagnose→recommend loop. Building it now would take time from the three fixed priority features | Correctly already deferred. When built, generate from the same data the results screen renders (no new data model) to keep it cheap. |
| Real-time/streaming token-by-token AI text rendering everywhere | Feels modern, matches ChatGPT-style UX, "why wouldn't we stream everything" | For short diagnostic questions and classification acknowledgments, streaming adds implementation complexity (SSE/websocket handling, partial-render UI) for minimal perceived-latency benefit when responses are already short. Bigger risk: streaming a natural-language summary that references the deterministic engine's output requires ensuring the stream doesn't render before the deterministic computation is complete | Use the typing indicator + fast non-streamed response for question turns (simpler, more reliable given already-short LLM outputs). If desired, streaming can be reserved specifically for the final natural-language summary generation only, where response length justifies it. |

## Feature Dependencies

```
Chat de Diagnóstico (conversation + classification)
    └──requires──> Subtopic taxonomy per discipline (content data model)
                       └──requires──> Content table (apostila/vídeo/trecho tagged by subtopic + difficulty)

Motor de Recomendação (deterministic matching)
    └──requires──> Chat de Diagnóstico output (subtopic + mastery level per answer)
    └──requires──> Content table (same as above — shared dependency)
    └──enhances-with──> AI natural-language summary (optional layer, not a hard dependency)

Painel de Progresso da Sessão
    └──requires──> Motor de Recomendação output (materials + gap classifications)
    └──requires──> Session state (in-memory, no auth) to persist across multiple topic diagnostics
    └──enhances──> Motor de Recomendação (shows "marcar como revisado" state, closing the loop)

"Marcar como revisado"
    └──requires──> Motor de Recomendação + Tela de Resultado (needs cards to exist first)
    └──feeds──> Painel de Progresso (revisado count)

Progress trail ("Pergunta 3 de 7")
    └──requires──> Fixed or bounded question-count logic in Chat de Diagnóstico (must know total in advance or estimate it)

Non-punitive tone/copy
    └──cross-cuts──> all three priority features (not a standalone feature, a constraint applied everywhere)

Confiança da classificação (deferred) ──would enhance──> Chat de Diagnóstico
Modo retomar diagnóstico (deferred) ──would enhance──> Painel de Progresso (session resilience)
Exportar PDF (deferred) ──requires──> Motor de Recomendação + Tela de Resultado (reads same data)
Tela de admin de conteúdo (deferred) ──requires──> Content table (same data model, adds a write path)

Adaptive/branching question selection (anti-feature) ──conflicts──> Fixed 5-8 question scope (MVP decision)
AI direct teaching (anti-feature) ──conflicts──> Deterministic-matching architecture (core constraint)
Gamification/streaks (anti-feature) ──conflicts──> Non-punitive, "guided not evaluated" Core Value
```

### Dependency Notes

- **Both priority features 1 and 2 share the content table as a hard dependency.** The subtopic taxonomy and content tagging (subtopic, difficulty, format, exact excerpt reference) must exist and be populated *before* either the diagnostic classification or the recommendation matching can be meaningfully tested. This is the actual critical-path bottleneck for the MVP, more than any UI work — treat content modeling as a phase-zero task.
- **The Progress Panel depends on both other priority features' outputs**, so it is correctly sequenced last, but its *state management* (in-memory session spanning multiple topic diagnostics) should be designed alongside the Chat feature, not bolted on afterward — retrofitting session continuity is more expensive than designing for it from the start.
- **Non-punitive tone is a cross-cutting constraint, not a discrete feature.** It should be checked at every screen/copy decision (question phrasing, transition messages, empty states, the "no gaps found" state, even error/loading states), not implemented once and considered done.
- **The three deferred "Considerado para depois" items are each cheap add-ons precisely because they're designed to read from existing data models** (PDF export reads the results screen's data; admin screen reads/writes the same content table) rather than requiring new architecture. This validates deferring them — they don't block or reshape the MVP architecture.
- **Anti-features conflict with, rather than depend on, the core architecture** — they're excluded not because they're unbuildable but because building them would require *undoing* the deterministic-matching and non-punitive-tone constraints that define this product. Flagging this explicitly protects against scope creep disguised as "obvious improvements."

## MVP Definition

### Launch With (v1) — Demo Day

These three are already fixed per PROJECT.md; listed here with the sub-features that make each one complete rather than partial.

- [ ] **Chat de Diagnóstico** — topic selection, 5-8 question conversational arc (MC + free text), per-answer subtopic+mastery classification (background, not shown live), typing indicator, "Pergunta X de Y" progress trail, non-punitive acknowledgment copy
- [ ] **Motor de Recomendação + Tela de Resultado** — deterministic subtopic/difficulty matching against content table, AI-generated natural-language summary, per-subtopic cards with recommended material + "Marcar como revisado," positive reinforcement state for zero-gap runs
- [ ] **Painel de Progresso da Sessão** — cross-topic session history (topics diagnosed, subtopics dominado/pendente, materials revisado), start-new-diagnostic-without-losing-history, restart session (new session_id)

### Add After Validation (v1.x)

Trigger: core loop is validated (Demo Day feedback positive, or first real users show a specific friction point these would resolve).

- [ ] Indicador de confiança da classificação — add if real usage shows LLM subtopic misclassification is a recurring, user-noticed problem
- [ ] Modo "retomar diagnóstico" — add if session abandonment (tab close mid-diagnostic) proves to be a common real-world failure mode outside the demo context
- [ ] Correction affordance ("isso não parece certo?") on classification — lighter-weight alternative to full confidence UI if trust-in-classification becomes a concern

### Future Consideration (v2+)

Defer until single-user, single-session product-market signal is established and multi-user/persistent use cases are validated.

- [ ] Exportar PDF do diagnóstico — defer until there's evidence students actually want to bring this to a teacher/tutor (real usage question, not an assumption)
- [ ] Tela de admin para popular conteúdo — defer until content volume/velocity makes direct DB editing genuinely painful (fine for MVP-scale content sets)
- [ ] Autenticação/multi-user — defer until there's a reason to persist a student's history across sessions/devices, which requires accounts
- [ ] Áudio/voz — explicitly out of scope per constraints; only a code-comment placeholder for now
- [ ] Adaptive/branching question difficulty within the diagnostic — defer until the fixed 5-8 question arc shows a specific gap it can't resolve (e.g., topics too broad for a flat question set)

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Chat de Diagnóstico (core conversation + classification) | HIGH | MEDIUM | P1 |
| Content table / subtopic taxonomy (enabling data model) | HIGH | MEDIUM | P1 |
| Motor de Recomendação (deterministic matching) | HIGH | MEDIUM | P1 |
| Tela de Resultado (cards, summary, mark-as-reviewed) | HIGH | LOW-MEDIUM | P1 |
| Painel de Progresso da Sessão | HIGH (Demo Day proof of value) | MEDIUM | P1 |
| Progress trail ("Pergunta X de Y") | MEDIUM-HIGH | LOW | P1 (bundled into Chat) |
| Non-punitive copywriting pass (all screens) | HIGH | LOW | P1 (cross-cutting, cheap, high impact) |
| Positive/zero-gap reinforcement state | MEDIUM | LOW | P1 (bundled into Results) |
| Indicador de confiança da classificação | MEDIUM | MEDIUM | P3 |
| Modo retomar diagnóstico | MEDIUM | MEDIUM-HIGH | P3 |
| Exportar PDF | LOW-MEDIUM (unvalidated demand) | LOW-MEDIUM | P3 |
| Tela de admin de conteúdo | LOW (dev-only value) | MEDIUM | P3 |
| Gamification (streaks/points) | LOW (conflicts with core value) | MEDIUM | Do not build |
| AI direct teaching in-chat | LOW (conflicts with architecture) | N/A | Do not build |
| Full adaptive/psychometric question selection | LOW (over-engineered for scope) | HIGH | Do not build (for v1) |

**Priority key:**
- P1: Must have for launch (Demo Day)
- P2: Should have, add when possible (none identified — the fixed MVP is intentionally lean; next tier is P3/deferred)
- P3: Nice to have, future consideration

## Competitor Feature Analysis

| Feature | Khanmigo (AI tutoring) | ALEKS / Duolingo Placement (adaptive assessment) | Degreed/Cornerstone (skill-gap tools) | Our Approach |
|---------|--------------------------|---------------------------------------------------|------------------------------------------|--------------|
| Question delivery | Open-ended dialogue, Socratic follow-ups, no fixed count | Adaptive item selection from calibrated bank, ~25-30 questions (ALEKS) or ~10 min (Duolingo) | Self/manager rating forms, not conversational | Fixed 5-8 question conversational arc per topic — right-sized for single-topic scope, not whole-course |
| Handles wrong/weak answers | AI asks guiding questions, tries to lead student to the answer itself | Silently adjusts next question difficulty; no explanation given mid-test | N/A (self-report, no "wrong") | AI acknowledges non-punitively, does NOT teach or correct in-chat; defers to post-diagnostic recommendation |
| Output after assessment | Ongoing tutoring relationship, no discrete "result" | Placement into course level / knowledge-state map | Skill gap report + auto-recommended courses/resources from library | Recommendation cards mapped deterministically to curated content (apostila/vídeo/trecho), with traceable "why" |
| Progress visualization | Streak/session history within Khan Academy's broader platform | Knowledge-state pie chart (ALEKS "pie" visualization) showing mastered vs. not-yet-ready topics | Team/individual skills dashboards, gap counts, trend lines | Trilha (dot-track) + Progress Panel — single-session, cross-topic mastery map, calmer visual language (no red, no urgency) |
| Emotional tone | Warm but pedagogically directive ("what have you tried?") | Neutral/clinical, test-like | Neutral/professional, HR-oriented | Deliberately warm + non-evaluative ("isso ainda não ficou claro" register), closer to coaching than testing or HR reporting |
| Explainability of output | Conversational, implicit (you "get" why via the dialogue) | Mostly opaque (knowledge-state math not shown to student) | Explainability is an active research gap even in mature systems (per literature) | Explicit by construction: rule-based matching means every recommendation traces to subtopic + difficulty rule, not a black box |

## Sources

- [Khanmigo Deep Dive: How Khan Academy's AI is Shaping Education](https://skywork.ai/skypage/en/Khanmigo-Deep-Dive:-How-Khan-Academy's-AI-is-Shaping-the-Future-of-Education/1972857707881885696) — MEDIUM confidence (aggregator, cross-checked against multiple other Khanmigo sources returned in the same search)
- [Sal Khan wants to give every student on Earth a personal AI tutor — Freethink](https://www.freethink.com/consumer-tech/khanmigo-ai-tutor) — MEDIUM confidence
- [Research Behind ALEKS — Knowledge Space Theory (official)](https://www.aleks.com/about_aleks/knowledge_space_theory) — HIGH confidence (official vendor documentation)
- [A practical perspective on knowledge space theory: ALEKS and its data — ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0022249621000134) — HIGH confidence (peer-reviewed)
- [An Evaluation of a Placement Assessment for an Adaptive Learning System — Educational Data Mining](https://educationaldatamining.org/edm2024/proceedings/2024.EDM-industry.61/index.html) — HIGH confidence (peer-reviewed conference proceedings)
- [How the Duolingo English Test Prioritizes the Test-Taker Experience](https://blog.duolingo.com/what-if-tests-were-delightful/) — HIGH confidence (official Duolingo blog)
- [Duolingo English Test: Computer Adaptive Testing](https://englishproficiency.com/duolingo/exam-format/computer-adaptive-testing/) — MEDIUM confidence
- [Duolingo — Streak System Detailed Breakdown & Design — Medium](https://medium.com/@salamprem49/duolingo-streak-system-detailed-breakdown-design-flow-886f591c953f) — LOW-MEDIUM confidence (single-author analysis, cross-checked against streak-anxiety redesign coverage)
- [Duolingo Streaks and the 'Loss Aversion' Trap: A Parent's Guide](https://screenwiseapp.com/guides/duolingo-streaks-and-anxiety-in-kids) — MEDIUM confidence (consistent with widely reported Duolingo streak redesign narrative)
- ["Mistakes Help Us Grow": Facilitating and Evaluating Growth Mindset Supportive Language in Classrooms — arXiv](https://arxiv.org/pdf/2310.10637) — HIGH confidence (peer-reviewed/preprint research)
- [Feedback and holistic scoring strategies to build growth mindset](https://feedbackfruits.com/blog/nurturing-a-growth-mindset-with-quality-feedback-and-holistic-scoring) — MEDIUM confidence
- [The User Experience of Customer-Service Chat: 20 Guidelines — NN/g](https://www.nngroup.com/articles/chat-ux/) — HIGH confidence (Nielsen Norman Group, authoritative UX research firm)
- [Wait UX — Fluent 2 Design System (Microsoft, official)](https://fluent2.microsoft.design/wait-ux) — HIGH confidence (official design system documentation)
- [Top 12 Skills Gap Analysis Tools — Eztrackr Blog](https://www.eztrackr.app/blog/skills-gap-analysis-tools) — MEDIUM confidence (aggregator, cross-checked against multiple similar tool-roundup sources)
- [Skills Gap Analysis Tool: Visual Reports — Skills Base (official product site)](https://www.skills-base.com/skills-gap-analysis-tool) — MEDIUM confidence (vendor-sourced but consistent with category norms)
- [Automatic Short Answer Grading in the LLM Era — ACM LAK 2025](https://dl.acm.org/doi/10.1145/3706468.3706481) — HIGH confidence (peer-reviewed conference paper)
- [Explainable Recommendation: A Survey and New Perspectives](https://www.researchgate.net/publication/340553605_Explainable_Recommendation_A_Survey_and_New_Perspectives) — HIGH confidence (peer-reviewed survey)
- [A Survey of Knowledge Tracing: Models, Variants, and Applications — arXiv](https://arxiv.org/pdf/2105.15106) — HIGH confidence (peer-reviewed/preprint survey)
- Project context: `C:\Users\felipe.serapiao\AprendeAI\.planning\PROJECT.md` — HIGH confidence (source of truth for scope/constraints)

---
*Feature research for: AI-powered study-gap diagnostic & recommendation web app (Aprende AI)*
*Researched: 2026-07-02*
