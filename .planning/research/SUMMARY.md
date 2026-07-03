# Project Research Summary

**Project:** Aprende AI
**Domain:** AI-powered study-gap diagnostic & recommendation web app (conversational assessment + deterministic content matching, pt-BR, local-first Demo Day MVP)
**Researched:** 2026-07-02
**Confidence:** HIGH

## Executive Summary

Aprende AI occupies a genuine white space at the intersection of three existing product categories — AI tutoring (Khanmigo), adaptive diagnostic assessment (ALEKS, Duolingo Placement), and corporate skill-gap-to-resource matching (Degreed, Cornerstone) — but does something none of them do: diagnose via conversational AI, then route to curated material via a fully deterministic, traceable matching engine, without the AI ever teaching or choosing content itself. This separation of concerns is both the product's core differentiator and its central architectural constraint. Experts building this kind of system draw a hard boundary between the "AI layer" (question generation, free-text-to-structured classification, natural-language summary) and the "deterministic layer" (gap → content lookup, pure function, zero LLM calls, fully unit-testable) — and every major research thread (stack, architecture, pitfalls) converges on protecting that boundary as the single most important design decision in the project.

The recommended approach is a single Next.js 16 (App Router) application using the Claude Sonnet 5 API directly via `@anthropic-ai/sdk`, with `zodOutputFormat()`/structured outputs enforcing that the LLM's classification output (`{subtopico, nivel_dominio}`) is schema-guaranteed before it ever reaches the recommendation engine. Content storage should default to the simplest thing that works (a JSON file or `better-sqlite3`, not a hosted DB), no auth, and server-side session state addressed by `session_id`. Three fixed features constitute the entire MVP: Chat de Diagnóstico, Motor de Recomendação + Tela de Resultado, and Painel de Progresso da Sessão — all three already scoped in PROJECT.md and reinforced as correct by feature-landscape research (no direct competitor combines diagnosis, deterministic routing, and non-punitive tone the way this product does).

The key risks are not exotic: LLM classification drift across a multi-turn conversation, structured-output edge cases silently corrupting the recommendation pipeline, in-memory session state that appears to work in local dev but silently loses data on refresh/restart, empty-content-match cases when a subtopic has no tagged material, and — highest-visibility of all — total dependency on a live LLM API during a synchronous, time-boxed Demo Day presentation with no offline fallback. Every one of these is well-documented and cheaply preventable if designed for from the start (stateless per-answer classification, runtime schema validation with closed enums, persisted session store instead of a bare in-memory Map, an explicit empty-state UI, and a pre-seeded offline demo mode) — but expensive and visible if discovered late, since several of them fail exactly at the moment the product is supposed to prove its value (in front of an audience, on the "wow moment" screen).

## Key Findings

### Recommended Stack

Next.js 16 (App Router) as a single full-stack app is the clear choice — it collapses the chat frontend and the diagnostic/matching backend into one deployable, avoids CORS/two-dev-server overhead, and matches the "local-first, fast to build" constraint. Claude Sonnet 5 via `@anthropic-ai/sdk`, paired with Zod and `zodOutputFormat()` for the classification call, is the only AI integration needed and directly solves the "must be traceable, never hallucinated" requirement through grammar-constrained sampling rather than prompt compliance. Data storage should default to the simplest option that satisfies scope: a JSON content file plus in-memory/SQLite session state for a handful of rows, or `better-sqlite3` if session persistence across a dev-server restart is needed as a safety net — never a hosted/networked DB, which introduces unnecessary demo-day failure surface (wifi, cold starts, auth setup). No auth library, no heavy client state manager (Redux/Zustand) — both are explicitly out of scope and would burn time better spent on the diagnostic/matching flow.

**Core technologies:**
- Next.js 16 (App Router, Turbopack) — single app for UI + API routes, matches local-first constraint
- React 19.2 (bundled) + TypeScript 5.7+ — Server Components for static panels, one shared `types.ts` for the classification/content contract to prevent silent wrong-recommendation bugs
- @anthropic-ai/sdk + Claude Sonnet 5 — direct, server-side-only LLM client; Sonnet 5 is the right speed/intelligence balance for a 5-8 turn diagnostic (avoid Opus for latency, avoid Haiku for nuanced open-answer classification)
- Zod + `zodOutputFormat()` — schema-guaranteed JSON from the classifier, the mechanical seam between "AI conducts conversation" and "deterministic engine matches gaps"
- better-sqlite3 (or plain JSON for small content sets) — zero-network local data store; content table read-mostly, session state as the one thing that must persist reliably

### Expected Features

Feature research confirms the three PROJECT.md-fixed features are correctly scoped and cover all table-stakes expectations when built out completely (progress trail, typing indicator, non-punitive copy throughout, positive zero-gap state, mobile-usable chat input). The product's real differentiation is the deterministic, rule-based gap→content matching itself (traceable by construction, unlike any AI-tutor competitor) plus subtopic-level mastery classification and a cross-topic Progress Panel that acts as the Demo Day "proof of value." Several tempting additions are explicitly anti-features that would undermine the core value proposition and must be actively guarded against, not just deprioritized.

**Must have (table stakes):**
- "Pergunta X de Y" progress trail, updated live — reduces open-ended-duration anxiety
- Typing/thinking indicator for any response over ~2s
- Clear visual distinction between MC and free-text input modes
- Non-punitive language everywhere (not just results — every micro-interaction, transition, and error state)
- No visible score/mastery signal during the chat — classification stays background until results
- Session continuity across multiple diagnosed topics without losing prior results
- One-tap "mark as reviewed," no confirmation modal
- Explicit positive state for zero-gap runs (not a fallback afterthought)

**Should have (competitive differentiators):**
- Deterministic, rule-based gap→content matching — the central trust claim, no competitor guarantees this
- Subtopic-level (not topic-level) mastery classification delivered via natural conversation
- Difficulty-ordered recommendation sequencing within a subtopic
- AI-authored natural-language summary layered strictly on top of (never altering) deterministic results
- Session Progress Panel as a cross-topic mastery map (Trilha) — the Demo Day "wow" screen

**Defer (v2+):**
- Confidence/uncertainty indicator on classification — adds UI/logic without proving the core loop
- Resume diagnostic mid-session / localStorage persistence — real complexity, low Demo Day payoff
- PDF export of diagnostic summary — unvalidated demand, cheap to add later since it reads existing data
- Admin screen for content editing — dev-only value at MVP content scale
- Full adaptive/branching (IRT-style) question selection — wrong scope for a 5-8 question, single-topic diagnostic
- Gamification (streaks, points, leaderboards) — actively conflicts with the "never feel evaluated" core value; do not build, ever, not just "later"
- AI directly teaching/explaining content in-chat — the single most tempting scope-creep vector; violates the architecture's foundational AI/deterministic boundary

### Architecture Approach

The system is organized around one hard boundary — "AI layer" vs. "deterministic layer" — enforced physically through module structure (`lib/ai/` vs `lib/recommendation/`, with the recommendation engine folder never importing any LLM SDK). Three narrow, single-purpose LLM calls (question generation, per-answer classification, final summary) surround one pure, zero-LLM matching function, and all durable session state lives server-side, addressed by `session_id`, never trusted to the client.

**Major components:**
1. **Chat Orchestrator** — drives the conversation, generates next question, decides when the 5-8 question diagnostic ends, feeds only the running subtopic-coverage state (not full transcript) to keep latency and drift low
2. **Answer Classifier** — stateless, single-turn, schema-constrained LLM call converting one answer into `{subtopico, nivel_dominio}`; the only place free text becomes structured fact
3. **Deterministic Recommendation Engine** — pure TypeScript function/query, zero LLM calls, filters gaps and joins against the content table ordered by difficulty; fully unit-testable, the load-bearing traceability guarantee
4. **Summary Writer** — LLM call that only describes already-decided recommendations in encouraging prose; cannot alter what was recommended
5. **Session State Manager** — server-side store (persisted, not bare in-memory) keyed by `session_id`, backing the Chat, Results, and Progress Panel surfaces as read views over the same state

### Critical Pitfalls

1. **Classification drift across the 5-8 question diagnostic** — LLM judges lose 15-27 points of accuracy in multi-turn settings and show poor self-agreement. Avoid by classifying each answer immediately, statelessly (question + rubric + this answer only, no transcript), at temperature 0, with example-anchored rubric criteria.
2. **Structured-output failures silently corrupt the recommendation pipeline** — provider-side schema enforcement is not a complete guarantee (refusals, truncation, unexpected-but-valid values). Avoid by validating every classification response at the application layer and constraining `subtopico` to a closed enum derived from the actual content table, with a defined fallback (never silently drop or mark "dominado") on validation failure.
3. **Live LLM API dependency kills the Demo Day presentation** — providers have multiple outages per month; several documented cases of demos failing on stage from API errors/timeouts. Avoid with a pre-seeded, fully offline demo path (indistinguishable from live) plus retry-with-backoff and on-brand fallback messaging, designed in from the start rather than bolted on.
4. **Deterministic engine has no defined behavior for empty/missing content** — sparse MVP content coverage means some classified subtopics will have zero matching rows. Avoid with an explicit, warmly-worded "not available yet" empty state and a pre-demo content-coverage validation script.
5. **In-memory-only session state doesn't survive what it needs to** — module-level memory is silently wiped by dev-server hot reload, serverless cold starts, or even a page refresh. Avoid by persisting session state (SQLite at minimum) keyed by `session_id` kept in a cookie/URL, tested explicitly against a hard page refresh mid- and post-diagnostic.

(Two additional pitfalls worth carrying into planning: scope creep from "guiding to content" into "teaching the content" directly in-chat, and quadratic token/latency growth from naively resending full conversation history on every call — both share the same architectural fix as Pitfall 1: keep classification calls stateless and scope conversational context intentionally.)

## Implications for Roadmap

Based on combined research, the critical-path bottleneck is **not** UI work — it's the content table / subtopic taxonomy (a hard shared dependency of both the Chat and Recommendation Engine), and the AI/deterministic boundary must be architected correctly from the very first implementation, not retrofitted. Suggested phase structure:

### Phase 1: Content Model & Deterministic Recommendation Engine
**Rationale:** Both the diagnostic classifier and the matching engine depend on a well-tagged subtopic taxonomy and content table — this is the actual bottleneck research identified, more than any UI work. Building the deterministic engine first (as a pure, zero-LLM function) also lets it be fully unit-tested before any AI call exists, proving the core traceability guarantee independently.
**Delivers:** Content table schema + seed data (discipline, subtopic, difficulty, format), `recommendForGaps()` pure function with unit tests, defined empty-match fallback state.
**Addresses:** Deterministic gap→content matching (differentiator), difficulty-ordered sequencing.
**Avoids:** Pitfall 4 (empty/missing content behavior) — must be a named acceptance criterion here, not discovered later.

### Phase 2: Diagnostic Chat (Conversation + Classification)
**Rationale:** Depends on Phase 1's subtopic taxonomy existing. This is the highest-risk phase (classification accuracy determines whether the whole product feels "precise" or arbitrary) and must get the AI/deterministic boundary and stateless-classification pattern right from the first implementation.
**Delivers:** Chat Orchestrator (question generation, 5-8 question arc, progress trail), Answer Classifier (stateless, schema-validated, closed-enum subtopic), non-punitive tone system prompt with an explicit "don't teach" guardrail, typing indicator.
**Uses:** @anthropic-ai/sdk, Zod + `zodOutputFormat()`, Claude Sonnet 5.
**Implements:** Chat Orchestrator + Answer Classifier components; enforces the hard AI/deterministic module boundary (`lib/ai/` never imported by `lib/recommendation/`).
**Avoids:** Pitfall 1 (classification drift), Pitfall 2 (structured-output corruption), Pitfall 6 (scope creep into teaching), Pitfall 7 (token/latency growth from full-history resends).

### Phase 3: Session State & Persistence
**Rationale:** Must be settled before or alongside Phase 2/4, since both the Chat and Progress Panel need a reliable server-side session store — retrofitting persistence after building against a bare in-memory Map is expensive and research flags this as a likely-to-be-discovered-late failure. Sequencing it as its own phase (or an explicit cross-cutting task inside Phase 2) prevents it being an afterthought.
**Delivers:** Persisted session store (SQLite or equivalent) keyed by `session_id` in cookie/URL, surviving page refresh and dev-server restart.
**Avoids:** Pitfall 5 (in-memory session state loss) — verified via explicit hard-refresh test.

### Phase 4: Results Screen & Recommendation Presentation
**Rationale:** Depends on Phase 1 (engine) and Phase 2 (classification output) both being complete and validated.
**Delivers:** Recommendation cards per subtopic, AI-authored summary (Summary Writer, prose-only, reads already-decided data), "mark as reviewed," positive zero-gap reinforcement state, empty-content-match UI state.
**Implements:** Summary Writer component; enforces that the summary cannot alter what was recommended (schema-shared input type between classifier/engine output and summarizer input).

### Phase 5: Progress Panel (Session Cross-Topic View)
**Rationale:** Correctly sequenced last since it aggregates outputs from both other priority features, but its state-management needs (cross-topic accumulation) should already be satisfied by Phase 3's persistence work, not designed fresh here.
**Delivers:** Trilha (subtopic mode) showing cross-discipline mastery map, "start new diagnostic without losing history," "reiniciar sessão" (new `session_id`).
**Addresses:** Session Progress Panel differentiator — the Demo Day "proof of value" screen.

### Phase 6: Demo Readiness
**Rationale:** This must be an explicit, dedicated phase, not a "we'll be fine" assumption — research found multiple documented cases of live demos failing specifically from LLM API issues, and the seeded/offline capability is cheapest to build if the underlying session/content model already supports "replay" (which Phases 1-3 should have made possible by design).
**Delivers:** Pre-seeded, fully offline demo path (scripted conversation + fixed classification outcomes, cached summary), retry-with-backoff + on-brand fallback messaging for live-mode failures, content-coverage validation script, full "Looks Done But Isn't" checklist pass (tone compliance on worst-case path, hard-refresh persistence test, teaching-guardrail test case).
**Avoids:** Pitfall 3 (live API dependency kills the demo) — the single highest-visibility risk in the whole project.

### Phase Ordering Rationale

- Content/taxonomy work must precede both AI classification and matching logic since both depend on it — this is the actual dependency bottleneck, not a UI sequencing concern.
- The deterministic engine is built and proven (via unit tests, zero LLM) before the AI layer is wired to it, so the "traceable, never hallucinated" guarantee is architecturally validated early rather than hoped for.
- Session persistence is pulled forward (not left until "we need it") specifically because research flags it as a pitfall that looks fine in local dev and fails silently later — sequencing it early avoids retrofitting cost.
- Demo Readiness is a dedicated final phase because its core deliverable (offline/seeded mode) is cheap only if earlier phases were built with "replay a fixed session" in mind — flagging this now prevents it from being bolted on under time pressure right before the event.

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 2 (Diagnostic Chat):** Prompt design for stable, example-anchored classification rubrics and the "don't teach" guardrail is nuanced enough to warrant `--research-phase` — getting the system prompt wrong here directly causes Pitfalls 1 and 6.
- **Phase 6 (Demo Readiness):** Seeded/offline mode design (how to make a scripted session visually indistinguishable from a live one, where to intercept the API boundary) has few established patterns in the research and is worth a focused look before implementation.

Phases with standard patterns (skip research-phase):
- **Phase 1 (Content Model & Recommendation Engine):** Well-documented pure-function/query pattern, standard unit-testing approach — architecture research already provides a concrete code example.
- **Phase 3 (Session State & Persistence):** Standard SQLite-keyed-by-session-id pattern, well-covered by both stack and architecture research.
- **Phase 4 (Results Screen):** Standard component composition over already-decided data; architecture research provides the shared-schema pattern directly.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | Next.js, Claude API, Anthropic SDK, and structured-outputs pattern verified directly against official docs; only supporting-library choices (node:sqlite vs better-sqlite3, Tailwind v4 GA status) are MEDIUM, verified via WebSearch only |
| Features | MEDIUM-HIGH | Patterns synthesized from well-documented adjacent categories (Khanmigo, ALEKS, Duolingo, Degreed/Cornerstone) with peer-reviewed and official-source backing; Aprende AI's exact "diagnose-then-route" category has no direct competitor, so synthesis is cross-category inference rather than direct precedent |
| Architecture | HIGH | Component boundaries, data flow, and build order based on well-established LLM structured-output patterns and standard Next.js full-stack conventions, verified against official Vercel/AI SDK docs; exact library choices are MEDIUM since stack was not fully locked at research time |
| Pitfalls | MEDIUM-HIGH | Multi-turn LLM reliability and structured-output findings backed by recent (2025-2026) benchmarks/papers; Demo Day API-failure pattern backed by multiple independent documented accounts; session-state and chat-UX findings backed by official framework docs and NN/g-caliber UX research |

**Overall confidence:** HIGH

### Gaps to Address

- **better-sqlite3 vs. `node:sqlite` vs. plain JSON:** Node's built-in SQLite module's stabilization status was only verified via WebSearch (blog sources), not official Node release notes. Resolve during Phase 1 by checking `node --version` on the actual demo machine and confirming compatibility before committing to a data-layer choice, or default to the JSON-file variant to sidestep native-binary risk entirely.
- **Tailwind v4 GA/config-model specifics:** Not independently re-verified against current docs at research time. Confirm the CSS-first `@theme` config approach directly against Tailwind docs before writing the design-token integration in the UI phases.
- **Exact subtopic taxonomy granularity:** Feature and architecture research both flag that classifier output and content-table subtopic values must match exactly (closed enum), but the actual taxonomy design (how many subtopics per discipline, how fine-grained) is a content/product decision not resolved by this research — should be finalized as part of Phase 1's content modeling work, ideally validated against a handful of real diagnostic transcripts before locking the enum.
- **Whether to split conversational and classification calls onto different models (Sonnet for conversation, Haiku for classification):** Stack research flags this as a legitimate later optimization, not a v1 requirement — worth revisiting only if latency becomes a real Demo Day concern during rehearsal.

## Sources

### Primary (HIGH confidence)
- https://platform.claude.com/docs/en/about-claude/models/overview — Claude model IDs, pricing, context windows (fetched directly)
- https://platform.claude.com/docs/en/build-with-claude/structured-outputs — `messages.parse()` + `zodOutputFormat()` pattern (fetched directly)
- https://github.com/vercel/next.js/releases — Next.js 16.2.10 verified current stable (fetched directly)
- https://vercel.com/docs/ai-sdk and https://vercel.com/academy/ai-sdk/structured-data-extraction — structured-output/Zod pattern, extraction-vs-presentation separation (official)
- https://www.aleks.com/about_aleks/knowledge_space_theory — official vendor documentation on adaptive diagnostic assessment
- https://arxiv.org/pdf/2505.06120 — multi-turn LLM accuracy degradation benchmark (peer-reviewed/preprint)
- https://www.sciencedirect.com/science/article/abs/pii/S0022249621000134 and https://educationaldatamining.org/edm2024/proceedings/2024.EDM-industry.61/index.html — peer-reviewed adaptive assessment research
- `.planning/PROJECT.md` and `design-system/aprende-ai/MASTER.md` (project files) — authoritative source of scope constraints and design tokens

### Secondary (MEDIUM confidence)
- https://ai-sdk.dev/docs/introduction — Vercel AI SDK major version/package structure (fetched directly, optional-dependency recommendation)
- https://arxiv.org/pdf/2510.27106 — LLM-as-judge self-inconsistency findings
- https://chatgptdisaster.com/api-reliability-crisis.html and https://medium.com/@georgethomasm_89397/your-ai-agent-works-in-demo-it-dies-in-production-heres-why-766055089346 — documented demo-day API failure incidents
- https://www.nngroup.com/articles/chat-ux/ — Nielsen Norman Group chat UX guidelines
- Khanmigo, Duolingo, Degreed/Cornerstone competitor analysis sources (aggregators cross-checked against multiple independent write-ups)

### Tertiary (LOW confidence)
- WebSearch on `node:sqlite` stabilization status — blog sources only, not Node.js official release notes; needs validation against actual demo-machine Node version
- Tailwind v4 GA/config specifics — not independently re-verified in this research pass

---
*Research completed: 2026-07-02*
*Ready for roadmap: yes*
