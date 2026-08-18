# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

static HTML/CSS/JS (single `index.html`, no build step), deployed on Vercel

## Users

Two overlapping audiences: (1) moradores de Monte Alegre do Sul / SP e região, que decidem onde jantar ou tomar chopp num dia comum; (2) turistas de passagem pelo Circuito das Águas Paulista, que descobrem a casa buscando onde comer/beber na cidade. Ambos chegam ao site para decidir se vão até o local e, principalmente, para chamar no WhatsApp (pedir, reservar, tirar dúvida de cardápio/horário).

## Product Purpose

Site institucional/vitrine de um restaurante e chopperia real (não e-commerce, sem carrinho ou pedido online). Existe para converter visita em ação imediata: mandar mensagem no WhatsApp ou ir até a casa. Sucesso = visitante entende rápido o que é o lugar (chopp + cozinha de casa + varanda), confere horário do dia e chama no WhatsApp ou traça rota no mapa.

## Positioning

Não é só um bar de chopp: é "cozinha de casa" com atendimento sem pressa, numa casa física na rota turística do Circuito das Águas Paulista — combinação de comida caseira + chopp bem tirado + ambiente de varanda que um concorrente genérico de chopperia não reivindica.

## Operating Context

- Endereço real: R. Cap. José Inácio, 287, Monte Alegre do Sul — SP, 13820-000.
- Telefone/WhatsApp real: (19) 99851-7708.
- Horário varia por dia da semana: segunda a sexta abre às 17h (jantar); sábado, domingo e feriados municipais abre às 9h (almoço). A seção "Agenda" do site calcula a semana atual dinamicamente em vez de datas fixas.
- Instagram ativo: @alamedadochopp (usado como referência de identidade visual e conteúdo real).
- Cardápio dividido em 4 blocos: Chopp, Para dividir, Pratos da casa, Fins de semana — sem pedido online, só WhatsApp.

## Capabilities and Constraints

- Site estático de uma página só (sem backend, sem CMS). Qualquer atualização de conteúdo é edição direta do `index.html`.
- Pedido/reserva acontece fora do site, via link `wa.me` para o WhatsApp real.
- Mapa embutido do Google Maps aponta para o endereço real.
- Fotos e vídeos reais da fachada/entrada já existem em `assets/img/` e `assets/video/` (celular, formato retrato) e devem ser usados no lugar de placeholders sempre que possível; nem toda foto disponível está em uso ainda.
- Pendente: logo ainda é um emoji de árvore (🌳) no lugar do arquivo de logo real da marca (existe um PNG da logo no design canvas original, mas ainda não foi trazido para o projeto).
- Pendente: efeito de scroll mais elaborado ("parallax"/reveal progressivo conforme desce a página, como referência de vídeo do YouTube "Criei um Site animado de R$ 7.500 em 15 minutos usando IA") — hoje só há fade-in simples via IntersectionObserver.

## Brand Commitments

- Nome oficial: "Alameda do Chopp".
- Slogan/identidade territorial: "Pérola do Circuito das Águas Paulista" (usado no rodapé e reforça o posicionamento turístico).
- Paleta: verde-oliva escuro (`#3f4d28`/`#5a6b3c`) + dourado/terracota (`#b9793e`) sobre creme (`#f4f2ec`).
- Tipografia: Fraunces (serifada, títulos) + Inter (corpo) — combinação herdada do design "Classical" já aprovado pelo usuário no Claude Design canvas antes deste projeto existir em código; não é uma escolha nova a ser revisitada por achar as fontes "genéricas".
- Tom de voz: acolhedor e direto, registro de "casa"/vizinhança (ex.: "cozinha de casa", "uma alameda, uma mesa grande") — evitar gírias de venda agressiva ou exagero publicitário.
- Logo: árvore em arco (ver fotos reais da fachada em `assets/img/fachada-02.jpg` e `fachada-03-canto.jpg`); arquivo de logo isolado ainda não incorporado ao código.

## Evidence on Hand

- Fotos reais da fachada, entrada e mesas: `assets/img/*.jpg` (6 arquivos, formato retrato).
- Vídeos reais da fachada/entrada: `assets/video/*.mp4` + `.webm` (2 clipes, já em uso no hero e na seção Agenda).
- Conteúdo textual (cardápio, texto "sobre", endereço, telefone, horários) foi extraído do design "Classical" já aprovado pelo usuário no Claude Design canvas, não inventado.
- Não há: depoimentos de clientes, fotos de pratos/comida, cardápio com preços, avaliações — nada disso deve ser fabricado.

## Product Principles

1. Fidelidade ao real: usar sempre endereço, telefone, horários, fotos e vídeos reais da casa — nunca inventar dado de contato ou prova social.
2. WhatsApp é a conversão: toda CTA principal do site aponta para `wa.me/5519998517708`, não para formulários ou checkout inexistentes.
3. Casa, não chain: linguagem e visual devem soar "cozinha de casa" e acolhedores, nunca corporativos ou de rede de franquia.
4. Site leve e sem build: manter como HTML/CSS/JS estático de arquivo único, sem framework, compatível com deploy simples na Vercel.
5. Design herdado é autoridade: paleta, tipografia e tom já vieram aprovados de um design canvas anterior — extensões devem preservar essa identidade, não reinventá-la.

## Accessibility & Inclusion

Nenhum requisito específico foi levantado pelo usuário até agora.
