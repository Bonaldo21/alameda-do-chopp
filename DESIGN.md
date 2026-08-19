---
name: Alameda do Chopp
description: Restaurante e chopperia na Pérola do Circuito das Águas Paulista
colors:
  cream: "#f4f2ec"
  panel: "#eae8e0"
  line: "#c9a870"
  green: "#3f4d28"
  green-soft: "#5a6b3c"
  gold: "#b9793e"
  gold-text: "#96572a"
  ink: "#2b2a25"
  ink-soft: "#5c5a51"
  white: "#ffffff"
typography:
  display-hero:
    fontFamily: "Fraunces, serif"
    fontSize: "clamp(2.4rem, 5.4vw, 3.6rem)"
    fontWeight: 400
    lineHeight: 1.08
  display-story:
    fontFamily: "Fraunces, serif"
    fontSize: "clamp(2rem, 4.4vw, 2.8rem)"
    fontWeight: 400
    lineHeight: 1.1
  display-section:
    fontFamily: "Fraunces, serif"
    fontSize: "clamp(2rem, 4vw, 2.6rem)"
    fontWeight: 400
  title:
    fontFamily: "Fraunces, serif"
    fontSize: "1.35rem"
    fontWeight: 400
  title-sm:
    fontFamily: "Fraunces, serif"
    fontSize: "1.2rem"
    fontWeight: 400
  body:
    fontFamily: "Inter, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.6
  body-lg:
    fontFamily: "Inter, sans-serif"
    fontSize: "1.05rem"
    fontWeight: 400
    lineHeight: 1.6
  body-sm:
    fontFamily: "Inter, sans-serif"
    fontSize: "0.94rem"
    fontWeight: 400
  button:
    fontFamily: "Inter, sans-serif"
    fontSize: "0.85rem"
    fontWeight: 400
    letterSpacing: "0.03em"
  label:
    fontFamily: "Inter, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 600
    letterSpacing: "0.1em"
  caption:
    fontFamily: "Inter, sans-serif"
    fontSize: "0.72rem"
    fontWeight: 400
    letterSpacing: "0.12em"
  label-sm:
    fontFamily: "Inter, sans-serif"
    fontSize: "0.68rem"
    fontWeight: 400
    letterSpacing: "0.08em"
rounded:
  none: "0px"
  sm: "2px"
spacing:
  xs: "14px"
  sm: "24px"
  md: "40px"
  lg: "50px"
  xl: "100px"
components:
  button-primary:
    backgroundColor: "{colors.green}"
    textColor: "{colors.white}"
    rounded: "{rounded.sm}"
    padding: "12px 24px"
  button-primary-hover:
    backgroundColor: "{colors.green-soft}"
  button-outline:
    backgroundColor: "transparent"
    textColor: "{colors.gold}"
    rounded: "{rounded.sm}"
    padding: "12px 24px"
  button-outline-hover:
    backgroundColor: "{colors.gold}"
    textColor: "{colors.white}"
  nav-link:
    textColor: "{colors.ink-soft}"
    typography: "{typography.label}"
---

# Design System: Alameda do Chopp

## Overview

**Creative North Star: "A Casa na Alameda"**

O site existe para fazer alguém sentir que está prestes a entrar numa casa de verdade, não a navegar o cardápio de uma rede. Cada decisão visual empurra nessa direção: a fachada iluminada à noite, a varanda com mesas, o verde-oliva de vegetação real em vez de um verde-marca abstrato. É um design de vizinhança — quieto, específico, sem pressa — que confia no conteúdo real (fotos e vídeos da própria casa) para carregar a identidade, em vez de ilustração ou iconografia genérica.

A paleta e a tipografia foram herdadas de um design "Classical" já aprovado antes deste código existir; esta captura documenta e preserva essa identidade, não a reinventa. O sistema é deliberadamente plano — linhas finas douradas separam seções em vez de sombras, cantos ficam quase retos, e o único "efeito" de destaque é o crossfade de vídeo do hero. Nada aqui deve parecer app de delivery, franquia ou painel corporativo.

**Key Characteristics:**
- Paleta terrosa (verde-oliva + dourado sobre creme), sem cinzas neutros de UI genérica
- Serifada (Fraunces) para toda voz de marca; sem-serifa (Inter) para leitura corrida
- Plano por padrão: linhas finas de 1px fazem o trabalho que sombras fariam em outro sistema
- Cantos quase retos (2px) em botões, cards e frames de mídia — nunca `border-radius` alto
- Fotos e vídeos reais da casa carregam a identidade; não há ilustração, ícone decorativo ou emoji

## Colors

Paleta terrosa e acolhedora: verde-oliva profundo ancora títulos e o CTA principal, dourado quente aparece com moderação como acento, e tudo repousa sobre um creme cru que nunca é branco puro.

### Primary
- **Verde-Oliva Profundo** (`#3f4d28`): cor de todo `h1`/`h2`/`h3`, do CTA sólido principal ("Pedir no WhatsApp") e do estado "hoje" na agenda. É a cor da marca — usada em texto e preenchimento, nunca como fundo de página.
- **Verde-Oliva Suave** (`#5a6b3c`): estado hover do CTA sólido; também usado no gradiente de fundo do hero antigo como camada intermediária.

### Secondary
- **Dourado Terracota** (`#b9793e`): acento raro — sublinhado ativo do menu, borda dos botões outline, cor de `::selection`, ponto ativo do scrollstory. Usado apenas em elementos não-textuais ou como texto sobre fundo escuro (vídeo do hero) — nunca como cor de texto sobre `--cream`/`--panel`, onde reprova contraste AA (3.20:1, medido).
- **Dourado Texto** (`#96572a`): variante escurecida do dourado, usada especificamente onde o dourado carrega texto sobre fundo claro — eyebrows, números "01/02/03/04" do cardápio, marcador "HOJE" da Agenda, texto dos botões outline. Passa AA (5.08:1 sobre `--cream`).

### Neutral
- **Creme** (`#f4f2ec`): fundo de página padrão.
- **Painel** (`#eae8e0`): fundo de hover em cards do cardápio; um tom abaixo do creme, para dar leve profundidade sem sombra.
- **Linha Dourada Esmaecida** (`#c9a870`): toda borda estrutural — divisores de seção, bordas de card, bordas de frame de mídia. É a cor que substitui sombra no sistema.
- **Tinta** (`#2b2a25`): cor de texto padrão do corpo, quase preto mas quente.
- **Tinta Suave** (`#5c5a51`): texto secundário — parágrafos, labels, datas, legendas.

### Named Rules
**The No-Shadow Rule.** Profundidade nunca vem de `box-shadow` em conteúdo — vem de linha (`--line`) ou de um tom de fundo levemente diferente (`--panel`). A única sombra do sistema inteiro é a do header fixo ao rolar, e é sutil (`0 4px 20px rgba(0,0,0,0.05)`).

**The Text-Gold-Is-Dark Rule.** Sempre que o dourado carrega texto sobre `--cream`/`--panel`, usar `--gold-text` (`#96572a`), nunca `--gold` (`#b9793e`) — o dourado claro fica reservado a bordas, ícones não-textuais e texto sobre vídeo/fundo escuro, onde o contraste já é alto o bastante.

## Typography

**Display Font:** Fraunces (serifada, variable font, itálico disponível) com fallback `serif`
**Body Font:** Inter com fallback `sans-serif`

**Character:** Fraunces carrega toda a voz emocional da marca — títulos de seção, o dia da semana e horário na agenda, o "hoje" em destaque — com peso leve (400) para não ficar pesada. Inter faz todo o trabalho de leitura corrida: parágrafos, navegação, labels. O contraste serifada/sem-serifa é o que separa "fala da casa" de "informação prática".

### Hierarchy
- **Display Hero** (peso 400, `clamp(2.4rem, 5.4vw, 3.6rem)`, altura de linha 1.08): `h1` do hero estático original ("Restaurante e chopperia na pérola...").
- **Display Story** (peso 400, `clamp(2rem, 4.4vw, 2.8rem)`, altura de linha 1.1): títulos dentro de 4 dos 5 blocos do scrollstory (externa/interior/fachada/cidade). O painel "capa" usa um h1 inline one-off, `clamp(2.2rem,4.8vw,3.2rem)`, por carregar o headline principal do site.
- **Display Section** (peso 400, `clamp(2rem, 4vw, 2.6rem)`): `h2` de cada seção — "Uma alameda, uma mesa grande", "O que sai da cozinha e das torneiras", "Semana na Alameda", "Onde estamos".
- **Título** (Fraunces 400, 1.35rem): título dos cards do cardápio (`.menu-card h3`).
- **Título Pequeno** (Fraunces 400, 1.2rem): dia da semana e horário na Agenda (`.week-row .day`/`.time`).
- **Corpo** (Inter 400, 1rem, altura de linha 1.6): parágrafos descritivos padrão.
- **Corpo Grande** (Inter 400, 1.05rem, altura de linha 1.6): parágrafo do hero, texto dos blocos do scrollstory, valor de contato na Visita.
- **Corpo Pequeno** (Inter 400, 0.94rem): descrição dos cards do cardápio.
- **Botão** (Inter 400, 0.85rem, letter-spacing 0.03em): rótulo de todos os `.btn`.
- **Label/Eyebrow** (Inter 600, 0.75rem, letter-spacing 0.1em, versalete): eyebrows de seção, tag sobre vídeo do hero.
- **Legenda** (Inter 400, 0.72rem, letter-spacing 0.12em, versalete): labels de endereço/telefone na Visita.
- **Label Pequeno** (Inter 400, 0.68rem, letter-spacing 0.08em, versalete): marcador "HOJE" na Agenda.

Nota: a navegação (desktop 0.82rem, botões de menu mobile 0.85rem) e alguns rótulos herdam valores próximos aos papéis acima sem serem idênticos — variação de ±0.03rem nesses casos é aceitável e não precisa de um papel novo.

### Named Rules
**The Serif-Speaks Rule.** Fraunces só aparece onde a marca está "falando" (headlines, o dia de hoje, o nome da casa). Qualquer texto funcional/utilitário (nav, labels, datas, botões) fica em Inter.

## Layout

Container central com `max-width: 1240px` e padding lateral de 40px (`.wrap`). Seções empilham verticalmente com `padding: 100px 0` e são separadas por uma única borda inferior de 1px na cor `--line` — não há gutter de gradiente nem card-container encapsulando cada seção.

Grids internos são de duas ou três colunas, sempre 1 coluna abaixo de 900px:
- Sobre: `0.85fr 1fr 1fr` (rótulo/título, dois parágrafos)
- Cardápio: grid de cards 1 → 2 → 4 colunas (700px / 1100px breakpoints)
- Agenda: `0.85fr 1fr` (mídia+título / lista da semana)
- Visita: `0.8fr 1fr` (dados de contato / mapa)

O header é `position: sticky` e encolhe (`scale(0.88)`) ao rolar, com fundo semi-transparente e `backdrop-filter: blur(8px)`. Abaixo de 900px, nav e CTA do header colapsam num menu hambúrguer (`.menu-toggle` + `.mobile-menu`) que expande via `grid-template-rows: 0fr → 1fr`, não `max-height` (evita layout thrash).

O hero é um "scrollstory": uma seção de 5×100vh onde uma camada `position:sticky` faz crossfade entre cinco mídias conforme o texto correspondente entra em foco (`IntersectionObserver` com `rootMargin: -45%`). A primeira camada (painel "capa") é uma foto estática (`fachada-02.jpg`, a fachada iluminada com a logo à mostra) — escolhida por carregar instantaneamente e sem o desfoque de vídeo comprimido; carrega o H1 e os dois CTAs principais. As quatro seguintes são vídeo. O JS trata as duas mídias de forma unificada (`.ss-video` como classe, não seletor de tag), com guardas de tipo (`v.tagName !== 'VIDEO'`) pra não chamar `.play()`/`.load()` na imagem.

## Elevation & Depth

O sistema é essencialmente plano. Não há vocabulário de sombra para cards, botões ou mídia — a separação vem de linha (`--line`, 1px) ou de troca de tom de fundo (`--cream` → `--panel`). A única sombra real do site é a do header ao rolar, e existe apenas para dar uma pista sutil de que a página se moveu, não para simular profundidade de superfície.

### Shadow Vocabulary
- **Header ao rolar** (`box-shadow: 0 4px 20px rgba(0,0,0,0.05)`): aparece só depois de 12px de scroll, junto com a borda inferior; nenhum outro elemento do site usa sombra.

### Named Rules
**The Line-Not-Lift Rule.** Onde outro sistema usaria elevação para separar conteúdo, este usa uma linha dourada de 1px. Nunca adicionar `box-shadow` a um card, botão ou frame de mídia.

## Shapes

Cantos quase retos em todo lugar: `border-radius: 2px` em botões, media frames e cards de agenda; pontos indicadores do scrollstory (`.ss-dots span`) são os únicos elementos verdadeiramente circulares do sistema. Bordas são sempre 1px sólidas na cor `--line`. Nenhum elemento usa `border-radius` grande, clipping decorativo ou silhueta orgânica — a geometria é reta e arquitetônica, ecoando a fachada real da casa.

## Components

### Buttons
- **Shape:** quase reto (`border-radius: 2px`)
- **Solid** (`.btn.solid`): fundo `--green`, texto branco, usado para toda CTA de conversão ("Pedir pelo WhatsApp", "Pedir no WhatsApp"). Hover troca para `--green-soft` e levanta 2px (`translateY(-2px)`).
- **Outline** (`.btn`): fundo transparente, borda e texto `--gold`. Hover preenche com `--gold` e texto branco.
- **Ghost** (`.btn.ghost`): borda e texto `--ink-soft`, usado sobre vídeo/fundo escuro ("Ver o cardápio" no hero). Hover preenche com `--ink`.

### Cards / Containers
- **Corner Style:** 2px (menu cards) ou reto (media frames)
- **Background:** `--cream` em repouso, `--panel` no hover dos cards de cardápio
- **Shadow Strategy:** nenhuma — ver Elevation & Depth
- **Border:** 1px `--line`, direita e inferior nos cards de cardápio (formando um grid de linhas contínuas)
- **Internal Padding:** 34px 30px (cards de cardápio)

### Navigation
- **Desktop** (≥900px): links horizontais em Inter uppercase (0.82rem, tracking 0.08em), sublinhado dourado que cresce da esquerda no hover (`transform: scaleX`).
- **Mobile** (<900px): substituído por botão hambúrguer de 3 barras que vira "X" (`aria-expanded`) e revela um painel vertical com os mesmos links + o CTA de WhatsApp em botão sólido.
- **Estado ativo:** nenhum estado "página atual" formal — a navegação é sempre single-page/scroll.

### Video Crossfade Hero (signature component)
Quatro vídeos empilhados (`.ss-video`) alternam via `opacity` (transição 1.1s) conforme o bloco de texto correspondente centraliza na tela, com pontos indicadores (`.ss-dots`) na lateral direita. É o único momento de movimento autoral do site — todo o resto do sistema é estático ou usa transições utilitárias (hover, fade-in de scroll).

## Do's and Don'ts

### Do:
- **Do** usar sempre fotos e vídeos reais da casa como portador de identidade — nunca ilustração, ícone decorativo ou emoji.
- **Do** manter separação de seção via linha `--line` de 1px, nunca sombra.
- **Do** manter `border-radius` em 2px ou reto; o único elemento circular do sistema são os `.ss-dots`.
- **Do** reservar Fraunces para onde a marca "fala" (títulos, dia de hoje) e Inter para tudo funcional.
- **Do** manter o dourado (`--gold`) raro — eyebrow, sublinhado, um acento por componente, nunca como fundo grande.

### Don't:
- **Don't** adicionar `box-shadow` a cards, botões ou frames de mídia.
- **Don't** usar gradiente decorativo, ícone de app de delivery ou qualquer visual que lembre franquia/corporativo — é a anti-referência confirmada do projeto.
- **Don't** aumentar `border-radius` além de 2px em qualquer componente novo.
- **Don't** introduzir uma segunda cor de acento além do dourado; o sistema é intencionalmente monocromático em acento.
