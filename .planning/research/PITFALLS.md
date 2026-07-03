# Pitfalls Research

**Domain:** LLM-driven diagnostic/tutoring chat (conversational assessment + deterministic recommendation engine)
**Researched:** 2026-07-02
**Confidence:** MEDIUM-HIGH (multi-turn LLM reliability and structured-output findings are backed by recent benchmarks/papers; demo-day API failure pattern is backed by multiple independent accounts; session-state and chat-UX findings are backed by official framework docs and UX research)

## Critical Pitfalls

### Pitfall 1: Classification Drift Across the 5-8 Question Diagnostic

**What goes wrong:**
The LLM classifies subtopic mastery inconsistently as the conversation progresses. The same answer quality gets labeled "parcial" early in the conversation and "dominado" later (or vice versa), because the model's internal notion of the rubric drifts as context accumulates. By question 6-7, accuracy on structured judgments can degrade significantly compared to question 1-2 — recent benchmarks show LLMs losing 15-27 percentage points of accuracy specifically in multi-turn settings compared to single-turn, even with identical underlying task difficulty ([LLMs Get Lost In Multi-Turn Conversation](https://arxiv.org/pdf/2505.06120)). Multi-turn LLM judges also show poor self-agreement — asking the same model to classify the same answer twice can yield different labels ([Rating Roulette: Self-Inconsistency in LLM-As-A-Judge](https://arxiv.org/pdf/2510.27106)).

**Why it happens:**
Every new turn appends to the context window; the classification instructions from the system prompt get diluted or "pushed out" of the most-attended part of context as the transcript grows. Additionally, if classification is done in a single call at the end (all 5-8 Q&A pairs at once) rather than per-turn, the model has to hold a consistent rubric across all of them simultaneously, which increases the chance of applying different implicit thresholds to similar-quality answers depending on position in the transcript.

**How to avoid:**
- Classify each answer **immediately after it's given**, as an isolated structured-output call that receives only: the question, the canonical subtopic/rubric criteria, and the student's answer — NOT the full conversation history. This turns classification into a stateless, single-turn task (avoids the multi-turn degradation curve entirely) and makes each classification independently reproducible/testable.
- Use temperature 0 (or near-0) for classification calls specifically (conversational question-generation can use higher temperature, but grading must not).
- Define the 3-state rubric (dominado/parcial/não dominado) with concrete, example-anchored criteria in the prompt — not abstract descriptions. Few-shot examples for borderline cases reduce variance.
- Keep the conversational LLM (asks questions, writes the natural-language summary) and the classification LLM (assigns dominado/parcial/não dominado) as separate calls with separate, narrow prompts — do not ask one call to do both conversation and grading simultaneously.
- Log every classification decision with the exact inputs that produced it, so drift is debuggable after the fact.

**Warning signs:**
- Manually re-running the same answer through classification twice yields different labels.
- Classification for question 1 and question 6 "feels" like it uses a different bar when spot-checked by a human.
- The recommendation engine output changes if you shuffle the order of the same 5-8 answers.

**Phase to address:**
Diagnostic Chat phase (core conversation + classification pipeline) — this must be architected correctly from the first implementation, not retrofitted. Should be explicitly covered by the phase's test/verification plan (e.g., a fixed set of sample answers with expected labels, re-run to check consistency).

---

### Pitfall 2: Structured-Output Failures Silently Corrupt the Recommendation Pipeline

**What goes wrong:**
The classification call (subtopic + dominado/parcial/não dominado) is a structured-output/JSON-schema call feeding directly into the deterministic matching engine. When the LLM returns malformed JSON, an enum value outside the allowed set, a refusal, a truncated response, or a subtly wrong field name, and there's no validation layer, the deterministic engine either crashes, silently drops the subtopic from matching, or (worse) matches against the wrong content. Providers report 99%+ but not 100% schema compliance even with native structured-output modes, and edge cases (refusals, truncation, empty arrays) are explicitly called out as things that "will bite you in production" ([OpenAI Structured Outputs Guide](https://developers.openai.com/api/docs/guides/structured-outputs); [Agenta structured outputs guide](https://agenta.ai/blog/the-guide-to-structured-outputs-and-function-calling-with-llms)). Anthropic's tool-use based structured output has additional gotchas: unsupported JSON Schema validation keywords get silently stripped rather than erroring, which can produce schemas that validate more loosely than intended ([vercel/ai#13355](https://github.com/vercel/ai/issues/13355)).

**Why it happens:**
Teams trust the "structured output" guarantee from the provider and skip runtime validation, assuming schema-constrained generation means the output is always usable. In practice the schema enforcement is provider-side generation-time behavior, not a guarantee against edge cases like content refusal, timeout mid-stream, or model choosing an unexpected-but-schema-valid value (e.g., classifying a subtopic that doesn't exist in the content table because the model invented or mis-copied a subtopic name).

**How to avoid:**
- Validate every classification response against a strict schema (Zod/Pydantic-equivalent) at the application layer, even when using the provider's native structured-output/JSON mode. Never pass LLM output directly into the deterministic matcher without validation.
- Constrain subtopic values to a closed enum derived directly from the content table's actual subtopic list (not free text) — this is the single highest-leverage fix, since it makes "recommendation traceable to content table" (a stated constraint) structurally guaranteed rather than hopeful.
- Define explicit fallback behavior for validation failure: retry once with a stricter/repair prompt, then fall back to a safe default (e.g., mark as "parcial" — never silently drop the subtopic and never silently mark as "dominado", since failing open on mastery would hide a real gap from the student).
- Add a timeout + malformed-response test to whatever verifies the diagnostic pipeline before demo day.

**Warning signs:**
- Recommendation cards missing for a subtopic the student clearly struggled with, with no visible error.
- Content-matching queries in logs referencing a subtopic string that doesn't exist in the content table.
- Any place in the code where LLM JSON output is used with a non-null assertion or without a parse/validate step.

**Phase to address:**
Diagnostic Chat phase (classification call) and Recommendation Engine phase (consuming validated classification). Recommendation Engine phase should explicitly define "what happens when classification input is invalid" as part of its edge-case handling.

---

### Pitfall 3: Live LLM API Dependency Kills the Demo Day Presentation

**What goes wrong:**
The entire product depends on live calls to an LLM API during a synchronous, time-boxed, high-visibility presentation. Major LLM providers experience partial or full outages multiple times per month (OpenAI alone reported 9 outages in one quarter in 2024), and there are multiple documented cases of startups' demos being ruined on stage in front of investors specifically because the LLM API returned errors or timed out at the worst possible moment ([ChatGPT Disaster tracker](https://chatgptdisaster.com/api-reliability-crisis.html); [Your AI Agent Works in Demo. It Dies in Production](https://medium.com/@georgethomasm_89397/your-ai-agent-works-in-demo-it-dies-in-production-heres-why-766055089346)). Rate limits, network flakiness on venue wifi, and even a single slow response (10+ seconds of dead air on stage) are equally damaging as a hard outage.

**Why it happens:**
Teams test happy-path locally on reliable connections and never rehearse the failure path. There's no fallback because building one feels like "wasted work" that won't be needed if the API just works — until the one time it doesn't, which is disproportionately likely to be the one time it matters most (high-traffic conference wifi, provider incident correlated with a product launch day, etc.).

**How to avoid:**
- Build a **pre-seeded deterministic demo path**: a canned but realistic conversation (fixed questions + fixed classification outcomes) that can run entirely offline/without live API calls, indistinguishable from the live experience visually. This should be a selectable mode, not a separate code path that could drift from production code.
- Add retry-with-backoff and a visible, on-brand fallback message (never a raw error/stack trace) for any live-mode API failure — consistent with the product's non-punitive tone (e.g., "Ainda estou pensando nisso, um instante..." with a retry rather than "Erro 500").
- Rehearse the demo on the actual venue network if possible, or assume worst-case latency and test the typing-indicator/timeout UX under artificially throttled/failing network conditions before Demo Day.
- Cache/pre-generate the LLM-authored final summary for the seeded demo path so the "wow moment" (Painel de Progresso) never depends on a live call at the exact moment it's shown to the audience.

**Warning signs:**
- No tested path through the app that doesn't require a live, successful LLM call.
- Demo rehearsals only happen on fast, stable office/home wifi.
- Error states in the chat show generic browser/framework error text instead of in-tone messaging.

**Phase to address:**
Should be an explicit deliverable of the final pre-Demo-Day phase (or a dedicated "Demo Readiness" phase/task), but the seeded-content capability should be designed into the Recommendation Engine and Diagnostic Chat phases from the start (e.g., content table and session state should support "replay" of a fixed scripted session) rather than bolted on afterward.

---

### Pitfall 4: Deterministic Matching Engine Has No Defined Behavior for Empty/Missing Content

**What goes wrong:**
The matching engine assumes every "parcial"/"não dominado" subtopic will find at least one row in the content table. In a curated MVP content base, this assumption breaks constantly: a subtopic gets classified but no content was tagged for it, the discipline/subtopic combination doesn't exist yet, or the content table is simply incomplete for the demo's chosen topic. This is a classic cold-start/sparse-catalog problem — with a small, manually curated content table (explicit MVP constraint: no self-service content editing yet), item coverage gaps are the norm, not the exception, especially early on ([Cold Start Problem in Recommendation Systems](https://apxml.com/courses/building-ml-recommendation-system/chapter-1-foundations-of-recommendation-systems/the-cold-start-problem)). Without a defined fallback, the result is a broken or blank recommendation card, which directly undermines the "core value" promise of a precise, traceable recommendation.

**Why it happens:**
Development and testing happen against a hand-picked topic where the team made sure content exists for every subtopic, so the empty-match case never surfaces until someone picks a different topic (which is exactly what could happen live on Demo Day if the audience/judges choose the topic, or if the diagnostic surfaces a subtopic the content curator forgot to tag).

**How to avoid:**
- Explicitly define and implement a "no content found" state as a first-class UI state, not an error: a message consistent with the product's encouraging tone (e.g., acknowledging the gap was found but material for it isn't available yet) rather than a blank/broken card.
- Constrain the MVP demo scope to disciplines/topics where content-table coverage has been verified complete for every possible subtopic the diagnostic can classify — this is a content/data task, not just a code task, and should be tracked as a checklist before Demo Day.
- Consider a coarser fallback tier in the matching logic: if no content matches at the exact subtopic level, fall back to the parent topic/discipline level content rather than showing nothing (only if this doesn't violate the "precise and traceable" constraint — otherwise, prefer the honest "not available yet" state over a loose/misleading match).
- Write an automated check (or seed-data validation script) that, for the actual demo content table, confirms every subtopic reachable by the diagnostic has at least one matching content row.

**Warning signs:**
- No test or manual walkthrough has exercised a topic with intentionally sparse content.
- The recommendation card component has no explicit empty state in its design/implementation.
- Content table population and diagnostic subtopic taxonomy are maintained independently without a reconciliation step.

**Phase to address:**
Recommendation Engine + Results Screen phase — the empty-match case must be a named acceptance criterion, not an afterthought. Content-table coverage verification belongs in the Demo Readiness checklist.

---

### Pitfall 5: In-Memory Session State Doesn't Survive What It Needs To

**What goes wrong:**
The project's own stated future consideration ("modo retomar diagnóstico... estado em memória da sessão, não localStorage") signals an assumption that in-memory session state is a viable, simple mechanism. For the MVP itself (Painel de Progresso tracking multiple diagnosed topics within one session, without losing history), if session state lives only in server memory (e.g., a module-level variable or in-process cache) rather than a database/persistent store, it will be silently wiped by routine events that have nothing to do with user action: a dev-server hot reload, a serverless function cold start/region change, or a simple page refresh. This is a well-documented failure mode specifically in Next.js/serverless deployments — "in-memory storage of session data is not possible in Next.js serverless environments" because functions don't persist memory between invocations ([Next.js server actions and stateless sessions](https://leapcell.io/blog/nextjs-guide-server-actions-stateless-sessions)).

**Why it happens:**
"In-memory" sounds simpler and faster to build than wiring up persistence, and it works perfectly in local dev with a single long-running process — masking the fact that it silently breaks the moment the app runs anywhere with multiple processes, serverless cold starts, or even Next.js dev-mode hot-reloading (which is known to reset in-memory module state; [Next.js memory/restart issues](https://github.com/vercel/next.js/issues/46756)).

**How to avoid:**
- Persist session state (diagnostic history, classified subtopics, reviewed materials, session_id) in a real database or at minimum a durable store (SQLite file, Redis, etc.) keyed by session_id — even for a single-user local MVP. Do not rely on server process memory as the source of truth for anything that needs to survive a page refresh or a dev-server restart during the actual demo.
- Keep the session_id itself in a cookie or the URL so a refreshed page can rehydrate from the persisted store, satisfying "Painel de Progresso... permite novo diagnóstico sem perder histórico" reliably.
- If genuinely deferring "retomar diagnóstico após fechar aba" to post-MVP, that's fine — but "don't lose session on a page refresh during the demo" is an MVP requirement in practice, and that requires persistence, not just in-memory state.
- Test explicitly: diagnose a topic, refresh the page, confirm the Painel de Progresso still shows the completed topic before considering this phase done.

**Warning signs:**
- Session data structure lives in a plain in-process variable, singleton, or non-persisted React context with no backing store.
- A page refresh during local dev testing loses previously diagnosed topics.
- No session_id is visible in cookies/URL/localStorage that could be used to rehydrate state.

**Phase to address:**
Should be settled during the Stack/Architecture decision (data layer) and verified explicitly in the Painel de Progresso phase's acceptance criteria.

---

### Pitfall 6: Scope Creep from "Guiding to Content" into "Teaching the Content"

**What goes wrong:**
Because the underlying LLM is fully capable of explaining the subject matter directly, there is constant gravitational pull — from the model's own default behavior, from well-meaning prompt iterations ("just give a hint"), and from user requests during testing/demo Q&A ("can you also explain this to me?") — toward the assistant answering questions and teaching content directly in the chat. This directly contradicts the stated architecture constraint ("o produto NÃO ensina conteúdo diretamente") and, if it creeps in, undermines the entire recommendation-engine value proposition: if the chat already taught the answer, the "go review this material" recommendation becomes redundant and the deterministic-matching design gets bypassed in spirit even if not in code.

**Why it happens:**
LLMs are trained to be maximally helpful by default; a student expressing confusion mid-diagnostic ("não entendi, pode explicar?") triggers the model's instinct to explain rather than redirect. Without an explicit system-prompt guardrail and a test for this exact scenario, this failure mode will surface the first time a real (or demo-audience) student asks a clarifying question instead of just answering the diagnostic question.

**How to avoid:**
- System prompt for the conversational LLM must explicitly forbid explaining/teaching content and must define what to do instead when the student asks for an explanation mid-diagnostic (e.g., acknowledge warmly, note it'll be part of the recommended material, move to the next question or rephrase — never answer the content question).
- Treat "student asks the AI to explain/teach" as an explicit test case in the diagnostic-conversation phase, not just "student answers the question" and "student says I don't know."
- Keep this constraint visible in code/prompt comments so future prompt-tuning iterations (which tend to make the assistant "more helpful") don't quietly erode it.

**Warning signs:**
- Chat transcripts during testing show the assistant giving explanations, examples, or corrections of misconceptions rather than just asking/classifying.
- The system prompt has no explicit negative instruction against teaching.
- Demo rehearsal Q&A reveals the assistant answers "how do I do X" style questions directly.

**Phase to address:**
Diagnostic Chat phase — this is a prompt-engineering and conversation-design concern that must be in the initial system prompt design, with a dedicated test case, not discovered late.

---

### Pitfall 7: Token Cost/Latency Growth from Resending Full History Every Turn

**What goes wrong:**
A naive chat implementation resends the entire conversation transcript (all prior Q&A turns) with every new API call to keep context. Across a 5-8 question diagnostic this is a modest concern in isolation, but combined with: (a) the separate classification call per turn (Pitfall 1's fix) potentially also carrying unnecessary history, (b) the final natural-language summary call needing the full transcript, and (c) any demo-day retries, token usage and per-turn latency creep upward as the conversation progresses. Industry data shows cumulative token consumption in naive chat-history designs grows roughly quadratically (O(n²)) with turn count, and by turn 30 a "try that again" message can cost tens of thousands of tokens of pure context overhead ([What I Learned About Wasting LLM Tokens](https://medium.com/@leotonezi/what-i-learned-about-wasting-llm-tokens-bb4f2e332ba4)). For an 8-question diagnostic this won't bankrupt anyone, but it does directly increase latency per turn late in the conversation — which matters for demo-day pacing and the typing-indicator UX budget.

**Why it happens:**
It's the simplest thing to implement — append each turn to an array, send the whole array. Nobody optimizes this until either the cost bill or the latency becomes visibly bad, and an 8-turn MVP conversation is short enough that the problem is easy to dismiss as "not our scale."

**How to avoid:**
- Keep the conversational (question-generation) call's context to what's actually needed for coherent question flow — likely the running list of subtopics covered and remaining, not verbatim full transcript of every prior answer.
- Keep the classification call fully stateless (per Pitfall 1's fix) — this alone eliminates most of the quadratic growth, since classification is the call made once per turn and doesn't need history at all.
- Reserve the full transcript only for the single, one-time final summary generation at the end of the diagnostic (not repeated every turn).
- Since this is an 8-question MVP (not a long-running agent), don't over-engineer summarization/compaction — just avoid the naive "send everything, every call, for every purpose" pattern. This is a "keep it lean by design" fix, not an infrastructure investment.

**Warning signs:**
- Per-turn latency visibly increases as the diagnostic progresses (question 7 noticeably slower than question 1).
- The same full transcript array is passed to both the question-generation call and the classification call.
- Token usage logs (if watched) show growth disproportionate to the fixed 5-8 question scope.

**Phase to address:**
Diagnostic Chat phase — architectural decision made at the same time as the classification-call design (Pitfall 1), since the fix for both is the same: keep classification stateless and scope conversational context intentionally.

---

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|-----------------|------------------|
| Single LLM call does both conversation AND classification | Fewer API calls, simpler code | Classification drift (Pitfall 1), harder to test/verify independently | Never for this project — classification accuracy is core to the value prop |
| In-memory-only session state | Fast to build, no DB setup | Silent data loss on refresh/restart (Pitfall 5) | Never, even for MVP — persistence cost is low (SQLite/simple DB) relative to demo-failure risk |
| No JSON schema validation on classification output ("the provider guarantees it") | Less code to write | Silent corruption feeding the recommendation engine (Pitfall 2) | Never — validation is cheap and this feeds a "must be traceable/precise" core promise |
| Hardcoded single demo topic with guaranteed content coverage, no fallback for other topics | Works for the rehearsed script | Breaks if judges/audience pick a different topic live (Pitfall 4) | Acceptable ONLY if paired with an explicit "seeded/offline mode" the presenter controls, not left to chance |
| Resending full transcript to every LLM call | Simplest to implement | Growing latency/cost per turn (Pitfall 7) | Acceptable for MVP's fixed 8-question scope IF classification calls are still kept stateless; not acceptable to extend this pattern if conversation length grows later |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|-----------------|-------------------|
| OpenAI/Anthropic structured output (classification) | Trusting schema-constrained generation as a complete guarantee, skipping app-level validation | Validate every response with Zod/Pydantic-equivalent before it reaches the deterministic matcher; treat subtopic as closed enum from content table |
| Anthropic tool-use for structured output | Passing raw JSON Schema with unsupported validation keywords, which get silently stripped rather than erroring ([vercel/ai#13355](https://github.com/vercel/ai/issues/13355)) | Use provider-recommended schema subset; add client-side validation as the real enforcement layer |
| LLM provider outage during Demo Day | No fallback, assuming provider uptime | Seeded/offline demo mode + retry-with-backoff + on-brand error messaging |
| Next.js dev server / serverless deploy for session state | Storing session in module-level in-memory variable | Persist to SQLite/DB/Redis keyed by session_id; keep session_id in cookie/URL |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|-----------------|
| Full transcript resent on every call (conversation + classification + summary) | Per-turn latency creeps up across the 5-8 question flow | Keep classification calls stateless; scope conversational context intentionally | Noticeable by question 6-8 even at MVP scale; would be severe if conversation length or multi-topic sessions grow post-MVP |
| No streaming on question-generation responses | Full question appears all at once after a multi-second silent wait, feels broken/slow | Stream tokens; keep a typing indicator active from send until first token; typing indicator/status text like "pensando..." reduces perceived latency even without streaming ([Redis: Improve LLM UX](https://redis.io/blog/how-to-improve-llm-ux-speed-latency-and-caching/)) | Any response over ~1-2 seconds without visible feedback |
| Classification call blocking the chat UI (student waits for grading before seeing next question) | Visible extra latency per turn beyond just generating the next question | Run classification asynchronously in the background after the next question is already shown (consistent with the "classification happens in background, no mid-conversation grades" constraint) | Every turn, if implemented synchronously in the critical path |

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Trusting LLM-classified subtopic string as a raw value passed into DB queries for content matching | If subtopic isn't constrained to a closed enum, malformed or unexpected strings reach query logic | Constrain subtopic to an enum validated against the actual content table; never interpolate raw LLM text into queries |
| Exposing raw provider error messages/stack traces in the chat UI on API failure | Breaks tone consistency (looks like "erro"), may leak implementation details | Catch and map all API failures to a single, on-brand fallback message |
| No rate limiting on session creation (even single-user MVP, if exposed on a public URL for Demo Day) | Repeated diagnostic sessions could spike LLM API costs unexpectedly during/after the demo | Basic rate limiting or session cap if the app is reachable outside the presenter's control during Demo Day |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-------------------|
| No typing indicator during LLM question-generation latency | Silence reads as broken/frozen, especially over 1-2 seconds | Typing indicator + streamed tokens; users tolerate a short perceived delay better than dead silence or an instant unnatural response ([UX research on typing indicators](https://medium.com/@vasanthancomrads/llm-latency-optimization-techniques-a-practical-guide-for-beginners-968c2017e0b2)) |
| Showing any numeric score, percentage, or grade-like indicator mid-conversation | Directly violates the "must not feel evaluated" constraint and the never-red/never-"erro" tone rule | Classification stays entirely server-side/invisible until the final results screen; chat UI never renders mastery state per-answer |
| Generic/blank error state when content matching finds nothing | Breaks the "precise and traceable" trust promise at the exact moment value should be delivered | Explicit, warmly-worded "no content yet for this" state (Pitfall 4) |
| Progress trail ("Pergunta 3 de 7") implemented as a static count with no visual state change | Misses the product's signature "Trilha" identity element and reduces perceived progress feedback | Tie progress trail directly to per-subtopic classification state as it resolves (pendente/ativo/dominado/parcial), per design system |

## "Looks Done But Isn't" Checklist

- [ ] **Classification pipeline:** Often "works" only for the happy-path topic tested during development — verify a second, less-rehearsed topic produces sane classifications and doesn't crash on an unexpected subtopic.
- [ ] **Recommendation cards:** Often missing an explicit empty state — verify what renders when a classified gap has zero matching content rows.
- [ ] **Session persistence:** Often "works" in the current browser tab during a dev session but relies on in-memory state — verify a hard page refresh mid-diagnostic and after diagnostic completion still shows correct Painel de Progresso data.
- [ ] **Demo mode:** Often assumed unnecessary until the day of — verify there is a tested, rehearsed path that works with zero live API dependency.
- [ ] **Tone compliance:** Often verified only for the "happy path" (student does well) — verify the "não dominado" / worst-case path never surfaces red, "erro", or punitive language anywhere, including error/fallback messages, not just the designed happy-path copy.
- [ ] **Structured output validation:** Often assumed covered by "the provider guarantees JSON" — verify there is an actual schema-validation step in code with a defined fallback for invalid output.
- [ ] **Teaching-mode guardrail:** Often untested — verify the assistant's behavior when a student explicitly asks it to explain/teach mid-diagnostic, not just when they answer normally.

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|-----------------|------------------|
| Classification drift discovered late | MEDIUM | Split conversation+classification into separate stateless calls (Pitfall 1 fix); re-run existing test transcripts to confirm stabilized labels |
| Structured-output corruption reaching recommendation engine | LOW-MEDIUM | Add validation layer + closed enum constraint; add a "content-table subtopic" reconciliation check as a startup/CI check |
| Session state loss discovered right before Demo Day | LOW-MEDIUM | Swap in-memory store for SQLite/simple persisted store keyed by session_id; low-risk since MVP scope is single-user/local |
| No demo-day fallback discovered late | LOW | Build a scripted/seeded conversation JSON that bypasses live API calls entirely; wire a toggle/URL flag to activate it |
| Empty content-match discovered during rehearsal | LOW | Either add content rows for the missing subtopic or add the generic "not available yet" empty state — both are same-day fixes if flagged early |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|-------------------|----------------|
| Classification drift across questions | Diagnostic Chat phase | Re-run a fixed set of sample answers through classification multiple times; confirm identical labels; confirm labels don't shift based on transcript position |
| Structured-output failures corrupting recommendations | Diagnostic Chat phase (classification call) + Recommendation Engine phase (consumption) | Inject malformed/out-of-enum classification output in a test; confirm validation catches it and defined fallback triggers, not a crash or silent drop |
| Live API dependency breaks Demo Day | Demo Readiness phase (or final pre-demo phase) | Full walkthrough of the diagnostic + results flow with network/API access disabled, using seeded/offline mode |
| Deterministic engine has no empty-match behavior | Recommendation Engine + Results Screen phase | Diagnose a topic with intentionally sparse/no content coverage; confirm a defined, on-brand empty state renders |
| In-memory session state loss | Architecture/Stack decision + Painel de Progresso phase | Diagnose a topic, hard-refresh the page, confirm Painel de Progresso still reflects prior history |
| Scope creep into teaching mode | Diagnostic Chat phase | Explicit test case: student asks the assistant to explain/teach mid-diagnostic; confirm it redirects rather than teaches |
| Token/latency growth from full-history resends | Diagnostic Chat phase | Confirm classification calls are stateless (no full transcript); measure latency at question 1 vs question 7-8 for parity |

## Sources

- [LLMs Get Lost In Multi-Turn Conversation (arXiv)](https://arxiv.org/pdf/2505.06120) — multi-turn accuracy degradation benchmark
- [LLMs Lose 39% Accuracy in Multi-Turn Conversations (ICLR summary)](https://beam.ai/agentic-insights/iclr-2026-llms-lose-accuracy-in-multi-turn-conversations)
- [Rating Roulette: Self-Inconsistency in LLM-As-A-Judge Frameworks (arXiv)](https://arxiv.org/pdf/2510.27106) — LLM grading self-agreement issues
- [Towards Reliable LLM Grading Through Self-Consistency and Selective Human Review (MDPI)](https://www.mdpi.com/2504-4990/8/3/74)
- [OpenAI Structured Outputs Guide](https://developers.openai.com/api/docs/guides/structured-outputs)
- [The guide to structured outputs and function calling with LLMs (Agenta)](https://agenta.ai/blog/the-guide-to-structured-outputs-and-function-calling-with-llms)
- [@ai-sdk/anthropic schema validation issue (GitHub)](https://github.com/vercel/ai/issues/13355)
- [ChatGPT API Reliability Crisis tracker](https://chatgptdisaster.com/api-reliability-crisis.html) — documented demo-day outage incidents
- [Your AI Agent Works in Demo. It Dies in Production. (Medium)](https://medium.com/@georgethomasm_89397/your-ai-agent-works-in-demo-it-dies-in-production-heres-why-766055089346)
- [Graceful Degradation for AI Agents 2026 Guide](https://www.buildmvpfast.com/blog/graceful-degradation-ai-agents-fallback-model-unavailable-2026)
- [How to Improve LLM UX: Speed, Latency & Caching (Redis)](https://redis.io/blog/how-to-improve-llm-ux-speed-latency-and-caching/) — typing indicators, streaming perceived latency
- [What I Learned About Wasting LLM Tokens (Medium)](https://medium.com/@leotonezi/what-i-learned-about-wasting-llm-tokens-bb4f2e332ba4) — quadratic token growth from full-history resends
- [The Cold-Start Problem in Recommendation Systems (apxml)](https://apxml.com/courses/building-ml-recommendation-system/chapter-1-foundations-of-recommendation-systems/the-cold-start-problem)
- [Next.js Guide: Server Actions and Stateless Session Management (Leapcell)](https://leapcell.io/blog/nextjs-guide-server-actions-stateless-sessions) — in-memory state not viable in serverless
- [Next.js server memory/restart issue reports (GitHub)](https://github.com/vercel/next.js/issues/46756)
- [Frontiers: The human touch in AI — self-determination theory in language learning](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2025.1568239/full) — punitive vs. encouraging feedback tone research
- Project context: `C:\Users\felipe.serapiao\AprendeAI\.planning\PROJECT.md` (explicit constraints: background classification, never-red tone, deterministic traceable matching, in-memory-only future consideration for resume-session)

---
*Pitfalls research for: LLM-driven diagnostic/tutoring chat with deterministic recommendation engine*
*Researched: 2026-07-02*
