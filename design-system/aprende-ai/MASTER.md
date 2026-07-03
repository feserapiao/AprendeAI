# Design System Master File — Aprende AI

> **LOGIC:** When building a specific page, first check `design-system/aprende-ai/pages/[page-name].md`.
> If that file exists, its rules **override** this Master file.
> If not, strictly follow the rules below.

---

**Project:** Aprende AI
**Generated:** 2026-07-02 (tokens defined by product brief — brief takes precedence over any auto-generated suggestion)
**Category:** Educational App — diagnostic & study recommendation agent

---

## Design Direction

O produto é uma **conversa de apoio**, não uma prova nem um painel administrativo. O visual deve
**reduzir ansiedade e dar sensação de progresso**, não de julgamento. Interface deliberadamente
quieta — o único elemento com identidade visual forte é a **Trilha** (ver abaixo).

**Evitar:** padrão "SaaS de IA" (bege + terracota, ou dark + verde neon), Claymorphism/estética
infantil, qualquer coisa que pareça avaliação ou dashboard genérico.

---

## Global Rules

### Color Palette (CSS variables — nunca hardcode)

| Role | Hex | CSS Variable |
|------|-----|--------------|
| Background | `#F7F8FA` | `--bg` (branco levemente frio, não creme) |
| Surface | `#FFFFFF` | `--surface` (cards e balão de chat da IA) |
| Text primary | `#1F2937` | `--text-primary` |
| Text secondary | `#5B6472` | `--text-secondary` |
| Accent | `#2C6E63` | `--accent` (verde-azulado profundo — cor ÚNICA de destaque: botões primários, progresso, elementos ativos) |
| Dominado | `#4C7A5D` | `--dominado` (verde suave, subtópicos dominados) |
| Parcial | `#C98A3E` | `--parcial` (âmbar — "precisa reforçar") |

**Regras de cor:**
- ❌ **NUNCA usar vermelho em nenhum estado.** A pior classificação possível ainda é âmbar (`--parcial`).
- `--accent` é a única cor de destaque; não introduzir cores adicionais.
- Contraste mínimo AA (4.5:1) em todo texto sobre `--bg` e `--surface`.

### Typography

- **Família única:** humanista sans-serif de alta legibilidade — **Inter** (ou Source Sans 3).
  Sem troca de família entre títulos e corpo (troca de família = distração em produto de baixo ruído cognitivo).
- **Corpo e chat:** mínimo `16px`.
- **Perguntas da IA:** `18px` (merecem mais peso visual que a resposta do aluno).
- **Títulos/cabeçalhos:** mesma família, peso `600–700`.
- **Números/referências exatas** (ex: "cap. 4, pág. 32"): fonte monoespaçada ou `font-variant-numeric: tabular-nums`,
  funcionando como "etiqueta" reconhecível, distinta do texto corrido.

**CSS Import:**
```css
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap');
```

### Spacing Variables

| Token | Value | Usage |
|-------|-------|-------|
| `--space-xs` | `4px` | Tight gaps |
| `--space-sm` | `8px` | Icon gaps, inline spacing |
| `--space-md` | `16px` | Standard padding |
| `--space-lg` | `24px` | Section padding |
| `--space-xl` | `32px` | Large gaps |
| `--space-2xl` | `48px` | Section margins |

### Shadows (sutis — interface quieta)

| Level | Value | Usage |
|-------|-------|-------|
| `--shadow-sm` | `0 1px 2px rgba(0,0,0,0.05)` | Bolhas de chat, lift sutil |
| `--shadow-md` | `0 4px 6px rgba(0,0,0,0.07)` | Cards de recomendação |
| `--shadow-lg` | `0 10px 15px rgba(0,0,0,0.08)` | Modais |

---

## Elemento de Assinatura — a Trilha

Em vez de barra de progresso genérica: **trilha horizontal de pontos** (marcos de um caminho),
representando as perguntas do diagnóstico e, depois, os subtópicos no painel de progresso.

- Estados do ponto: `pendente → ativo (respondendo) → dominado / parcial`
- Transição de **cor** suave (200–300ms), **não** troca de ícone.
- Único elemento com identidade visual forte; o resto da interface fica quieto ao redor.
- Abaixo de `400px` de viewport: colapsa para contador textual ("3 de 7").

---

## Component States (obrigatórios)

| Componente | Estados necessários |
|---|---|
| Bolha de pergunta (IA) | padrão, digitando (animação sutil de 3 pontos) |
| Bolha de resposta (aluno) | padrão, enviando |
| Ponto da trilha | pendente, ativo, dominado, parcial |
| Card de recomendação | padrão, revisado (check + opacidade reduzida — NÃO removido da tela) |
| Botão primário | padrão, hover, loading, disabled |

### Botão primário

```css
.btn-primary {
  background: var(--accent);
  color: #fff;
  padding: 12px 24px;
  border-radius: 8px;
  font-weight: 600;
  transition: background-color 200ms ease, opacity 200ms ease;
  cursor: pointer;
  min-height: 44px; /* touch target */
}
.btn-primary:hover { background: #245A51; }
.btn-primary:disabled { opacity: 0.5; cursor: not-allowed; }
.btn-primary:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
```

### Bolhas de chat

```css
.bubble-ai {
  background: var(--surface);
  color: var(--text-primary);
  font-size: 18px;
  border-radius: 16px 16px 16px 4px;
  padding: var(--space-md) var(--space-lg);
  box-shadow: var(--shadow-sm);
}
.bubble-student {
  background: var(--accent);
  color: #fff;
  font-size: 16px;
  border-radius: 16px 16px 4px 16px;
  padding: var(--space-md) var(--space-lg);
}
```

### Card de recomendação

```css
.rec-card {
  background: var(--surface);
  border-radius: 12px;
  padding: var(--space-lg);
  box-shadow: var(--shadow-md);
  transition: opacity 250ms ease;
}
.rec-card.revisado { opacity: 0.55; } /* check visível; card permanece na tela */
.rec-card .referencia { font-family: 'JetBrains Mono', monospace; font-size: 14px; }
```

---

## Tom de Voz da IA (copy)

- Encorajador, nunca condescendente.
- ❌ Nunca usar "errado", "erro" ou "nota baixa". ✅ Preferir "isso ainda não ficou claro".
- Frases curtas, verbos ativos, sem jargão pedagógico (evitar "competência", "objeto de conhecimento").
- Se nenhuma lacuna for encontrada: mensagem de reforço positivo, nunca tela vazia.

---

## Acessibilidade e Responsividade

- Contraste AA (4.5:1) em todo texto.
- Foco de teclado **visível** em todos os elementos interativos (chat navegável sem mouse).
- Mobile-first: fluxo de chat cabe em **360px** sem scroll horizontal.
- Touch targets mínimos de 44×44px.
- `prefers-reduced-motion` respeitado (Trilha muda de cor sem animação).

---

## Anti-Patterns (Do NOT Use)

- ❌ **Vermelho em qualquer estado** — pior classificação é âmbar
- ❌ Estética de prova/avaliação ou dashboard administrativo genérico
- ❌ Padrão "SaaS de IA" (bege+terracota, dark+neon)
- ❌ Troca de família tipográfica entre títulos e corpo
- ❌ Emojis como ícones — usar SVG (Heroicons/Lucide)
- ❌ `cursor: pointer` ausente em elementos clicáveis
- ❌ Hovers que deslocam layout (scale transforms)
- ❌ Mudanças de estado instantâneas — sempre transições 150–300ms
- ❌ Focus states invisíveis
- ❌ Dark mode (fora de escopo do MVP)

---

## Pre-Delivery Checklist

- [ ] Nenhum vermelho em nenhum estado
- [ ] Tokens usados via CSS variables (nunca hex hardcoded em componente)
- [ ] Trilha de pontos funcional com os 4 estados e transição de cor
- [ ] Ícones SVG de um único set (Lucide/Heroicons)
- [ ] `cursor-pointer` em todos os clicáveis
- [ ] Transições suaves 150–300ms
- [ ] Contraste 4.5:1 mínimo
- [ ] Foco de teclado visível em todo o fluxo de chat
- [ ] Sem scroll horizontal a 360px; trilha vira contador textual < 400px
- [ ] `prefers-reduced-motion` respeitado
- [ ] Card revisado permanece na tela (opacidade reduzida, não removido)
