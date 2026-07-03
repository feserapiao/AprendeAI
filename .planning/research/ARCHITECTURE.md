# Architecture Research

**Domain:** AI-assisted diagnostic chat + deterministic recommendation engine (EdTech, local MVP)
**Researched:** 2026-07-02
**Confidence:** HIGH (component boundaries, data flow, build order — based on well-established LLM structured-output patterns and standard Next.js full-stack conventions) / MEDIUM (exact library choices, since stack is not yet locked)

## Standard Architecture

### System Overview

```
┌──────────────────────────────────────────────────────────────────────────┐
│                              UI LAYER (React)                             │
├──────────────────┬──────────────────────────┬─────────────────────────────┤
│   Chat Surface    │      Results Surface      │      Progress Panel        │
│  (bolhas, Trilha  │  (cards de recomendação,  │  (temas diagnosticados,    │
│   de perguntas)   │   resumo em linguagem     │   subtópicos dominados/    │
│                   │   natural)                │   pendentes, "revisado")   │
└─────────┬─────────┴─────────────┬────────────┴──────────────┬──────────────┘
          │ POST /api/chat        │ GET /api/session/:id       │ GET /api/session/:id
          │ (aluno responde)      │ (ler resultado)             │ (ler progresso)
          ▼                       ▼                             ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                         ORCHESTRATION LAYER (server)                      │
│  ┌────────────────────────┐        ┌─────────────────────────────────┐   │
│  │  Chat Orchestrator      │───────▶│  Answer Classifier                │  │
│  │  - gera próxima pergunta│        │  - IA: resposta livre →           │  │
│  │  - decide fim (5-8 perg)│        │    {subtopico, nivel_dominio,     │  │
│  │  - injeta contexto      │        │     confianca}                    │  │
│  │    (subtópicos já       │        │  - saída ESTRUTURADA (schema      │  │
│  │    cobertos na sessão)  │        │    fixo, validada, sem texto livre│  │
│  └───────────┬─────────────┘        └────────────────┬──────────────────┘  │
│              │ usa LLM (perguntas)                    │ usa LLM (classif.) │
│              │                                         │                    │
│  ═══════════ FRONTEIRA IA → DETERMINÍSTICO (hard boundary) ══════════════ │
│              │                                         │                    │
│              ▼                                         ▼                    │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │              Deterministic Recommendation Engine                     │  │
│  │  - input: lista de {subtopico, nivel_dominio} da sessão              │  │
│  │  - regra fixa: filtra nivel_dominio IN (parcial, nao_dominado)       │  │
│  │  - query: content WHERE disciplina=X AND subtopico=Y                 │  │
│  │           ORDER BY nivel_dificuldade ASC                             │  │
│  │  - NENHUMA chamada de LLM aqui                                       │  │
│  └───────────────────────────┬─────────────────────────────────────────┘  │
│                               │ lista determinística de recomendações      │
│                               ▼                                            │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │      Summary Writer (IA) — SOMENTE prosa, recebe dados já prontos    │  │
│  │  - input: recomendações determinísticas + classificações             │  │
│  │  - output: parágrafo em linguagem natural (tom encorajador)          │  │
│  │  - NÃO decide o quê recomendar, só como descrever o que já foi       │  │
│  │    decidido deterministicamente                                      │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────┘
          │
          ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                              DATA LAYER                                   │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────────┐ │
│  │ Session Store       │  │ Content Table       │  │ (optional) Message   │ │
│  │ (in-memory or       │  │ (curated, seeded,   │  │  Log (for debugging  │ │
│  │  SQLite row per      │  │  read-mostly)       │  │  classification /    │ │
│  │  session_id)         │  │                     │  │  audit trail)        │ │
│  └───────────────────┘  └───────────────────┘  └───────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

| Component | Responsibility | Typical Implementation |
|-----------|----------------|------------------------|
| Chat Orchestrator | Drives the diagnostic conversation: picks/generates next question, tracks how many questions asked (5–8), decides when the diagnostic ends, feeds prior context (subtopics already probed) to avoid repetition | Server-side function/route handler; LLM call with a system prompt encoding tone-of-voice rules + list of subtopics for the chosen discipline; no persistence logic itself |
| Answer Classifier | Converts one free-text (or multiple-choice) student answer into a structured judgment: which subtopic it addresses and the mastery level | LLM call constrained to a fixed schema (e.g. Zod: `{ subtopico: enum, nivel_dominio: 'dominado'\|'parcial'\|'nao_dominado', confianca?: number }`) — this is the **only** place natural language becomes structured data |
| Deterministic Recommendation Engine | Pure function/query: given classified gaps, returns ordered content recommendations. Zero LLM involvement. Fully unit-testable, fully traceable | Plain TypeScript function + SQL/ORM query: `WHERE disciplina = ? AND subtopico = ? AND status != 'dominado' ORDER BY nivel_dificuldade ASC` |
| Summary Writer | Takes the deterministic recommendation list (already decided) and the classification results, and writes an encouraging natural-language paragraph describing them. Cannot alter which items are recommended | LLM call with recommendations serialized as structured input (JSON) in the prompt; output is prose only, rendered as-is (or with minimal templating) |
| Content Table | Curated, read-mostly catalog of study material (apostila/vídeo/exercício) tagged by discipline, subtopic, difficulty | Seeded table (SQLite/Postgres) or static JSON if truly local-only; never written to by the app itself in MVP (no student-facing edit) |
| Session State Manager | Holds everything about the current diagnostic run: session_id, chat transcript, per-subtopic classifications, reviewed-material flags, list of diagnosed disciplines this session | In-memory store keyed by session_id (simplest) or SQLite row keyed by session_id (survives dev-server hot reload); reset = new session_id, no soft-delete needed |
| Chat UI | Renders bubbles, typing indicator, Trilha (question progress), sends student answers | React client component, calls orchestrator via API route, optimistic "sending" state |
| Results UI | Renders recommendation cards per subtopic + AI summary + "mark as reviewed" | React client component, reads session's classification+recommendation output, local mutation for reviewed flag (persisted to session store) |
| Progress Panel UI | Renders Trilha of subtopics across all disciplines diagnosed this session, dominated vs pending, reviewed materials | React client component, reads aggregate session state; triggers "new diagnostic" (new discipline, same session) and "reset session" (new session_id) |

## Recommended Project Structure

```
src/
├── app/
│   ├── api/
│   │   ├── chat/
│   │   │   └── route.ts          # POST: student answer in -> next question or "diagnostic complete" out
│   │   ├── diagnose/
│   │   │   └── [sessionId]/
│   │   │       └── route.ts      # GET: recommendations + summary for a finished diagnostic
│   │   └── session/
│   │       ├── route.ts          # POST: create/reset session
│   │       └── [sessionId]/
│   │           └── route.ts      # GET: full session state (for Progress Panel)
│   ├── chat/page.tsx              # Chat surface
│   ├── resultado/page.tsx         # Results surface
│   ├── progresso/page.tsx         # Progress panel surface
│   └── layout.tsx
├── lib/
│   ├── ai/
│   │   ├── orchestrator.ts        # generateNextQuestion() — LLM call #1
│   │   ├── classifier.ts          # classifyAnswer() — LLM call #2, Zod-constrained
│   │   ├── summarizer.ts          # writeSummary() — LLM call #3, prose only
│   │   ├── prompts.ts             # system prompts, tone-of-voice rules centralized
│   │   └── schemas.ts             # Zod schemas shared by classifier + summarizer input
│   ├── recommendation/
│   │   ├── engine.ts              # recommendForGaps() — PURE function, no LLM import allowed
│   │   └── engine.test.ts         # easy to unit test precisely because it's deterministic
│   ├── session/
│   │   ├── store.ts               # in-memory Map<sessionId, SessionState> (or SQLite-backed)
│   │   └── types.ts               # SessionState, Classification, DiagnosticRun types
│   └── db/
│       ├── schema.ts              # content table schema (Drizzle/Prisma)
│       ├── seed.ts                # seeds curated content table
│       └── client.ts
├── components/
│   ├── chat/                      # ChatBubble, TypingIndicator, Trilha (question mode)
│   ├── results/                   # RecommendationCard, SummaryBlock
│   └── progress/                  # Trilha (subtopic mode), DisciplineSection
└── styles/
    └── tokens.css                  # design-system/aprende-ai/MASTER.md CSS variables
```

### Structure Rationale

- **`lib/ai/` vs `lib/recommendation/` as separate top-level folders (not subfolders of one "engine" module):** this physically enforces the hard constraint. The recommendation engine folder should have zero imports of any AI SDK — that's a lint-able/reviewable invariant, not just a design intention.
- **`schemas.ts` shared between classifier and summarizer:** the summarizer's input type should be exactly the classifier+engine's output type. This prevents the summarizer from "inventing" its own view of the data — it can only describe what already exists.
- **`session/store.ts` isolated:** keeps the "is this in-memory or SQLite" decision swappable without touching orchestration or UI code. For local MVP, an in-memory `Map` is sufficient (per PROJECT.md: "single session in memory, new session_id on reset"), but isolating it behind a small interface (`getSession`, `updateSession`, `resetSession`) means moving to SQLite later (e.g. to survive dev-server restarts) is a one-file change.
- **`db/` only holds the content table** (and optionally a message log for debugging) — it is explicitly not the session store, reinforcing that session state is ephemeral/in-memory while content is curated/persistent.

## Architectural Patterns

### Pattern 1: LLM Call Constrained to Structured Output (the AI/Deterministic boundary)

**What:** Every point where the LLM's output feeds into program logic (not just chat display) must go through a schema-constrained call (e.g., Vercel AI SDK's `generateObject`/`Output.object()` with a Zod schema, or equivalent structured-output/tool-calling mode on the chosen provider). Free-text LLM output is only acceptable for the two places a human actually reads prose: the diagnostic questions and the final summary.
**When to use:** Any transition from "LLM interprets student's natural language" → "system stores a fact used downstream" (i.e., the Answer Classifier).
**Trade-offs:** Slightly more prompt/schema engineering upfront (need `.describe()` on fields, `.nullable()` over `.optional()` for reliability per current AI SDK guidance). Payoff: the classification is type-safe, and the recommendation engine downstream never touches raw LLM text — it only ever sees `{ subtopico: SubtopicoEnum, nivel_dominio: NivelDominio }`.

**Example:**
```typescript
// lib/ai/schemas.ts
import { z } from 'zod';

export const classificationSchema = z.object({
  subtopico: z.string().describe('Um dos subtópicos válidos para esta disciplina'),
  nivel_dominio: z.enum(['dominado', 'parcial', 'nao_dominado']),
  confianca: z.number().min(0).max(1).nullable()
    .describe('Confiança do modelo na classificação; null se não aplicável'),
});

// lib/ai/classifier.ts
import { generateObject } from 'ai';
import { classificationSchema } from './schemas';

export async function classifyAnswer(params: {
  question: string;
  studentAnswer: string;
  subtopicsForDiscipline: string[];
}) {
  const { object } = await generateObject({
    model: /* configured model */,
    schema: classificationSchema,
    prompt: buildClassificationPrompt(params),
  });
  return object; // type-safe, guaranteed to match schema
}
```

### Pattern 2: Pure-Function Deterministic Recommendation Engine

**What:** The recommendation engine is a plain function (or a single parameterized query) with no side effects and no external (LLM) calls. Input: list of classified gaps for the session. Output: ordered list of content items. Same input always produces same output — the "traceable, no hallucination" guarantee the product owner requires comes directly from this being pure/testable.
**When to use:** Any time a gap → content mapping decision is made. This is the load-bearing architectural constraint of the whole project.
**Trade-offs:** Requires the content table to be well-tagged upfront (discipline/subtopic taxonomy must match the classifier's possible outputs exactly, or the join returns nothing). This pushes real work into content curation and schema design early, but that's the correct trade — a fuzzy/LLM-based matcher would be faster to build but breaks the traceability requirement entirely.

**Example:**
```typescript
// lib/recommendation/engine.ts — NO import from 'ai' or any LLM SDK, ever.
import { db } from '@/lib/db/client';
import { content } from '@/lib/db/schema';
import { and, eq, inArray, asc } from 'drizzle-orm';

type Gap = { disciplina: string; subtopico: string; nivel_dominio: 'parcial' | 'nao_dominado' };

export async function recommendForGaps(gaps: Gap[]) {
  if (gaps.length === 0) return []; // triggers "reforço positivo" message, not empty state

  const results = await Promise.all(
    gaps.map((gap) =>
      db.select().from(content).where(
        and(
          eq(content.disciplina, gap.disciplina),
          eq(content.subtopico, gap.subtopico),
        )
      ).orderBy(asc(content.nivel_dificuldade))
    )
  );

  return gaps.map((gap, i) => ({ gap, materiais: results[i] }));
}
```

### Pattern 3: Server-Side Session State, Client Reads Only What It Needs

**What:** All session/diagnostic state (transcript, classifications, recommendations, reviewed flags) lives server-side (in-memory Map or SQLite row), addressed by `session_id`. The client never computes classification or recommendation logic — it only sends answers and renders whatever the server returns.
**When to use:** Throughout — this is standard for any app where business logic must stay authoritative and auditable server-side, and is doubly important here since "traceable recommendation" is a stated product requirement (client-side tampering with recommendation logic would break that guarantee).
**Trade-offs:** Slightly more round-trips than a fully client-driven SPA, but for a chat UI this is natural anyway (each turn is already a network call). In-memory store means a dev-server restart wipes sessions — acceptable for local MVP per PROJECT.md, but worth flagging as a known limitation, not a bug, if it surprises anyone during the Demo Day.

## Data Flow

### Request Flow (one diagnostic turn)

```
[Student types answer] (Chat UI)
    ↓ POST /api/chat { sessionId, answerText }
[Chat Orchestrator route handler]
    ↓ loads session (current subtopic being probed, question count)
    ↓ calls Answer Classifier (LLM, schema-constrained)
[Answer Classifier] → { subtopico, nivel_dominio }
    ↓ writes classification into Session Store
    ↓ Chat Orchestrator decides: more questions? → generate next question (LLM, free text)
                                  done (5-8 asked)? → mark diagnostic complete
    ↓
[Response to Chat UI] ← { nextQuestion } OR { diagnosticComplete: true, redirectTo: '/resultado' }
```

### Results Flow (one diagnostic completion)

```
[Chat UI navigates to Results] (diagnosticComplete = true)
    ↓ GET /api/diagnose/:sessionId
[Route handler]
    ↓ reads all classifications for this diagnostic run from Session Store
    ↓ filters gaps: nivel_dominio IN (parcial, nao_dominado)
    ↓ calls Deterministic Recommendation Engine (NO LLM) → ordered content list
    ↓ calls Summary Writer (LLM) with the recommendation list as structured input
[Summary Writer] → prose paragraph
    ↓ assembles { classifications, recommendations, summaryText }
[Response to Results UI] ← rendered as cards (per subtopic) + summary text
```

### State Management

```
[Session Store: Map<sessionId, SessionState>]
    ↓ (read on every API route)
[API Routes] ←→ [Session Store mutations: addMessage, addClassification, markReviewed, resetSession]
    ↓ (serialized as JSON response)
[Chat UI / Results UI / Progress Panel] — all three are read views over the same SessionState,
   scoped to different slices of it (transcript vs. recommendations vs. cross-discipline aggregate)
```

### Key Data Flows

1. **Answer → Classification → Recommendation (the core diagnostic loop):** Free text (student) → structured classification (LLM, schema-bound) → filtered gap list (pure logic) → content query (deterministic, DB) → prose summary (LLM, read-only view of already-decided data). Note the LLM appears twice but never touches the actual matching decision.
2. **Session-wide progress aggregation:** Every classification ever made in the session (across multiple disciplines) accumulates in the Session Store. The Progress Panel is purely a read/aggregate view — it introduces no new writes except `markReviewed` (student clicking "Marcar como revisado") and `resetSession`/`startNewDiscipline`.
3. **Reset flow:** "Reiniciar sessão" does not mutate the old session — it allocates a new `session_id` and points the client at it. This makes the old session's data naturally garbage-collectable and keeps the "no soft-delete needed" property PROJECT.md implies.

## Scaling Considerations

Given this is an explicit local MVP for a Demo Day (PROJECT.md: "sem auth, sem voz, single-user"), classic scaling tables are mostly not the risk. The realistic version of this table is about session count / concurrent conversations during the demo, not user growth.

| Scale | Architecture Adjustments |
|-------|--------------------------|
| Single demo session (current target) | In-memory `Map` session store is fine; content table can even be a seeded SQLite file or static JSON |
| A handful of concurrent demo attendees trying it | Still fine with in-memory Map (keyed by session_id, no cross-session leakage) — no adjustment needed as long as the process doesn't restart |
| Post-MVP: real multi-user product | Would need: persistent session store (SQLite → Postgres), auth, rate-limiting on LLM calls, and moving from in-memory to a real DB/cache (Redis) for session state so restarts don't wipe active diagnostics |

### Scaling Priorities

1. **First realistic bottleneck (even in MVP):** LLM latency on each chat turn (question generation + classification = 2 LLM calls per turn). Mitigate with streaming the question text to the UI so perceived latency is lower, and keeping the classifier prompt small (schema + last answer only, not full transcript) to reduce token count and response time.
2. **Second (only relevant post-MVP):** Session store becoming a shared mutable bottleneck under concurrent load — solved by moving off a single in-process `Map` to a proper store, but explicitly out of scope now.

## Anti-Patterns

### Anti-Pattern 1: Letting the LLM "pick" the recommended content directly

**What people do:** Prompt the LLM with "here are the gaps and here's the content catalog, recommend the best items" and let it return the chosen content IDs/titles in free text or even structured form.
**Why it's wrong:** Violates the project's hard constraint directly. Even with structured output, if the LLM is choosing *which content row* to recommend, you reintroduce hallucination risk (wrong reference, invented chapter/page number, non-existent item) and lose traceability/auditability — the exact failure mode the product owner is explicitly avoiding.
**Instead:** LLM only ever produces `{subtopico, nivel_dominio}`. A separate, LLM-free function/query does `WHERE disciplina = ? AND subtopico = ?` against the curated content table. The LLM's only job downstream is to describe, in prose, a list it did not choose.

### Anti-Pattern 2: Mixing classification and summary generation into a single LLM call

**What people do:** One big prompt that says "read this answer, classify it, AND write encouraging feedback" in one shot, parsing both out of one response.
**Why it's wrong:** Couples a machine-readable output (needed for the recommendation engine) with a human-readable output (prose) in one call. Makes the classification less reliable (schema-constrained calls with `generateObject` are more reliable than parsing a mixed free-text+JSON blob), and makes it much harder to unit test the classification independently of tone-of-voice/copy changes.
**Instead:** Two distinct LLM calls with distinct responsibilities (Answer Classifier vs. Summary Writer), as in the Component Responsibilities table above. Copy/tone changes to the summary should never risk breaking classification accuracy.

### Anti-Pattern 3: Storing session state client-side (localStorage/React state only)

**What people do:** For a "simple local MVP," keep the whole diagnostic (transcript, classifications) in client React state or localStorage to avoid building a session store.
**Why it's wrong:** PROJECT.md explicitly calls out "estado em memória da sessão, não localStorage" as a *future* consideration, implying the session's source of truth must be server-side now. It also means the deterministic recommendation engine (which must run server-side, with no LLM/business logic exposed to the client) needs the classifications to already be server-side to query against them safely — otherwise you'd need to round-trip client state back to the server anyway, at which point there was no benefit to storing it client-side.
**Instead:** Client only ever holds transient UI state (input field value, "sending" flag). All durable diagnostic state lives in the server-side Session Store, addressed by `session_id` (which the client does hold, typically in a cookie or query param).

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| LLM provider (OpenAI/Anthropic/etc., stack TBD) | Server-side only, via AI SDK (`generateText` for questions/summary, `generateObject` for classification) | Never call the LLM from the client — API keys stay server-side; also keeps the AI/deterministic boundary enforceable (client literally cannot reach the LLM to influence recommendation) |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| Chat Orchestrator ↔ Answer Classifier | Direct function call (same process, server-side) | Both are "AI layer" — fine to compose directly |
| Answer Classifier → Recommendation Engine | Structured data only (`{subtopico, nivel_dominio}`), via Session Store as the intermediary | This is the hard boundary — enforce via module structure (`lib/ai/` never imported by `lib/recommendation/`) and consider a lightweight lint rule or code review checklist item |
| Recommendation Engine → Summary Writer | Structured data only (already-decided recommendation list serialized as prompt input) | Summary Writer must not receive the raw content catalog or gap list "to choose from" — only the final decided list, to prevent it from ever second-guessing the deterministic decision |
| API routes ↔ Session Store | Direct function call (in-memory) or DB client call (if SQLite-backed) | Wrap behind a small interface (`getSession`/`updateSession`) so swapping in-memory → SQLite later doesn't ripple into route handlers |
| UI surfaces ↔ API routes | HTTP (fetch/Server Actions) | Chat surface polls/calls per-turn; Results and Progress surfaces are read-mostly (GET), with small mutations (`markReviewed`, `resetSession`) |

## Sources

- [AI SDK — Vercel](https://vercel.com/docs/ai-sdk) — HIGH confidence, official docs, `generateObject`/structured output pattern
- [Structured Data Extraction | Vercel Academy](https://vercel.com/academy/ai-sdk/structured-data-extraction) — HIGH confidence, official, confirms Zod schema pattern (`.nullable()` over `.optional()`, `.describe()` usage) for reliable structured LLM output, and the general principle of separating extraction from presentation logic
- [AI SDK 6 - Vercel](https://vercel.com/blog/ai-sdk-6) — MEDIUM confidence, official blog, current SDK direction
- [Structured Output | AI SDK Patterns - Vercel](https://ai-sdk-patterns.vercel.app/patterns/structured-output) — MEDIUM confidence, community reference confirming `generateObject`/`streamObject` as the standard classification mechanism
- [Prisma + Next.js official guide](https://www.prisma.io/nextjs) — MEDIUM confidence, official docs, informs local SQLite/ORM setup for content table and optional session persistence
- Project-internal: `.planning/PROJECT.md` and `design-system/aprende-ai/MASTER.md` — HIGH confidence, authoritative source for hard constraints (AI/deterministic boundary, in-memory session, Trilha states, tone-of-voice rules) used throughout this document

---
*Architecture research for: AI-assisted diagnostic chat + deterministic recommendation engine*
*Researched: 2026-07-02*
