<!-- GSD:project-start source:PROJECT.md -->

## Project

**Aprende AI**

Agente de diagnóstico e recomendação de estudo para alunos que precisam de reforço (contexto educacional formal ou preparatório). Conversa com o aluno por chat de texto fazendo perguntas diagnósticas sobre um tema, identifica o que ele já entendeu e onde estão as lacunas, e recomenda material específico da base de conhecimento (apostila, capítulo, vídeo, trecho exato) para revisar. O produto NÃO ensina conteúdo diretamente — ele guia o aluno até o material certo.

**Core Value:** O aluno descobre exatamente onde estão suas lacunas e recebe uma recomendação de estudo **precisa e rastreável** — sem se sentir avaliado, e sim guiado.

### Constraints

- **Arquitetura**: IA generativa APENAS para conduzir a conversa diagnóstica (gerar perguntas, interpretar respostas, redigir resumo final). O matching lacuna→conteúdo é DETERMINÍSTICO (regras/tags) — garante recomendação sempre precisa e rastreável, sem alucinação.
- **Design**: tokens CSS definidos em `design-system/aprende-ai/MASTER.md`; nunca hardcode de cor; nunca vermelho; Trilha como único elemento de identidade visual forte.
- **Acessibilidade**: AA 4.5:1, navegável por teclado, mobile-first 360px sem scroll horizontal.
- **Escopo**: MVP local, sem auth, sem voz, single-user.

<!-- GSD:project-end -->

<!-- GSD:stack-start source:research/STACK.md -->

## Technology Stack

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| Next.js | 16.2.10 (App Router) | Full-stack React framework — UI + API routes in one app | Single deployable for both the chat frontend and the backend logic (diagnostic orchestration, matching engine, SQLite access) — no separate backend service to stand up for a Demo Day. App Router is the current stable, documented path (Pages Router is in maintenance mode). Turbopack is now the default bundler for both dev and build in v16, cutting iteration time. Ships as a single `npm run dev` process — matches "local-first, fast to build" constraint. [Confidence: HIGH — verified via nextjs.org/docs and github.com/vercel/next.js/releases] |
| React | 19.2 (bundled with Next 16) | UI rendering | Required by Next.js 16; no reason to pin separately. Server Components reduce client JS for the mostly-static parts (progress panel, recommendation cards), while the chat itself is a small, isolated Client Component. [Confidence: HIGH] |
| TypeScript | 5.7+ | Type safety across chat state, classification schema, and content table | The classification contract (subtopic + mastery level) and the content-table row shape are the two places where a typo becomes a silent wrong recommendation. A single `types.ts` shared between the Zod schema, the SQLite row mapper, and the React components removes an entire class of Demo Day bugs. [Confidence: HIGH — standard for any 2026 Next.js project] |
| @anthropic-ai/sdk | ^0.75 (latest; verify exact via `npm view @anthropic-ai/sdk version` at build time) | Direct TypeScript client for the Claude Messages API | This is the **only** AI integration needed. Use it directly from Next.js Route Handlers (server-side only — never expose the API key to the client). Includes `messages.parse()` with `output_config.format` for schema-guaranteed JSON, which is exactly the seam this product needs between "LLM conducts conversation" and "deterministic engine matches gaps." [Confidence: HIGH — verified against platform.claude.com/docs official structured-outputs page] |
| Claude Sonnet 5 (`claude-sonnet-5`) | current dateless pinned snapshot | LLM for diagnostic conversation (question generation, answer interpretation, final summary) | Anthropic's own guidance: "the best combination of speed and intelligence" — the right default for production workloads. For a 5-8 turn diagnostic chat, Sonnet 5 is fast enough to keep the "digitando" indicator brief, smart enough for nuanced open-answer interpretation, and has introductory pricing ($2/$10 per MTok through Aug 31 2026) making a Demo Day's worth of runs effectively free. Do not use Opus (overkill latency/cost for short Q&A) or Haiku (weaker at nuanced open-answer classification, better suited to categorization at scale, not the primary conversational voice). [Confidence: HIGH — verified against platform.claude.com/docs/en/about-claude/models/overview, July 2026] |
| Zod | ^3.24 (or 4.x if already adopted in your other Next.js projects — check compatibility with `zodOutputFormat` helper) | Runtime schema validation for LLM output + content table rows | Paired directly with `@anthropic-ai/sdk/helpers/zod`'s `zodOutputFormat()` — the officially supported way to get Claude to return grammar-constrained JSON matching an exact TS type. This is the mechanical guarantee that classification output (`{subtopico, nivel_dominio, confianca}`) is always well-formed before it ever touches the deterministic matching engine. [Confidence: HIGH — verified against official Anthropic structured-outputs docs] |
| better-sqlite3 | ^11.x | Local data store — content table + session state | Synchronous, zero-async-ceremony SQLite driver — ideal for a Route Handler that needs to run a fast, blocking query and return. Node's built-in `node:sqlite` (stable since Node 22/24) is a viable zero-dependency alternative, but `better-sqlite3` remains the community default for anything beyond a toy script, has broader tooling support (Drizzle, direct `.prepare()` ergonomics), and its API is unaffected by which Node LTS the demo machine happens to have. Either choice is defensible; recommend `better-sqlite3` for stability of tooling docs and the fact the team may already know it. [Confidence: MEDIUM — node:sqlite stabilization date verified via WebSearch only, not an Anthropic/official Node source; recommend confirming `node --version` on the actual demo machine supports it if going that route instead] |

### Supporting Libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| ai (Vercel AI SDK) | 7.x | Streaming chat UI primitives (`useChat`) if you want token-by-token streaming | **Optional.** Since the diagnostic flow needs `messages.parse()` for structured classification (not just free-text streaming), full token streaming adds complexity without much Demo Day payoff — a "digitando" indicator + a single request/response per turn is simpler to build and just as convincing live. Skip the AI SDK entirely unless you specifically want word-by-word streaming of the AI's question text; if you do, use `@ai-sdk/anthropic` + `ai/react`'s `useChat`, but keep the *classification* call as a separate, non-streamed `messages.parse()` request against `@anthropic-ai/sdk` directly — streaming and structured-output parsing don't currently mix in one call. [Confidence: MEDIUM] |
| Tailwind CSS | ^3.4 (or ^4.x — see note) | Styling, using the CSS variable tokens already defined in `design-system/aprende-ai/MASTER.md` | The design system already specifies CSS custom properties (`--bg`, `--accent`, `--dominado`, `--parcial`, spacing scale, shadows) rather than a component library's theme object — this maps directly onto Tailwind's `theme.extend` referencing `var(--token)`, or onto Tailwind v4's native CSS-first `@theme` config. Given the project is greenfield in July 2026, **default to Tailwind v4** (CSS-first config, no `tailwind.config.js` needed, faster builds) unless there's a reason to pin v3. Utility classes are the fastest way to hit exact px values (16px body, 18px AI questions, 44px touch targets) the design system mandates. [Confidence: MEDIUM — Tailwind v4 general availability status not independently re-verified in this pass; if v4 causes friction, v3.4 is a safe, well-documented fallback] |
| Lucide React | latest | Icon set | Design system explicitly mandates "Ícones SVG de um único set (Lucide/Heroicons)" and forbids emoji-as-icon. Lucide is the more actively maintained fork of Feather Icons and has a first-class React package (`lucide-react`). [Confidence: HIGH — directly satisfies an explicit MASTER.md requirement] |
| clsx or cva (class-variance-authority) | latest | Conditional className composition for component states (trilha ponto states, card revisado, button states) | The design system defines multiple explicit component states (pendente/ativo/dominado/parcial; padrão/revisado; padrão/hover/loading/disabled). `cva` in particular is well-suited to modeling these as typed variant props rather than ad hoc ternaries. [Confidence: MEDIUM] |
| Vitest | latest | Unit tests for the deterministic matching engine | The matching engine (gap → content table lookup, sorted by ascending difficulty) is pure, deterministic logic — exactly the kind of code that should have fast unit tests independent of any LLM call, both to prove determinism and to prevent regressions before the Demo Day run-through. [Confidence: MEDIUM — standard practice, not project-specific research] |

### Development Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| ESLint (Next.js's built-in config, `eslint-config-next`) | Linting | Ships with `create-next-app`; keep default config to avoid burning setup time on a demo project. |
| Prettier | Formatting | Optional but recommended given pt-BR copy will have Portuguese accented characters mixed with code — consistent formatting avoids noisy diffs. |
| tsx or Next's own dev server | Running one-off scripts (e.g. seeding the content table from a JSON/CSV source) | Use `tsx scripts/seed.ts` to populate `better-sqlite3` from a source-of-truth JSON file — keeps content authoring outside the UI (matches "Out of Scope: edição de conteúdo pelo aluno") while still being fast to iterate on before the demo. |

## Installation

# Core app

# AI integration

# Local data store

# Icons

# Conditional styling for component states

# Dev dependencies

# .env.local

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| Next.js App Router (single app, API routes) | Separate Vite/React frontend + Express/Fastify backend | Only if the team anticipates needing a genuinely separate deployable backend later (e.g. multi-tenant SaaS phase 2). For a single-user local Demo Day MVP, splitting adds two dev servers, two ports, and CORS config for zero benefit. |
| better-sqlite3 | `node:sqlite` (Node built-in) | If the demo machine's Node version is confirmed to support the stabilized built-in module and the team wants literally zero native-binary dependencies (no `node-gyp` risk on the presenter's laptop). This is a legitimate "reduce Demo Day risk" argument — native module compilation failing on an unfamiliar machine the morning of the demo is a real risk `better-sqlite3` carries and `node:sqlite` avoids entirely. Weigh this against the smaller ecosystem/tooling docs. |
| better-sqlite3 / SQLite file | Plain JSON files read into memory (`fs.readFileSync` + `JSON.parse`) | If the content table is small (a few dozen rows) and query needs are trivial filters (`disciplina === X && subtopico === Y`), a JSON file plus in-memory `Array.filter/sort` is *legitimately simpler* than standing up SQLite at all — no schema migrations, no native binary, pure JS. Given the described scope (single content table, deterministic filter+sort, no writes except "marcar como revisado" which could also just be client session state), **seriously consider this as the default for v1** rather than SQLite, and only reach for SQLite if session state (multiple diagnosed themes, revisado flags) needs to persist across server restarts during the demo. See "Stack Patterns by Variant" below. |
| Claude Sonnet 5 | Claude Haiku 4.5 | If cost/latency at scale becomes a concern (not a Demo Day concern) or if the classification step is split into its own call and you want the cheapest/fastest model purely for structured-output classification while keeping Sonnet 5 for the conversational question-generation call. A two-model split (Sonnet for conversation, Haiku for classification) is a legitimate later optimization, not a v1 requirement. |
| `messages.parse()` + `zodOutputFormat` | Manual prompt engineering ("respond only in JSON") + `JSON.parse` with try/catch | Never use this for v1 — structured outputs with grammar-constrained sampling exist specifically to eliminate this failure mode ("Claude added a preamble before the JSON," "Claude used single quotes"), which is exactly the class of live-demo-breaking bug to avoid. Only fall back to manual JSON prompting if a model without structured-output support is used, which none of the recommended models require. |
| Vercel AI SDK (`ai` / `useChat`) | None — build the chat loop directly against `@anthropic-ai/sdk` | Use the AI SDK if streaming token-by-token output for the AI's questions is a specific demo requirement (feels more "alive"). Otherwise, a plain `fetch('/api/diagnostico/turno')` per chat turn returning a complete JSON response is less code, easier to reason about, and equally convincing for a 5-8 question flow where each AI turn is one short paragraph, not a long generation. |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| Postgres/Supabase/any hosted DB | Adds network dependency, auth/connection-string setup, and a point of failure during a live demo (venue wifi, cold starts) for a single-user local MVP that explicitly has "base local" as a constraint. | SQLite file (or JSON, see above) — zero network, zero external account, works fully offline. |
| NextAuth / Clerk / any auth library | PROJECT.md explicitly lists auth as Out of Scope — "MVP single-user, sem valor para o Demo Day." Any time spent here is time not spent on the diagnostic flow or the Trilha component. | No auth. A single implicit session (e.g. a `session_id` generated on load, stored in memory/SQLite) covers the "reiniciar sessão" requirement without login. |
| Prompting Claude to "output only JSON" without structured outputs | This is the exact failure mode structured outputs were built to eliminate — occasional malformed JSON, markdown code fences around the JSON, or explanatory preambles that break `JSON.parse`. A single parse failure live on stage is the highest-visibility risk in this entire architecture. | `client.messages.parse()` with `output_config: { format: zodOutputFormat(Schema) }` — mathematically guaranteed schema conformance via constrained sampling, not prompt compliance. |
| Letting the LLM perform the gap→content matching | PROJECT.md is explicit and correct: this must be deterministic. An LLM asked to "recommend the right chapter" can hallucinate a reference that doesn't exist in the content table, which directly breaks the core value prop ("recomendação precisa e rastreável"). | A plain TypeScript function: filter content rows by `disciplina + subtopico` where mastery is `parcial`/`não_dominado`, sort by `nivel_dificuldade ASC`, return top N. No AI call in this function at all — it should be unit-testable with zero mocks. |
| Redux / Zustand / heavy client state management | Single-user, single-session, no complex cross-cutting state — React's built-in `useState`/`useReducer` at the page level (or one small Context for session-wide progress) is enough. Introducing a state library is unjustified ceremony for this scope. | React Server Components for static panel data + a single Client Component `useReducer` for the active chat/session state. |
| CSS-in-JS runtime libraries (styled-components, Emotion) | Design system is already expressed as CSS custom properties and utility-friendly tokens; a CSS-in-JS runtime adds bundle weight and a build step mismatch with Tailwind's static extraction, for no benefit here. | Tailwind CSS referencing the existing `:root` CSS variables from MASTER.md directly. |

## Stack Patterns by Variant

- Use a single `content.json` file loaded into memory at server start (or per-request with Node's module cache), matched with plain array `.filter().sort()`.
- Because this removes the SQLite dependency entirely — no native binary, no `.db` file to seed/reset before the demo, and the "deterministic engine separate from AI layer" boundary is even more obviously visible in code review (`lib/matching.ts` takes plain JS objects, zero I/O).
- Session state (diagnosed themes, revisado flags) can live in a `Map` in a server-side module singleton (survives across requests within the same running process — sufficient for a single continuous demo run) or in `sessionStorage`/React state if you want it to survive only within the browser tab.
- Use `better-sqlite3` with two tables: `conteudo` (seeded once from JSON, read-only at runtime) and `sessao_progresso` (written to as the student progresses).
- Because a crashed dev server mid-demo is recoverable (`npm run dev` again, state intact) rather than catastrophic (state lost, restart the whole diagnostic from question 1 in front of an audience).
- Add `ai` + `@ai-sdk/anthropic` + `useChat` for the conversational turns only.
- Keep the classification step (subtopic + mastery extraction) as a **separate**, non-streamed `@anthropic-ai/sdk` `messages.parse()` call, since structured-output parsing and token streaming are different API shapes today.

## Version Compatibility

| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| Next.js 16.2.x | React 19.2, Node.js 20+ | Next.js 16 raised the minimum Node version to 20 — confirm the demo machine meets this before the event. |
| @anthropic-ai/sdk (current) | Zod 3.24+ (for `zodOutputFormat` helper) | The `helpers/zod` subpath import requires a reasonably current Zod; if the project later adopts Zod 4, re-verify the helper still accepts v4 schemas (Zod 4 changed some internals) before relying on it for the live demo. |
| better-sqlite3 ^11.x | Node.js 20+ (prebuilt binaries) | Prebuilt binaries cover common Node/OS combos; if the demo machine has an unusual Node version or architecture, a native rebuild (`npm rebuild better-sqlite3`) may be needed — test this on the actual presentation hardware in advance, or choose the JSON-file variant to sidestep the risk entirely. |
| Tailwind CSS v4 | PostCSS-free by default (new engine) | If choosing v4, note the config model is CSS-first (`@theme` in globals.css) rather than `tailwind.config.js` — the design system's CSS variables map naturally onto this, but confirm current Tailwind v4 docs directly before writing config, as the migration from v3 patterns is non-trivial to get from training data alone. |

## Sources

- https://platform.claude.com/docs/en/about-claude/models/overview — verified current Claude model IDs, pricing, context windows (fetched directly, July 2026)
- https://platform.claude.com/docs/en/build-with-claude/structured-outputs — verified `messages.parse()` + `zodOutputFormat()` pattern, GA model support list (fetched directly)
- https://github.com/vercel/next.js/releases — verified latest stable Next.js version v16.2.10 (fetched directly)
- https://nextjs.org/docs/app/guides/upgrading/version-16 — Next.js 16 minimum Node version (20+), Turbopack default — WebSearch, MEDIUM-HIGH confidence (official domain, not independently refetched)
- https://ai-sdk.dev/docs/introduction — verified Vercel AI SDK is at major version 7, package structure (fetched directly)
- WebSearch: "node:sqlite built-in Node.js stable version vs better-sqlite3 2026" — node:sqlite stabilization claims are MEDIUM/LOW confidence (blog sources, not Node.js official release notes); recommend re-verifying against nodejs.org release notes before committing to node:sqlite over better-sqlite3
- `design-system/aprende-ai/MASTER.md` (project file) — source of truth for design tokens, informing Tailwind/Lucide/cva recommendations
- `.planning/PROJECT.md` (project file) — source of truth for scope constraints (no auth, local-first, deterministic matching requirement)

<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->

## Conventions

Conventions not yet established. Will populate as patterns emerge during development.
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->

## Architecture

Architecture not yet mapped. Follow existing patterns found in the codebase.
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->

## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->

## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:

- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->

<!-- GSD:profile-start -->

## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
