# Aprende AI

## What This Is

Agente de diagnóstico e recomendação de estudo para alunos que precisam de reforço (contexto educacional formal ou preparatório). Conversa com o aluno por chat de texto fazendo perguntas diagnósticas sobre um tema, identifica o que ele já entendeu e onde estão as lacunas, e recomenda material específico da base de conhecimento (apostila, capítulo, vídeo, trecho exato) para revisar. O produto NÃO ensina conteúdo diretamente — ele guia o aluno até o material certo.

## Core Value

O aluno descobre exatamente onde estão suas lacunas e recebe uma recomendação de estudo **precisa e rastreável** — sem se sentir avaliado, e sim guiado.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Chat de Diagnóstico: aluno escolhe tema/disciplina, IA conduz 5–8 perguntas (abertas ou múltipla escolha), cada resposta é classificada em subtópico + nível de domínio (dominado/parcial/não dominado), com bolhas de chat, indicador de "digitando" e trilha de progresso ("Pergunta 3 de 7")
- [ ] Motor de Recomendação + Tela de Resultado: cruzamento determinístico de subtópicos "parcial"/"não dominado" contra a tabela de conteúdo (mesma disciplina/subtópico, ordenado por nível de dificuldade crescente); resumo em linguagem natural via IA; cards por subtópico com material recomendado e botão "Marcar como revisado"; mensagem de reforço positivo quando não há lacunas
- [ ] Painel de Progresso da Sessão: temas já diagnosticados, subtópicos dominados vs. pendentes, materiais revisados; permite novo diagnóstico em outra disciplina sem perder o histórico da sessão; reiniciar sessão (novo session_id)

### Out of Scope

- Autenticação/login — MVP single-user, sem valor para o Demo Day
- Áudio ou voz — mencionar apenas como próximo passo no código, não implementar
- Múltiplos usuários simultâneos / multi-tenant — complexidade sem retorno no MVP
- Edição de conteúdo pelo próprio aluno — a base de conhecimento é curada, não colaborativa

### Considerado para depois (não trava a arquitetura, mas não é v1)

- Exportar resumo do diagnóstico em PDF para levar a um professor/tutor
- Indicador de confiança da classificação ("precisa confirmar" quando a IA tem dúvida)
- Modo "retomar diagnóstico" se o aluno fechar a aba (estado em memória da sessão, não localStorage)
- Tela de admin simples para popular/editar a tabela de conteúdo sem mexer no banco

## Context

- Projeto para **Demo Day** — o Painel de Progresso é a prova de valor visual (evolução do aluno em uma única sessão).
- **Design system já definido e persistido** em `design-system/aprende-ai/MASTER.md` — é a fonte de verdade de UI. Resumo: interface calma e quieta (não parece prova nem dashboard); tokens `--bg #F7F8FA`, `--surface #FFFFFF`, `--text-primary #1F2937`, `--text-secondary #5B6472`, `--accent #2C6E63`, `--dominado #4C7A5D`, `--parcial #C98A3E`; **nunca vermelho em nenhum estado**; Inter como família única (16px corpo, 18px perguntas da IA, referências em mono/tabular); elemento de assinatura "Trilha" (pontos horizontais com estados pendente/ativo/dominado/parcial, transição de cor); mobile-first 360px; contraste AA 4.5:1; foco de teclado visível.
- **Tom de voz da IA:** encorajador, nunca condescendente; nunca "errado"/"erro"/"nota baixa" — preferir "isso ainda não ficou claro"; frases curtas, sem jargão pedagógico.
- Stack não definido — base local, decisão aberta para a fase de research.

## Constraints

- **Arquitetura**: IA generativa APENAS para conduzir a conversa diagnóstica (gerar perguntas, interpretar respostas, redigir resumo final). O matching lacuna→conteúdo é DETERMINÍSTICO (regras/tags) — garante recomendação sempre precisa e rastreável, sem alucinação.
- **Design**: tokens CSS definidos em `design-system/aprende-ai/MASTER.md`; nunca hardcode de cor; nunca vermelho; Trilha como único elemento de identidade visual forte.
- **Acessibilidade**: AA 4.5:1, navegável por teclado, mobile-first 360px sem scroll horizontal.
- **Escopo**: MVP local, sem auth, sem voz, single-user.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| IA generativa só na conversa; matching determinístico por regras/tags | Recomendação precisa e rastreável, sem alucinação do modelo | — Pending |
| Design system definido antes do código (MASTER.md) | Brief de design detalhado do usuário; evita deriva visual | — Pending |
| Classificação em background, nota só ao final | Aluno não deve se sentir avaliado em tempo real | — Pending |
| Âmbar como pior estado (nunca vermelho) | Vermelho carrega conotação de erro/prova, contraria o tom do produto | — Pending |
| Base local para o MVP | Stack ainda não definido; velocidade para o Demo Day | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-07-02 after initialization*
