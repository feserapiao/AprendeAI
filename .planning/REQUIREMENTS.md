# Requirements: Aprende AI

**Defined:** 2026-07-02
**Core Value:** O aluno descobre exatamente onde estão suas lacunas e recebe uma recomendação de estudo precisa e rastreável — sem se sentir avaliado, e sim guiado.

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### Base de Conteúdo

- [ ] **CONT-01**: Tabela de conteúdo local com campos: disciplina, subtópico, tipo, título, referência exata, link, nível de dificuldade, tags — com dados seed de pelo menos 2 disciplinas
- [ ] **CONT-02**: Taxonomia fechada de subtópicos por disciplina (enum derivado da tabela de conteúdo), usada para validar toda classificação vinda da IA

### Chat de Diagnóstico

- [ ] **CHAT-01**: Aluno escolhe disciplina/tema no início do fluxo (botões ou dropdown)
- [ ] **CHAT-02**: IA conduz 5–8 perguntas diagnósticas (abertas ou múltipla escolha) sobre o tema escolhido
- [ ] **CHAT-03**: Cada resposta é classificada em subtópico + nível de domínio (dominado/parcial/não dominado) via chamada stateless com saída estruturada, validada contra a taxonomia fechada (CONT-02)
- [ ] **CHAT-04**: Interface de chat com bolhas, indicador de "digitando" e Trilha de progresso ("Pergunta 3 de 7")
- [ ] **CHAT-05**: Classificação acontece em background — nenhuma "nota" é exposta ao aluno durante a conversa
- [ ] **CHAT-06**: Ao final do diagnóstico, transição automática para a tela de resultado
- [ ] **CHAT-07**: Guardrail anti-ensino: se o aluno pedir explicação de conteúdo, a IA deflecte com acolhimento e segue o diagnóstico (nunca vira tutor)

### Motor de Recomendação + Resultado

- [ ] **REC-01**: Motor determinístico cruza subtópicos "parcial"/"não dominado" contra a tabela de conteúdo (mesma disciplina/subtópico, ordenado por nível de dificuldade crescente) — nenhuma chamada de LLM no caminho de decisão
- [ ] **REC-02**: Resumo final em linguagem natural via IA (o que o aluno entendeu bem, onde focar) — a lista de recomendações vem exclusivamente da regra determinística
- [ ] **REC-03**: Tela de resultado com cards por subtópico com lacuna, cada card mostrando material recomendado (tipo, título, referência exata, link) e botão "Marcar como revisado"
- [ ] **REC-04**: Card marcado como revisado permanece na tela com check + opacidade reduzida (não é removido)
- [ ] **REC-05**: Sem lacunas encontradas → mensagem de reforço positivo (nunca tela vazia)
- [ ] **REC-06**: Lacuna sem material correspondente na tabela → estado tratado com mensagem honesta (nunca card vazio ou erro)

### Painel de Progresso da Sessão

- [ ] **PROG-01**: Painel acessível a qualquer momento mostrando: temas já diagnosticados na sessão, subtópicos dominados vs. pendentes, materiais marcados como revisados
- [ ] **PROG-02**: Aluno pode iniciar novo diagnóstico em outra disciplina sem perder o histórico da sessão atual
- [ ] **PROG-03**: Aluno pode reiniciar a sessão (limpa tudo, gera novo session_id)
- [ ] **PROG-04**: Estado de sessão server-side identificado por session_id, sobrevivendo a refresh da página durante a sessão

### UX & Design System

- [ ] **UX-01**: Todos os tokens do design system (`design-system/aprende-ai/MASTER.md`) aplicados via CSS variables — nunca vermelho em nenhum estado
- [ ] **UX-02**: Trilha de pontos com 4 estados (pendente/ativo/dominado/parcial) e transição de cor; colapsa para contador textual abaixo de 400px
- [ ] **UX-03**: Tom de voz acolhedor em toda a copy (nunca "errado"/"erro"/"nota baixa"; preferir "isso ainda não ficou claro")
- [ ] **UX-04**: Contraste AA 4.5:1, foco de teclado visível em todos os interativos, mobile-first 360px sem scroll horizontal

### Demo Readiness

- [ ] **DEMO-01**: Modo demo offline/seeded — o fluxo completo (chat → resultado → painel) funciona sem depender da API ao vivo no Demo Day

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Extensões

- **EXT-01**: Exportar resumo do diagnóstico em PDF simples para levar a professor/tutor
- **EXT-02**: Indicador de confiança da classificação ("precisa confirmar" quando a IA tem dúvida)
- **EXT-03**: Modo "retomar diagnóstico" se o aluno fechar a aba no meio
- **EXT-04**: Tela de admin simples para adicionar/editar linhas da tabela de conteúdo

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| Autenticação/login | MVP single-user; sem valor para o Demo Day |
| Áudio ou voz | Mencionar como próximo passo no código, não implementar |
| Múltiplos usuários simultâneos / multi-tenant | Complexidade sem retorno no MVP |
| Edição de conteúdo pelo próprio aluno | Base de conhecimento é curada, não colaborativa |
| Gamificação (streaks, pontos, rankings) | Anti-feature: pressão competitiva contraria o tom "guiado, não avaliado" (pesquisa FEATURES.md) |
| IA explicando/ensinando conteúdo | Quebra o princípio arquitetural — o produto roteia para material, não ensina (CHAT-07 é o guardrail) |
| Psicometria adaptativa (IRT/ALEKS-style) | Complexidade de semanas; classificação por LLM com enum fechado é suficiente para o MVP |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| CONT-01 | Phase 1 | Pending |
| CONT-02 | Phase 1 | Pending |
| REC-01 | Phase 1 | Pending |
| REC-06 | Phase 1 | Pending |
| PROG-04 | Phase 1 | Pending |
| CHAT-01 | Phase 2 | Pending |
| CHAT-02 | Phase 2 | Pending |
| CHAT-03 | Phase 2 | Pending |
| CHAT-04 | Phase 2 | Pending |
| CHAT-05 | Phase 2 | Pending |
| CHAT-06 | Phase 2 | Pending |
| CHAT-07 | Phase 2 | Pending |
| REC-02 | Phase 3 | Pending |
| REC-03 | Phase 3 | Pending |
| REC-04 | Phase 3 | Pending |
| REC-05 | Phase 3 | Pending |
| PROG-01 | Phase 3 | Pending |
| PROG-02 | Phase 3 | Pending |
| PROG-03 | Phase 3 | Pending |
| UX-01 | Phase 4 | Pending |
| UX-02 | Phase 4 | Pending |
| UX-03 | Phase 4 | Pending |
| UX-04 | Phase 4 | Pending |
| DEMO-01 | Phase 5 | Pending |

**Coverage:**
- v1 requirements: 24 total (corrected from earlier "22 total" — actual REQ-ID count in this document is 24: CONT x2, CHAT x7, REC x6, PROG x4, UX x4, DEMO x1)
- Mapped to phases: 24
- Unmapped: 0 ✓

---
*Requirements defined: 2026-07-02*
*Last updated: 2026-07-02 after roadmap creation*
