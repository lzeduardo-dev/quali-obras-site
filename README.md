# Quali Obras — site institucional (handoff para o Claude Code)

Site institucional da **Quali Obras**, construtora especializada em **retrofit e reformas** de imóveis residenciais e comerciais, em **pt-BR**.
Este pacote é a exportação estática do protótipo feito no canvas de design.

## Rodar localmente

As URLs não têm `.html` (`/servicos`, `/obras`), então o site precisa de um servidor; abrir o `index.html` direto no navegador não funciona. Sem instalar nada:

```bash
python3 tools/dev_server.py
```

e abra http://localhost:8080. Na Vercel, o `vercel.json` faz o mesmo com `cleanUrls`.

## Páginas

| URL | Arquivo | Conteúdo |
|---|---|---|
| `/` | `index.html` | Página inicial (hero, números, diferenciais, serviços, portfólio, como trabalhamos, FAQ, formulário) |
| `/servicos` | `servicos.html` | Seletor de serviços (troca imagem/descrição/itens) + etapas Pré-obra / Obra / Pós-obra |
| `/obras` | `obras.html` | Portfólio com filtros por tipo de imóvel e por tipo de intervenção (Retrofit, Reforma completa, Reforma parcial). As obras não têm página própria: `/obras/<nome>` redireciona para `/obras` |
| `/sobre` | `sobre.html` | História, números, pilares, missão/visão/valores |
| `/privacidade` | `privacidade.html` | Política de Privacidade (LGPD), linkada no rodapé e no formulário |

Links e caminhos de imagens e scripts são absolutos (`/obras`, `/assets/...`).

## Estrutura

```
quali-obras-site/
├── index.html, servicos.html, obras.html, sobre.html, privacidade.html
├── favicon.svg, apple-touch-icon.png
├── vercel.json             # URLs sem .html, redirecionamentos dos endereços antigos
├── tools/dev_server.py     # servidor local com as mesmas URLs da Vercel
├── js/
│   ├── main.js             # página inicial: acordeões, formulário, vídeo + animações GSAP
│   ├── site.js             # páginas internas: seletor de serviços, filtros de obras + animações
│   └── vendor/             # gsap.min.js e ScrollTrigger.min.js (GSAP 3.15)
└── assets/
    ├── img/                # fotos (algumas geradas por IA — trocar por reais)
    └── video/              # vídeo de fundo da seção "O problema" (sem áudio) + poster
```

## Identidade visual

- Paleta azul e branco: primário `#163A8C`, azul-escuro `#0B1E4D` / `#0A1838`, destaque `#3B74E0`, azul-claro `#9CC0EC`, fundo claro `#F5F7FB`, texto `#141B2D`, texto secundário `#4A5468`, linhas `#DCE2EC`.
- Logo: `assets/logo/qualiobra-marca.svg` (sem a assinatura "reformas especializadas", ilegível em tamanho pequeno) no cabeçalho e no rodapé.
- Fontes (Google Fonts): **Manrope** (títulos, 700–800), **Inter** (texto), **Space Grotesk** (links do menu).
- Botões arredondados (pílula) e títulos pequenos em maiúsculas precedidos de uma linha azul.

## Seções (em ordem)

1. **Header** fixo: transparente sobre o hero, ganha fundo azul sólido ao rolar (nas páginas internas já é sólido). Logo à esquerda, menu central, Instagram e botão WhatsApp à direita.
2. **Hero**: foto de fundo, slogan "Seu imóvel renovado, no prazo combinado.", porte mínimo de 400 m², botão "Pedir orçamento no WhatsApp", botão "Ver obras" e os clientes principais.
3. **Números**: +200 obras, +100 mil m² reformados, +10 anos (contadores animados).
4. **Faixa "Retrofit e reforma para…"**: palavra final rotativa em loop.
5. **Por que famílias e empresas escolhem a Quali Obras**: 3 compromissos. A linha divisória fica azul no hover.
6. **O problema que resolvemos**: vídeo de fundo + texto.
7. **Serviços**: acordeão (4 serviços) que troca a imagem à direita com crossfade.
8. **Portfólio**: 1 obra em destaque + 2 obras ao lado.
9. **Depoimentos**: carrossel com logo do cliente.
10. **Como trabalhamos**: linha do tempo de 4 etapas com animação automática em loop (contorna o círculo → preenche → avança).
11. **Perguntas frequentes**: acordeão.
12. **Orçamento**: formulário + contatos (WhatsApp comercial e engenharia).
13. **Rodapé** e botão flutuante "Posso ajudar?" (WhatsApp comercial).

## Animações (js/main.js)

GSAP + ScrollTrigger. Usam atributos `data-*` como gancho: `data-hero`, `data-reveal`, `data-stagger`, `data-parallax`, `data-count`, `data-words`, `data-hdot`/`data-hring`/`data-hfill` (linha do tempo), `data-svc-*` (serviços), `data-faq-*`, `data-magnet` (botões que seguem o cursor), `data-item`/`data-divider`, `data-work`.
O script respeita `prefers-reduced-motion`.

## Pendências (TODO)

- [ ] **Formulário**: criar o formulário no Formspree (formspree.io) apontando para contato@qualiobra.eng.br e colar o endereço (`https://formspree.io/f/xxxxxxx`) em `data-endpoint` do `<form id="orcamento-form">` em `index.html`. Enquanto estiver vazio, o envio abre o WhatsApp comercial com o pedido já escrito.
- [ ] **Domínio próprio**: adicionar `qualiobra.eng.br` e `www.qualiobra.eng.br` no projeto da Vercel (Settings → Domains), apontar o DNS e redirecionar o `.vercel.app` para ele. Depois trocar `https://quali-obras-site-nine.vercel.app` pelo domínio nas tags `og:url` e `og:image` das 5 páginas.
- [ ] **Dados reais** no lugar dos colchetes `[...]`: telefone, WhatsApp (`https://wa.me/5521964083441`), e-mail, endereço, CNPJ, horário de atendimento, links de Instagram/LinkedIn, nomes e descrições das obras, prazo do orçamento e anos de garantia no FAQ, porte mínimo de obra.
- [ ] **Imagens**: `hero-canteiro.jpg`, `obra-escola.jpg`, `obra-escritorio.jpg`, `obra-farmacia.jpg` e o vídeo foram gerados por IA. A farmácia tem um nome fictício na fachada. Trocar por fotos reais da empresa.
- [ ] `obra-guindaste.jpg` tem baixa resolução (610×327): substituir por uma versão maior.
- [ ] Revisar a responsividade no celular: a linha do tempo de "Como trabalhamos" pressupõe 4 colunas.
- [ ] **Obras**: dados de exemplo (nome, local, método, status) em `obras.html` (atributos `data-cat`/`data-method`, onde `data-method` é o tipo de intervenção).
- [ ] Header/rodapé repetidos em todas as páginas: extrair para componentes/partials.
- [ ] Opcional: migrar para um framework (ex.: Next.js + Tailwind), extraindo os estilos inline para CSS/componentes. Também otimizar as imagens (WebP/AVIF, `srcset`) e adicionar SEO (Open Graph, schema `LocalBusiness`) e favicon.

## Prompt sugerido para o Claude Code

> Este é o site estático (multipáginas) da construtora Quali Obras (veja o README.md). Organize o projeto como [Next.js + Tailwind / HTML+CSS separado], mantendo visual e animações GSAP idênticos, com header/rodapé como componentes compartilhados e as obras vindas de um arquivo de dados. Extraia os estilos inline para classes, deixe responsivo no celular e integre o formulário de orçamento a [serviço de e-mail]. Liste os textos entre colchetes que ainda precisam de dados reais.
