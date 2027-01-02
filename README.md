# 🧩 claude-melhores-skills

**Curadoria em português das melhores _skills_ pro [Claude](https://claude.com)** — **~551 skills curadas em 30 frentes de trabalho**: o que instalar, pra que serve e quando usar. Funciona no Claude (app e web) e no Claude Code (veja a [matriz de compatibilidade](#-onde-cada-skill-funciona)). Anos de "qual skill presta?" resolvidos numa lista só.

> [!IMPORTANT]
> Este repo é um **catálogo**, não um re-host. Cada skill aponta pro **repositório original do autor** — o crédito, o código e a licença são de quem criou. Você instala **direto da fonte**. Aqui mora só a curadoria (o que vale a pena e por quê).

---

## 🗺️ O que tem aqui (pula pro que te interessa)

| Grupo | Skills | Pra quem |
|---|--:|---|
| 🧠 [Processo & disciplina](#grp-processo) | 6 | deixar o Claude Code mais confiável (TDD, debugging, planos) |
| 💻 [Desenvolvimento](#grp-dev) | 13 | dev React/TS/Supabase/Capacitor + segurança + performance |
| ⚙️ [Fluxo de engenharia](#grp-fluxo) | 6 | workflows de dev disciplinados (spec, protótipo, debug) |
| 🎨 [Design & UI](#grp-design) | 12 | interface, protótipo, auditoria visual e de acessibilidade |
| 🎨 [Canva](#grp-canva) | 7 | editar, revisar, redimensionar e checar marca de designs no Canva |
| 🎞️ [Motion & animação](#grp-motion) | 14 | fazer a interface se mexer com critério (web e React Native) |
| 🎨 [Taste & direções de estilo](#grp-taste) | 6 | injetar uma estética **antes** de construir, não auditar depois |
| 📐 [Diagramas & explicadores](#grp-diagramas) | 2 | diagrama editorial pronto pra apresentar e ilustração técnica isométrica |
| 📣 [Marketing](#grp-marketing) | 48 | growth, copy, SEO, ads, lançamento, vendas |
| 📱 [Redes sociais](#grp-redes) | 14 | planejar, escrever e medir post por rede |
| 📋 [Produto & PM](#grp-produto) | 65 | PRD, discovery, estratégia, métricas, priorização |
| 🧠 [Produtividade de founder](#grp-produtividade) | 7 | foco, weekly review, roast de ideia, gate de reunião |
| 🦴 [Economia de tokens](#grp-tokens) | 7 | cortar custo de output e fazer o contexto durar mais |
| ✂️ [Código enxuto](#grp-enxuto) | 2 | o agente escrever o mínimo que resolve e dizer o que pulou |
| 🎬 [Vídeo](#grp-video) | 53 | Reels/ads programáticos — em React (Remotion) ou em HTML (HyperFrames) —, filme 3D, efeitos e corte de gravação, e engenharia reversa de vídeo pronto |
| 🖼️ [Carrossel renderizado](#grp-carrossel) | 4 | carrossel de Instagram pronto em PNG, com template da sua marca |
| 🔌 [Integrações & mídia IA](#grp-integracoes) | 7 | fal, stripe, sentry, GSAP, agendar posts |
| 📄 [Documentos & notas](#grp-documentos) | 7 | Word, apresentação formal e Obsidian |
| 🗂️ [Notion](#grp-notion) | 4 | trabalhar bem dentro do workspace |
| ⚖️ [Legal & Compliance](#grp-legal) | 151 | fluxos jurídicos (suíte oficial da Anthropic) |
| 🔍 [Auditoria & higiene](#grp-auditoria) | 9 | achar o bug antes do usuário — e manter o próprio setup enxuto |
| 🛡️ [Segurança na prática](#grp-seguranca) | 8 | achar vazamento, pacote malicioso e permissão furada no que é seu |
| 🧪 [QA & testes](#grp-qa) | 21 | E2E, API, mobile, a11y, flaky, triagem de falha e teste do próprio agente de IA |
| 🧭 [Entender codebase](#grp-entender) | 9 | transformar um repo num grafo navegável e tirar dúvida sobre ele |
| 📈 [Dados, pesquisa & saúde](#grp-dados) | 24 | forecast, análise e gráfico em Python, pesquisa acadêmica e farmacologia |
| 🔬 [Engenharia reversa de software](#grp-software-reverso) | 1 | entender como um app ou binário faz o que faz |
| 💰 [Ofertas (método Hormozi)](#grp-ofertas) | 18 | montar oferta, preço, pitch e landing page |
| 🦾 [Squads de agentes](#grp-squads) | 15 | conversar com um time de especialistas: copy, tráfego, marca, estratégia |
| 🔎 [Research & meta](#grp-research) | 8 | pesquisa, prompt, fábrica de skills |
| ✨ [Autorais](#grp-autorais) | 3 | ⭐ escritas por mim, publicadas aqui |

> **Onde funciona:** 🟢 = qualquer Claude (app, web e Claude Code) · 🔧 = precisa de ambiente (Claude Code). Detalhe na [matriz de compatibilidade](#-onde-cada-skill-funciona).

---

## ⚡ Instalação rápida (a curadoria inteira, um comando)

Clone o repo e rode o instalador — ele instala tudo **direto das fontes originais** (crédito intacto, versão sempre atual):

```bash
git clone https://github.com/aliborhothamud/claude-melhores-skills.git
cd claude-melhores-skills
bash instalar.sh          # Mac/Linux
# Windows (PowerShell):   ./instalar.ps1
```

Depois, no Claude Code, adicione o plugin de processo:
```
/plugin marketplace add obra/superpowers
```

> Nada é rehospedado aqui — o script chama `npx skills add` pra cada fonte. As skills continuam sendo dos autores; você instala da mão deles.

---

## 🚀 Como instalar uma skill (individual)

**Maioria das skills** (ecossistema [skills.sh](https://skills.sh)):
```bash
npx skills add <autor/repo@nome-da-skill>
# global (vale em todos os projetos): adicione -g
```

**Plugins** (ex.: superpowers) — não são skills soltas, instalam pelo Claude Code:
```
/plugin marketplace add <marketplace>
```

Cada seção abaixo linka a fonte. Comandos exatos das que têm slug próprio estão em **[Fontes & créditos](#-fontes--créditos)**.

---

## 🌐 Onde cada skill funciona

O **mesmo arquivo** de skill roda no **Claude** (app e web) e no **Claude Code**. No Claude, você liga *Code Execution + Skills* e sobe a pasta (ou aponta o repo Git da skill) em *Settings → Capabilities → Skills*. No Claude Code é nativo. *(Não existe "Claude Design" como produto — os ambientes são esses dois + a API.)*

Mas **rodar em todo lugar ≠ funcionar em todo lugar** — depende do que a skill precisa:

| Tipo de skill | Claude Code | Claude.ai (Web) |
|---|:---:|:---:|
| **Processo** (superpowers) | ✅ | ✅ |
| **Marketing** (48) · **Produto & PM** (65) · **Redes sociais** (14) | ✅ | ✅ |
| **Dev — conhecimento** (react-expert, typescript-pro, supabase, secure-code-guardian, capacitor…) | ✅ | ✅ |
| **Design — geração** (frontend-design, canvas-design, ui-ux-pro-max) | ✅ | ✅ |
| **Prompt** (prompt-master, prompt-engineer) · **GSAP** | ✅ | ✅ |
| **Design com hook/deps** (impeccable, huashu-design, logo-generator) | ✅ | ❌ |
| **Vídeo** (Remotion 14 · HyperFrames 7 · Luz, câmera, prompt 7 · efeitos e filmes 9) | ✅ | ❌ |
| **Browser/testes** (webapp-testing) | ✅ | ❌ |
| **Research local** (last30days) | ✅ | ❌ |
| **Diagramas** (diagram-design, anatomy) | ✅ | ❌ |
| **Entender codebase** (understand-*) | ✅ | ❌ |
| **Forecast com modelo local** (timesfm-forecasting) | ✅ | ❌ |
| **Estatística em Python** (statsmodels) | ✅ | ⚠️ |
| **Painel sintético com LLM** (llm-purchase-intent: chama o CLI `claude` + embedding local) | ✅ | ❌ |
| **Economia de token — instrução pura** (caveman, help, commit, review) | ✅ | ✅ |
| **Código enxuto** (ponytail) | ✅ | ✅ |
| **Economia de token — com hook/script/subagente** (compress, cavecrew, stats, TokenEconomizer) | ✅ | ❌ |
| **MCP-backed** (skill-builder, sentry-fix, Notion, Canva) | ✅¹ | ⚠️¹ |

✅ funciona · ❌ não roda · ⚠️ parcial/depende do ambiente · ¹ precisa do MCP/conector ligado

Nas tabelas de cada seção, a coluna **"Onde"** resume isso por skill: 🟢 = qualquer Claude · 🔧 = precisa de ambiente (Claude Code).

---

<a id="grp-processo"></a>
## 🧠 Processo & disciplina de trabalho — `superpowers`
O pacote que mais muda a qualidade do Claude Code: força brainstorming antes de codar, TDD, debugging sistemático, planos, verificação antes de dizer "pronto". Instala como **plugin**. — 🟢 **todas instrução pura** (rodam em qualquer Claude)

| Skill | Pra que serve | Quando usar |
|---|---|---|
| `brainstorming` | Explora requisitos e alternativas ANTES de construir | antes de construir qualquer feature |
| `writing-plans` / `executing-plans` | Escreve o plano, depois executa passo a passo com checkpoints | tarefa multi-etapa que pede plano |
| `test-driven-development` | Teste antes do código (red → green → refactor) | implementar feature ou bugfix |
| `systematic-debugging` | Acha a causa raiz antes de sair corrigindo | bug ou comportamento inesperado |
| `verification-before-completion` | Nunca diz "funciona" sem rodar e conferir | antes de dizer “está pronto” |
| `writing-skills` | Metodologia pra autorar boas skills | criar ou revisar uma skill |

---

<a id="grp-dev"></a>
## 💻 Desenvolvimento

| Skill | Pra que serve | Quando usar | Onde | Fonte |
|---|---|---|---|---|
| `react-expert` | Arquitetura React 18/19, hooks, Server Components, performance | mexer em React, hooks, estado | 🟢 | [jeffallan/claude-skills](https://github.com/jeffallan/claude-skills) |
| `typescript-pro` | TypeScript avançado: generics, type-guards, type-safety full-stack | tipagem pesada, generics, tsconfig | 🟢 | [jeffallan/claude-skills](https://github.com/jeffallan/claude-skills) |
| `supabase` | Skill **oficial** do Supabase: Auth, Edge Functions, Realtime, Storage, RLS, migrations | qualquer tarefa Supabase além de SQL | 🟢 | [supabase/agent-skills](https://github.com/supabase/agent-skills) |
| `supabase-postgres-best-practices` | Otimização de Postgres/Supabase: queries, schema, índices | escrever/revisar SQL ou modelar schema | 🟢 | [supabase](https://github.com/supabase/agent-skills) |
| `capacitor-best-practices` | Boas práticas de Capacitor: estrutura, plugins, performance, deploy | empacotar app web pra mobile | 🟢 | [cap-go/capacitor-skills](https://github.com/cap-go/capacitor-skills) |
| `capacitor-plugins` | Instalar/configurar plugins Capacitor (câmera, push, RevenueCat…) | adicionar recurso nativo ao app | 🟢 | [capawesome-team/skills](https://github.com/capawesome-team/skills) |
| `secure-code-guardian` | Segurança: auth, validação de input, OWASP Top 10, JWT/OAuth | login, permissões ou revisão de segurança | 🟢 | [jeffallan/claude-skills](https://github.com/jeffallan/claude-skills) |
| `lighthouse-95` ⭐ | Levar um site a **95+ em todas as categorias do Lighthouse**: medir→identificar a causa exata no JSON→corrigir→re-medir, com playbook de fixes e tabela de armadilhas | site com nota baixa no Lighthouse, FCP/LCP/TBT/CLS ruins | 🔧 | [aliborhothamud/lighthouse-95-skill](https://github.com/aliborhothamud/lighthouse-95-skill) ⭐ AUTORAL, MIT |
| `vercel-react-best-practices` | 70 regras de performance React/Next (Vercel Eng) | otimizar performance React/Next | 🟢 | [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) |
| `stripe-best-practices` | Integração Stripe correta (Checkout, PaymentIntents, webhooks) | aceitar pagamento no app | 🟢 | [VoltAgent](https://github.com/VoltAgent/awesome-agent-skills) |
| `webapp-testing` | Testar web app com Playwright (black-box) | testar web app de ponta a ponta | 🔧 | [VoltAgent](https://github.com/VoltAgent/awesome-agent-skills) |
| `sentry-react-sdk` / `sentry-fix-issues` | Setup do Sentry em React + corrigir erro de produção via MCP | instalar Sentry ou corrigir erro de produção | 🟢 / 🔧 | [VoltAgent](https://github.com/VoltAgent/awesome-agent-skills) |

🧩 **Plugin, não skill: [Xcode](https://developer.apple.com/xcode/)** (Apple, no marketplace oficial da Anthropic desde 06/11/2026, [PR #6338](https://github.com/anthropics/claude-plugins-official/pull/6338)). O Claude builda, roda e testa o app iOS, dirige o simulador e o iPhone (tap, swipe, digitação), lê log de build e console, renderiza preview SwiftUI e busca na documentação da Apple, sem você abrir o Xcode. Traz o MCP do Xcode (54 ferramentas no Xcode 27.2) e 16 skills da Apple (SwiftUI, acessibilidade, App Intents, xctrace…). O código vem de dentro do próprio Xcode e atualiza com ele. 🔧 Só Claude Code, no Mac.

**Quando usar:** build iOS quebrado, "roda no simulador e me mostra a tela", suíte de testes do Xcode. Serve também a apps Capacitor/React Native depois de gerar a pasta `ios/`.

```bash
sudo xcodebuild -license accept                      # se o Xcode acabou de atualizar
claude plugin install xcode@claude-plugins-official  # no Terminal; confirme o comando xcrun mostrado
sudo xcrun mcp-server enable                         # liga o acesso de agentes ao Xcode
sudo xcrun mcp-server allow-folder ~/seus-projetos --always
```

> ⚠️ **O aceite é humano:** o plugin instala rodando um comando local, e o Claude Code só aceita esse comando de uma pessoa num terminal. De dentro de uma sessão ele recusa, até com `--accept-command`.
>
> ⚠️ **Licença do Xcode pendente quebra mais que o Xcode:** `/usr/bin/python3` e `git` passam pelo `xcrun`. Um hook que chame `python3` com `onFailure: block` trava todo comando Bash até a licença ser aceita. Use caminho completo para o Python dos hooks.

🧩 **Plugin, não skill: [app-store-compliance](https://github.com/mjmirza/app-store-compliance)** (Mirza Iqbal, licença OpenRoots ORA 2.3: grátis abaixo de US$ 20 mi de receita anual). Auditoria pré-envio de app iOS e Android contra as regras de rejeição da App Store e do Google Play: 128 padrões, prazos de lei por país, plano de correção. Traz 2 skills (`app-store-compliance`, `/app-store-audit`) e um hook que bloqueia o comando de envio às lojas quando o scan acha risco crítico (`APP_STORE_GUARD_OK=1` passa por cima). 🔧 Só Claude Code.

**Quando usar:** antes de mandar um app para a App Store ou o Play, ou depois de uma rejeição na Resolution Center / Play Console.

```bash
claude plugin marketplace add mjmirza/app-store-compliance
claude plugin install app-store-compliance@app-store-compliance-marketplace
```

> ⚠️ Em Expo/React Native sem a pasta `ios/` gerada (prebuild), o scan não enxerga o lado iOS.

---

<a id="grp-fluxo"></a>
> 💡 **Vite:** `vite-patterns` — config, plugins, HMR, variável de ambiente, proxy, SSR, modo biblioteca e otimização de build. Dispara ao mexer em `vite.config` ou quando o build fica lento/quebrado. 🟢 · [affaan-m/ECC](https://github.com/affaan-m/ECC) (MIT).

## ⚙️ Fluxo de engenharia — pacote `mattpocock/skills`

Workflows de dev disciplinados, por [Matt Pocock](https://github.com/mattpocock/skills) (Total TypeScript). MIT. — 🔧 **todas precisam do Claude Code** (repo/filesystem/gh/agentes em background).

| Skill | Pra que serve | Quando usar | Onde | Fonte |
|---|---|---|---|---|
| `to-spec` | Conversa atual → spec publicada no issue tracker, sem entrevista | fechar uma discussão de feature em spec | 🔧 | [mattpocock/skills](https://github.com/mattpocock/skills) |
| `prototype` | Protótipo descartável: app de terminal (lógica/estado) ou variações de UI numa rota | validar design antes de construir | 🔧 | [mattpocock/skills](https://github.com/mattpocock/skills) |
| `diagnosing-bugs` | Loop reproduzir→minimizar→hipotetizar→instrumentar→corrigir→regressão | bug difícil, regressão de performance | 🔧 | [mattpocock/skills](https://github.com/mattpocock/skills) |
| `research` | Pesquisa em fontes primárias → Markdown citado no repo (agente em background) | verificar fatos de docs/API | 🔧 | [mattpocock/skills](https://github.com/mattpocock/skills) |
| `grilling` | Entrevista você sem dó até o plano ficar de pé | antes de construir algo grande | 🟢 | [mattpocock/skills](https://github.com/mattpocock/skills) |
| `teach` | Ensino multi-sessão com workspace de aprendizado com estado | aprender um conceito com acompanhamento | 🔧 | [mattpocock/skills](https://github.com/mattpocock/skills) |

```bash
npx skills add mattpocock/skills --skill to-spec --skill prototype --skill diagnosing-bugs --skill research --skill teach --skill grilling -g
```

---

<a id="grp-design"></a>
## 🎨 Design & UI

| Skill | Pra que serve | Quando usar | Onde | Fonte |
|---|---|---|---|---|
| `frontend-design` | Interfaces web bonitas e **não-genéricas** (foge do "cara de IA") | construir ou estilizar qualquer UI web | 🟢 | [Anthropic](https://github.com/anthropics/skills) |
| `impeccable` | **Auditor anti-AI-slop**: detecta "tells" de design gerado por IA + qualidade | auditar qualidade de uma tela | 🔧 | [pbakaus](https://github.com/pbakaus) |
| `web-design-guidelines` | **Auditora de acessibilidade & conformidade**: revisa código de UI contra 100+ regras (aria, HTML semântico, foco, teclado, forms, dark mode, i18n) | design já bom → garantir que é acessível e não constrange quem usa teclado/leitor de tela; QA antes de subir | 🟢 | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) |
| `huashu-design` | Design HTML-native: protótipos hi-fi, decks, animações, export MP4/GIF/PDF/PPTX | protótipo, deck, animação, export MP4 | 🔧 | [alchaincyf](https://github.com/alchaincyf) |
| `generate-avatar` | Avatar de bot/agente em JSON (silhueta SVG + olhos) que o motor Open Bot Avatar transforma em boneco 3D animado | criar um mascote ou avatar para um agente a partir de um hobby, papel ou objeto | 🔧 | [DominikScholz/open-bot-avatar](https://github.com/DominikScholz/open-bot-avatar) |
| `dream-loop` | Visual 3D de altíssima fidelidade em loop fechado: gera uma imagem-alvo, constrói o jogo/app/cena e um subagente crítico compara o screenshot com o alvo até bater | jogo, demo ou cena 3D (Three.js etc.) com acabamento visual muito alto | 🔧 | [achimala/dream-loop](https://github.com/achimala/dream-loop) |
| `ui-ux-pro-max` **(+6)** | Suíte que **não alucina UI**: 80 estilos, 194 paletas, 141 regras de UX, tokens, slides, banners | escolher estilo/paleta ou planejar UI | 🟢 | [nextlevelbuilder](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| `components-build` | Regras para componente React reutilizável: composição, teclado, leitor de tela, estado e tokens. A parte de estilo supõe Tailwind | criar ou revisar botão, modal, abas | 🟢 | [nolly-studio/cult-ui](https://github.com/nolly-studio/cult-ui) |
| `logo-generator` | Logos SVG (geométricos) + showcase via Gemini | gerar logo e variações de marca | 🔧 | [op7418](https://github.com/op7418) |
| `canvas-design` | Arte estática em `.png`/`.pdf` (posters, criativos) | pedir poster ou arte estática | 🟢 | [Anthropic](https://github.com/anthropics/skills) |
| `svg-design` | **Desenha logo e ícone direto em SVG** (sem gerar raster e sem API key): path, fill-rule, gradiente, máscara, ARIA, otimização — com 8 referências carregadas sob demanda | gerar ou editar logo/ícone vetorial; marca que precisa ser legível a 16px | 🟢 | [tryopendata/skills](https://github.com/tryopendata/skills) |
| `frontend-slides` | Deck HTML animado do zero **ou convertendo PPT/PPTX** pra web | converter apresentação existente, deck de talk com animação | 🔧 | [zarazhangrui](https://github.com/zarazhangrui/frontend-slides) |
| `design-lab` | Entrevista você, gera **5 variações distintas** de UI num lab temporário e devolve plano de implementação | explorar opções de design, comparar abordagens antes de escolher | 🟢 | [0xdesign](https://github.com/0xdesign/design-plugin) ⚠️ *sem licença declarada* |
| `stop-slop` | Tira a "cara de IA" de textos (remove padrões previsíveis) | escrever, editar ou revisar texto | 🟢 | [Hardik Pandya](https://hvpandya.com) |

---

<a id="grp-canva"></a>
## 🎨 Canva — plugin oficial `canva-sdks/canva-skills`

> Precisam do **conector da Canva** ligado (claude.ai → Configurações → Conectores).
> Instale pelo plugin oficial: `/plugin marketplace add canva-sdks/canva-skills` e `/plugin install canva@canva-skills`.

| Skill | Pra que serve | Quando usar | Onde |
|---|---|---|---|
| `canva-edit-design` | Edita um design com segurança: abre transação e só grava com sua aprovação | mudar texto, trocar imagem, traduzir | 🔧 |
| `canva-design-feedback` | Revisão só-leitura: hierarquia, copy, layout, legibilidade, acessibilidade | "revisa meu design" | 🔧 |
| `canva-brand-check` | Compara o design com o brand kit (cores, fontes, logo, tom) | "isso tá on brand?" | 🔧 |
| `canva-implement-feedback` | Lê os comentários do design, aplica o que é claro e marca o que precisa de decisão | aplicar comentários de revisão | 🔧 |
| `canva-resize-for-social-media` | Um design → 5 formatos sociais de uma vez (Facebook, Instagram, LinkedIn) | adaptar um post pra várias redes | 🔧 |
| `canva-bulk-create` | Uma peça por linha de planilha, preenchendo um brand template | gerar um card por produto ou evento | 🔧 |
| `canva-cli` | API REST da Canva pelo CLI `canva api` | automação com arquivos locais | 🔧 |

---

<a id="grp-motion"></a>
## 🎞️ Motion & animação

**14 skills** pra fazer a interface se mexer com critério — 10 de [Emil Kowalski](https://github.com/emilkowalski/skills) (autor do **Sonner** e do **Vaul**, MIT) 3 de [Raphael Salaja](https://github.com/raphaelsalaja/skill) e 1 de [ibelick](https://github.com/ibelick/skills) (MIT). — 🟢 **todas instrução pura** (rodam em qualquer Claude)

> ⚠️ **Este é o grupo com mais risco de rota ambígua do catálogo.** São muitas skills plausíveis pro mesmo pedido "anima essa UI". Use a régua da última coluna pra escolher — e se você já tem `gsap-*` ou o `impeccable` instalados, saiba que eles também disputam essa faixa.

| Skill | Pra que serve | Quando usar | Onde | Fonte |
|---|---|---|---|---|
| `animate` | **O construtor (web).** Decide na ordem que importa: deve animar? qual propósito? ferramenta mais barata, propriedades, curva e duração, como interrompe e como sai — e escreve o código já com `prefers-reduced-motion`. Às vezes devolve **zero linha** | construir animação ou micro-interação **na web** | 🟢 | [emilkowalski](https://github.com/emilkowalski/skills) |
| `animate-expo` | **O construtor (React Native / Expo).** Decide em que thread roda, quais propriedades não re-disparam layout, spring × timing, como o gesto entrega velocidade e como degrada em aparelho fraco. Escreve com Reanimated, Gesture Handler, Expo Router e expo-haptics | animar em app Expo: sheet, swipe, transição de rota, háptico, "trava no celular" | 🟢 | [emilkowalski](https://github.com/emilkowalski/skills) |
| `apple-design` | O jeito Apple de interface e **movimento físico** traduzido pra web: spring, gesto, drag/swipe/sheet, momentum, transição interrompível, material translúcido, tipografia ótica | UI dirigida a gesto, spring, bottom-sheet, "quero que pareça iOS" | 🟢 | [emilkowalski](https://github.com/emilkowalski/skills) |
| `emil-design-eng` | A **filosofia** por trás do polimento: design de componente, decisão de animação e os detalhes invisíveis que fazem software parecer bom | construir ou revisar UI com barra alta de acabamento | 🟢 | [emilkowalski](https://github.com/emilkowalski/skills) |
| `review-animations` | **Code review de animação** contra uma barra alta de craft — sinaliza por padrão, não elogia | revisar **um diff** que mexeu em motion | 🟢 | [emilkowalski](https://github.com/emilkowalski/skills) |
| `improve-animations` | Audita **a base inteira** de motion como consultor sênior e devolve plano priorizado pra outro agente executar. Read-only | querer roadmap de motion, não review de um diff | 🟢 | [emilkowalski](https://github.com/emilkowalski/skills) |
| `find-animation-opportunities` | Varre a UI atrás do que **não anima e deveria** — e rejeita o que não deve animar. Propõe com valores exatos, sem implementar | "o que dá pra animar aqui?", "deixa isso mais vivo" | 🟢 | [emilkowalski](https://github.com/emilkowalski/skills) |
| `animation-vocabulary` | **Glossário reverso**: descrição vaga vira o termo exato ("aquele efeito elástico do scroll do iOS" → *rubber-banding*) | não saber o nome do efeito pra pedir ou promptar | 🟢 | [emilkowalski](https://github.com/emilkowalski/skills) |
| `pick-ui-library` | Escolhe a lib certa pra tarefa de frontend numa lista curada e opinativa (números, OTP, gráfico, command menu, virtual list) | "qual biblioteca eu uso pra X?" | 🟢 | [emilkowalski](https://github.com/emilkowalski/skills) |
| `ask-sonner` | Guia do **Sonner** (lib de toast): ligar o Toaster, escolher o `toast()` certo, promise e loading, atualizar, dispensar, estilizar, tema, posição | toast que não aparece, aparece duas vezes, perde o estilo ou fica atrás do modal | 🟢 | [emilkowalski](https://github.com/emilkowalski/skills) |
| `12-principles-of-animation` | Audita movimento contra os **12 princípios da Disney** adaptados pra web; devolve achados em `arquivo:linha` | conferir se o movimento parece natural e orgânico | 🟢 | [raphaelsalaja](https://github.com/raphaelsalaja/skill) ⚠️ *sem licença declarada* |
| `mastering-animate-presence` | Audita código **Motion/Framer Motion** contra as boas práticas de `AnimatePresence` | animação de **saída** não roda, modal some sem transição | 🟢 | [raphaelsalaja](https://github.com/raphaelsalaja/skill) ⚠️ *sem licença declarada* |
| `pseudo-elements` | Audita CSS de **pseudo-elementos** (`::before`/`::after`/`::backdrop`) e o uso da **View Transitions API** | efeito de hover, camada decorativa, transição de página | 🟢 | [raphaelsalaja](https://github.com/raphaelsalaja/skill) ⚠️ *sem licença declarada* |
| `fixing-motion-performance` | Acha o que faz a animação **engasgar** e mostra linha, motivo e conserto, sem trocar a biblioteca | animação travando, rolagem pesada | 🟢 | [ibelick/skills](https://github.com/ibelick/skills) |

```bash
npx skills add emilkowalski/skills --skill animate      # troque pelo nome da skill
npx skills add https://github.com/raphaelsalaja/skill --skill 12-principles-of-animation
```

---

<a id="grp-taste"></a>
## 🎨 Taste & direções de estilo

**6 skills** de *gosto*, por [Leon Lin](https://github.com/Leonxlnx) (MIT). A diferença pro grupo de Design acima: em vez de **auditar depois**, elas **injetam uma direção estética antes** de você construir. — 🟢 **todas instrução pura**

> 🔀 **O repo mudou em outubro/2026.** A versão "com dials" e as 5 direções fechadas foram pro [`Leonxlnx/taste-skill-classics`](https://github.com/Leonxlnx/taste-skill-classics). O [`taste-skill`](https://github.com/Leonxlnx/taste-skill) principal virou a **v2**: um pipeline que sorteia direção de arte, testa a página num navegador real e busca fotos em acervos abertos. **Esta curadoria fica com a versão com dials:** no [teste cego publicado pelo próprio autor](https://github.com/Leonxlnx/taste-skill/blob/main/skills/taste-skill/references/research.md), a v2 ficou abaixo ou empatada com *não usar skill nenhuma* nas 5 rodadas.
> 🔒 **No classics, as 6 só rodam por comando** (`/minimalist-ui`, `/gpt-taste`…): decisão do autor pra elas não dispararem sozinhas. Peça pelo nome quando já souber o visual.
> ⚠️ **Nome × pasta:** no upstream o nome da pasta **diverge do `name:` do frontmatter**. Os nomes abaixo são os do frontmatter (que é o que vale); a pasta original está entre parênteses.

| Skill | Pra que serve | Quando usar | Onde | Fonte |
|---|---|---|---|---|
| `design-taste-frontend-v2-experimental` *(taste-skill-v2-experimental)* | **A principal, com dials.** Anti-slop pra landing, portfólio e redesign: lê o brief, infere a direção certa e entrega interface que não parece template. Audit-first em redesign | "faz uma landing que não pareça template", redesign de página | 🟢 | [taste-skill-classics](https://github.com/Leonxlnx/taste-skill-classics) |
| `high-end-visual-design` *(soft-skill)* | Design de **agência cara**: define fonte, spacing, sombra, estrutura de card e animação que fazem o site parecer caro — e **bloqueia os defaults** que dão cara de IA barata | "quero que pareça premium", site institucional de marca | 🟢 | [taste-skill-classics](https://github.com/Leonxlnx/taste-skill-classics) |
| `minimalist-ui` *(minimalist-skill)* | Direção **editorial minimalista**: monocromático quente, contraste tipográfico, bento flat, pastel discreto. Sem gradiente, sem sombra pesada, com `prefers-reduced-motion` | blog, documentação, página de manifesto | 🟢 | [taste-skill-classics](https://github.com/Leonxlnx/taste-skill-classics) |
| `industrial-brutalist-ui` *(brutalist-skill)* | Direção **brutalista**: print suíço + terminal militar, grid rígido, contraste extremo de escala tipográfica, degradação analógica | dashboard denso, portfólio cru, "cara de documento vazado" | 🟢 | [taste-skill-classics](https://github.com/Leonxlnx/taste-skill-classics) |
| `gpt-taste` *(gpt-tasteskill)* | UX/UI com **GSAP pesado**: randomização de layout, estrutura AIDA, tipografia editorial larga, bento sem gap, ScrollTrigger com pin/stack/scrub — e todo movimento respeita `prefers-reduced-motion` | landing com scroll cinematográfico | 🟢 | [taste-skill-classics](https://github.com/Leonxlnx/taste-skill-classics) |
| `stitch-design-taste` *(stitch-skill)* | Gera um **`DESIGN.md`** semântico (tipografia estrita, cor calibrada, layout assimétrico, micro-movimento) pra alimentar um agente. Feita pro Google Stitch, mas o arquivo serve a qualquer um | querer um contrato de design em arquivo que o agente siga | 🟢 | [taste-skill-classics](https://github.com/Leonxlnx/taste-skill-classics) |

---

<a id="grp-diagramas"></a>
## 📐 Diagramas & explicadores

**2 skills** pra quando o entregável é uma figura. A pergunta que separa as duas: é um **diagrama pra apresentar** (o caso comum) ou uma **peça-herói** que explica um conceito como um objeto físico?

| Skill | Pra que serve | Quando usar | Onde | Fonte |
|---|---|---|---|---|
| `diagram-design` | **Diagrama editorial pronto pra apresentar**, com a sua marca, num único HTML+SVG. São 45 tipos (arquitetura, fluxograma, sequência, ER, swimlane, matriz 2×2, waterfall, medallion, Sankey, Wardley, service blueprint, Gantt…), com limite de complexidade (até 9 nós), checklist anti-slop, perfis de marca e redesenho de `.drawio`/Mermaid/Excalidraw. Exporta SVG e PNG | "faz um diagrama pra apresentação", arquitetura pro deck ou pra doc, ponte orçado × realizado, "deixa esse mermaid apresentável" | 🔧 | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) |
| `anatomy` | **Explica um conceito técnico como uma máquina isométrica de verdade**: um cache que pula trabalho vira uma fechadura de pinos que só gira quando todos batem. Peças sólidas, legenda, leitura ao vivo e motion calmo. Sai como HTML, SVG, componente React, PNG ou pôster A4 em PDF | peça-herói pra post, capa de artigo ou pôster — leva horas, não minutos | 🔧 | [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) |

> ⚠️ **Se instalar as duas:** a description da `anatomy` também puxa "figura explicativa pra documentação", então ela disputa o pedido com a `diagram-design`. Vale deixar a `anatomy` só por comando (`disable-model-invocation: true` no frontmatter). E o fluxo de "publicar na galeria" da `anatomy` abre um **PR público com o seu prompt** — não use com conteúdo confidencial.
> 💡 **`diagram-design`:** o PNG sai via Playwright (Python + Chromium), e o HTML gerado carrega Google Fonts ao abrir (há modo offline). Os comandos do plugin incluem um `/doctor`, que colide com o comando nativo do Claude Code — instalando como skill, você pede "roda o doctor do diagram-design" em linguagem natural.

---

<a id="grp-marketing"></a>
## 📣 Marketing — pacote `coreyhaines31/marketingskills`
48 skills de marketing de verdade (MIT, por [Corey Haines](https://github.com/coreyhaines31/marketingskills)). — 🟢 **todas instrução pura** (rodam em qualquer Claude)

**🎯 Conversão & retenção**
| Skill | O que faz | Quando usar |
|---|---|---|
| `cro` | Otimiza a conversão de uma página/formulário | página que não converte |
| `onboarding` | Ativação pós-cadastro (aha moment, time-to-value) | usuário cadastra mas não usa |
| `paywalls` | Paywall, upsell e feature-gate dentro do app | converter free em pago no app |

**✍️ Copy & conteúdo**
| Skill | O que faz | Quando usar |
|---|---|---|
| `copywriting` | Copy de páginas (home, landing, pricing) | escrever ou melhorar copy de página |
| `social` | Conteúdo social (IG/TikTok/X/LinkedIn) + repurpose | decidir o que postar, repurpose |
| `image` | Imagens de marketing (heroes, social, mockups) | gerar imagem ou criativo visual |
| `content-strategy` | Plano de conteúdo: tópicos e calendário | planejar pautas e calendário |
| `emails` | Sequências de e-mail (welcome, nurture, drip) | montar sequência de e-mail |
| `cold-email` | Cold email B2B + follow-ups | prospecção por e-mail |

**🔎 SEO & descoberta**
| Skill | O que faz | Quando usar |
|---|---|---|
| `seo-audit` | Auditoria de SEO técnico e on-page | site não ranqueia, tráfego caiu |
| `ai-seo` | Ser citado por LLMs / aparecer no AI search (ChatGPT, Perplexity) | aparecer no ChatGPT/Perplexity |
| `schema` | Schema markup / dados estruturados (rich snippets) | rich snippets, SEO local |
| `competitors` | Páginas "vs" / alternativa (comparação) | página de comparação, battle card |
| `competitor-profiling` | Dossiê de concorrentes a partir da URL | pesquisar concorrentes a partir de URLs |
| `aso` | Otimização de ficha na App Store / Play | melhorar ficha do app nas lojas |

**📣 Ads & 📊 medição**
| Skill | O que faz | Quando usar |
|---|---|---|
| `ads` | Estratégia de campanha paga (Google/Meta/LinkedIn) | planejar campanha paga |
| `ad-creative` | Gera e itera criativos de anúncio em escala | gerar variações de anúncio |
| `analytics` | Setup e auditoria de tracking (GA4, eventos, UTM) | definir eventos, UTM, medição |

**🔁 Growth**
| Skill | O que faz | Quando usar |
|---|---|---|
| `referrals` | Programa de indicação / afiliado / boca-a-boca | criar loop de indicação |
| `community-marketing` | Comunidade (Discord/grupo) como motor de growth | usar comunidade como motor de growth |

**🧠 Estratégia & 🤝 vendas**
| Skill | O que faz | Quando usar |
|---|---|---|
| `marketing-psychology` | Gatilhos psicológicos e vieses (persuasão, social proof) | aplicar persuasão e social proof |
| `marketing-plan` | Plano de marketing completo (framework AARRR) | montar plano de marketing/GTM |
| `offers` | Desenha a oferta (garantia, bônus, urgência) | oferta que não converte |
| `launch` | Plano de lançamento (Product Hunt, waitlist) | lançar ou anunciar um produto |
| `customer-research` | Pesquisa de cliente (ICP, JTBD, VOC, personas) | entrevistas, review mining, personas |
| `prospecting` | Monta lista de prospects (B2B / local) | montar lista de leads |
| `sales-enablement` | Pitch decks, one-pager, tratamento de objeções | criar material de vendas |

**➕ Também neste pacote (21)**
| Skill | O que faz | Quando usar |
|---|---|---|
| `product-marketing` | Cria o arquivo de contexto (produto, público, posicionamento) que as outras do pacote leem | antes de usar qualquer outra do pacote |
| `marketing-ideas` | 139 ideias de marketing para software, em 17 categorias | sem ideia do que tentar |
| `marketing-council` | Conselho simulado de marqueteiros famosos opinando no seu plano | quer opiniões que discordem entre si |
| `marketing-loops` | Rotinas de marketing que um agente repete toda semana ou por gatilho | transformar tarefa avulsa em rotina |
| `ab-testing` | Desenha o teste antes de rodar: hipótese, métrica e tamanho de amostra | "vale testar duas versões?" |
| `attribution` | Compara modelos de atribuição para dizer que esforço trouxe a conversão | "de onde veio esse cliente?" |
| `signup` | Corta atrito do cadastro, campo a campo | muita gente larga o cadastro no meio |
| `popups` | Popup, modal e barra que convertem sem irritar | capturar e-mail ou avisar oferta |
| `churn-prevention` | Fluxo de cancelamento, cobrança que falhou e campanha de volta | cliente cancelando |
| `lead-magnets` | Escolhe o que dar de graça em troca do e-mail | montar lista de contatos |
| `free-tools` | Ferramenta grátis como canal de aquisição | calculadora ou gerador para atrair gente |
| `copy-editing` | Melhora um texto pronto em 7 passadas, sem reescrever | o texto existe e está fraco |
| `programmatic-seo` | Páginas de SEO em escala, com dado próprio e sem spam | muitas buscas parecidas para cobrir |
| `site-architecture` | Hierarquia de páginas, menu, URLs e links internos | organizar ou reorganizar um site |
| `directory-submissions` | Lista e controle de envio para diretórios de produto | lançamento, primeiros links |
| `public-relations` | Imprensa espontânea: aproveitar notícia, pauta e contato com jornalista | aparecer na mídia sem pagar anúncio |
| `influencer-marketing` | Parceria com criador do lado de quem paga: tipo, tamanho e acordo | contratar criador de conteúdo |
| `co-marketing` | Acha e pontua empresas para campanha em conjunto | dividir público com outra marca |
| `revops` | Etapas do lead e passagem do marketing para vendas | lead se perde entre os times |
| `sms` | Programa de SMS: quando ganha do e-mail e quando perde | carrinho abandonado, aviso de pedido |
| `video` | Compara as formas de fazer vídeo de marketing e as ferramentas. Não gera o vídeo | escolher o caminho antes de produzir |

🧩 **Plugin, não skill: [social-media-skills](https://github.com/social-media-skills/skills)** (Frank Heijdenrijk, MIT). **106 skills** de social media: estratégia, escrita por formato (carrossel, thread, roteiro de Reel e TikTok, legenda), vídeo e imagem com ferramentas de IA (Kling, Veo 3, Runway, HeyGen, Suno, CapCut, Canva), crescimento por plataforma (Instagram, TikTok, LinkedIn, Pinterest, Threads, X, YouTube, Facebook), publicação e análise. Instrução pura. 🟢

**Quando usar:** playbook de uma plataforma específica, prompt para uma ferramenta de IA de vídeo, imagem ou música, calendário e lote de conteúdo. Para estratégia e copy de growth, o pacote do Corey Haines acima continua sendo o ponto de partida.

**Instalar:**
```
/plugin marketplace add social-media-skills/skills
/plugin install social-media-skills@social-media-skills
```

---

<a id="grp-redes"></a>
## 📱 Redes sociais — pacote `blacktwist/social-media-skills`
14 skills para planejar, escrever e medir posts, por [BlackTwist](https://github.com/blacktwist/social-media-skills) (MIT). — 🟢 **todas instrução pura**

| Skill | O que faz | Quando usar |
|---|---|---|
| `social-media-context-sms` | Grava quem você é, para quem escreve e como soa; as outras 13 leem isso | primeiro uso do pacote |
| `content-strategy-sms` | Pilares, temas e mistura de formatos | "não sei o que postar" |
| `platform-strategy-sms` | Tática por rede: LinkedIn, X, Threads, Bluesky | escolher onde focar |
| `content-calendar-sms` | Frequência, horários e produção em lote | montar o calendário |
| `post-writer-sms` | Post avulso no formato de cada rede | escrever um post |
| `thread-writer-sms` | Thread ou série com começo, meio e fim | assunto longo demais para um post |
| `carousel-writer-sms` | Texto do carrossel, slide a slide | carrossel, antes do design |
| `caption-writer-sms` | Legenda para foto e vídeo | a arte está pronta |
| `hook-writer-sms` | Só a primeira linha | ninguém passa do começo |
| `content-repurposer-sms` | Um conteúdo vira vários formatos | reaproveitar vídeo ou newsletter |
| `performance-analyzer-sms` | Lê as métricas de cada post | "por que esse não rendeu?" |
| `content-pattern-analyzer-sms` | Acha tema, formato e horário que funcionam | decidir o que parar de fazer |
| `audience-growth-tracker-sms` | Explica a subida e a queda de seguidores | "por que perdi gente?" |
| `optimization-advisor-sms` | Junta tudo e aponta a próxima ação | "e agora?" |

```bash
npx skills add blacktwist/social-media-skills --skill post-writer-sms   # troque pelo nome da skill
```

> 💡 As de análise citam a ferramenta do autor, mas funcionam com os números que você colar na conversa.

---

<a id="grp-produto"></a>
## 📋 Produto & PM — pacote `phuryn/pm-skills`
Metodologia de produto (MIT, por [Paweł Huryn / Product Compass](https://github.com/phuryn/pm-skills)). — 🟢 **todas instrução pura** (rodam em qualquer Claude)

**⚙️ Execução**
| Skill | O que faz | Quando usar |
|---|---|---|
| `create-prd` | PRD com template de 8 seções (problema → release) | escrever o PRD de uma feature |
| `sprint-plan` | Plano de sprint: capacidade, seleção, dependências, riscos | planejar a sprint |
| `retro` | Retrospectiva estruturada com action items e donos | rodar a retrospectiva do time |
| `brainstorm-okrs` | OKRs de time alinhados à estratégia da empresa | definir OKRs do trimestre |
| `outcome-roadmap` | Converte roadmap de outputs em outcomes | tornar o roadmap estratégico |
| `prioritization-frameworks` | 9 frameworks (RICE, ICE, Kano, MoSCoW…) com fórmulas | decidir o que priorizar |
| `pre-mortem` | Análise de risco pré-launch (Tigers / Paper Tigers / Elephants) | mapear o que pode dar errado |
| `stakeholder-map` | Grade poder × interesse + plano de comunicação | alinhar stakeholders de um projeto |

**🔍 Discovery**
| Skill | O que faz | Quando usar |
|---|---|---|
| `opportunity-solution-tree` | OST (Teresa Torres): outcome → oportunidades → soluções | estruturar discovery de produto |
| `brainstorm-experiments-new` | Experimentos lean / pretotypes pra produto novo | validar ideia antes de construir |
| `identify-assumptions-new` | Mapeia premissas arriscadas (8 categorias) | avaliar risco de ideia nova |
| `customer-journey-map` | Jornada ponta-a-ponta: etapas, emoções, fricções | mapear experiência, melhorar onboarding |

**🧭 Estratégia**
| Skill | O que faz | Quando usar |
|---|---|---|
| `lean-canvas` | Lean Canvas completo (problema → receita) | modelar hipótese de negócio |
| `value-proposition` | Proposta de valor em 6 partes (JTBD) | articular por que escolher seu produto |
| `market-sizing` | TAM / SAM / SOM (top-down + bottom-up) | dimensionar mercado pra pitch |
| `beachhead-segment` | Escolhe o 1º segmento de mercado a atacar | escolher primeiro mercado a atacar |
| `north-star-metric` | Define a North Star + métricas de input | decidir o que medir |
| `growth-loops` | Desenha flywheels (viral, usage, UGC, referral) | desenhar mecanismo de crescimento |
| `product-name` | 5 nomes com rationale (naming/rebranding) | naming ou rebranding |

**📊 Análise & entrega**
| Skill | O que faz | Quando usar |
|---|---|---|
| `cohort-analysis` | Retenção por coorte, adoção de feature, churn | analisar retenção e churn |
| `intended-vs-implemented` | Audita o gap entre o que a spec diz e o que o código faz | auditar app construído por IA |
| `shipping-artifacts` | Doc mínima pra um app AI-built ser revisável/auditável | preparar handoff ou auditoria |
| `privacy-policy` | Rascunho de política de privacidade (LGPD/GDPR) | compliance pras lojas de app |

**➕ Mais execução**
| Skill | O que faz | Quando usar |
|---|---|---|
| `user-stories` | Quebra uma feature em "Como X, quero Y, para Z" | preparar o backlog |
| `job-stories` | Mesma quebra, a partir da situação: "Quando X, quero Y" | o contexto importa mais que o papel |
| `wwas` | Item de backlog em Por quê, O quê e Aceite | ligar cada tarefa ao objetivo |
| `test-scenarios` | Roteiro de teste manual a partir da user story | antes de entregar a feature |
| `release-notes` | Transforma commits ou PRD em nota de versão para o usuário | publicar uma versão |
| `summarize-meeting` | Transcrição vira ata com decisões e responsáveis | depois da reunião |
| `dummy-dataset` | Dados falsos e plausíveis em CSV, JSON ou SQL | demonstração ou teste |
| `strategy-red-team` | Acha as afirmações que derrubam o plano se forem falsas | antes de aprovar uma estratégia |

**➕ Mais discovery**
| Skill | O que faz | Quando usar |
|---|---|---|
| `brainstorm-ideas-new` | Ideias para produto novo por três olhares: PM, design e engenharia | começo de produto |
| `brainstorm-ideas-existing` | 15 ideias de feature para produto que já está no ar | próximo passo do produto |
| `brainstorm-experiments-existing` | Experimentos baratos para produto no ar, com métrica e limite | validar antes de construir |
| `identify-assumptions-existing` | Premissas arriscadas de uma feature em produto existente | antes de investir na feature |
| `prioritize-assumptions` | Ordena premissas por impacto e risco | muitas dúvidas, pouco tempo |
| `prioritize-features` | Escolhe as 5 principais de uma lista de ideias | backlog cheio |
| `analyze-feature-requests` | Agrupa pedidos de usuário por tema | pedido chegando de todo lado |
| `interview-script` | Roteiro de entrevista com usuário | antes de falar com gente |
| `summarize-interview` | Ficha padrão de uma entrevista transcrita | depois da entrevista |
| `metrics-dashboard` | Define as métricas de um painel de produto | "o que eu acompanho?" |

**➕ Mais estratégia e mercado**
| Skill | O que faz | Quando usar |
|---|---|---|
| `product-strategy` | Estratégia em 9 blocos | definir o rumo do produto |
| `product-vision` | De 3 a 5 versões da visão, com a melhor escolhida | falta uma frase que una o time |
| `startup-canvas` | Estratégia mais custo e receita, para produto novo | ideia no começo |
| `monetization-strategy` | De 3 a 5 modelos de receita comparados | "como isso ganha dinheiro?" |
| `swot-analysis` | SWOT com o cruzamento dos quadrantes | retrato rápido da situação |
| `pestle-analysis` | Política, economia, sociedade, tecnologia, lei e ambiente | entrar em mercado novo |
| `porters-five-forces` | Atratividade de um setor | "vale entrar nesse mercado?" |
| `ansoff-matrix` | Opções de crescimento por produto e mercado | decidir por onde crescer |
| `gtm-strategy` | Plano de lançamento: canais, mensagem, métricas e datas | preparar o lançamento |
| `gtm-motions` | Dá nota a 7 formas de aquisição | escolher o canal principal |
| `ideal-customer-profile` | Perfil do cliente ideal a partir de pesquisa | já existe dado de cliente |
| `competitor-analysis` | Acha e compara 5 concorrentes diretos | conhecer o mercado |
| `competitive-battlecard` | Ficha de venda contra um concorrente | o cliente citou o rival |
| `positioning-ideas` | Cinco posicionamentos alternativos | produto parecido com todos |
| `value-prop-statements` | Frases de proposta de valor por público | a proposta existe e falta a frase |

**➕ Mais análise, pesquisa e documentos**
| Skill | O que faz | Quando usar |
|---|---|---|
| `market-segments` | De 3 a 5 segmentos de mercado, com tamanho | escolher para quem vender |
| `user-segmentation` | Agrupa quem já usa pelo comportamento | entender a base atual |
| `user-personas` | 3 personas a partir de dados reais | pesquisa pronta na mão |
| `sentiment-analysis` | Lê muito feedback e resume por público | avaliações de loja, respostas de pesquisa |
| `ab-test-analysis` | Lê o resultado do teste e diz se dá para concluir | o teste terminou |
| `sql-queries` | Pergunta de negócio vira SQL | consultar o banco |
| `draft-nda` | Rascunho de acordo de sigilo. Revise com advogado | antes de abrir informação |
| `grammar-check` | Acha erro de gramática, lógica e fluxo | revisar texto importante |
| `review-resume` | Revisa currículo de Product Manager | vaga de PM |

---

<a id="grp-produtividade"></a>
## 🧠 Produtividade de founder — pacote `alirezarezvani/claude-skills`

Núcleo de produtividade solo garimpado de um mega-repo (MIT, por [Alireza Rezvani](https://github.com/alirezarezvani/claude-skills)). — 🔧 **todas têm scripts Python, mas stdlib-only (zero `pip install`)** — rodam no Claude Code e portam bem.

| Skill | O que faz | Quando usar |
|---|---|---|
| `capture` | Brain-dump caótico → sistema acionável (Projetos/Ideias · Tarefas · Conexões) sem perder nada | despejar um monte de ideias soltas de uma vez |
| `weekly-review` | Weekly review GTD (David Allen): fecha loops, audita projetos parados, pontua compromissos 0-100 | rodar a revisão semanal, voltar ao sistema confiável |
| `deep-work` | Planeja dia de foco + time-blocking energy-first, teto de 4h de trabalho profundo, log de sessões | planejar horas de foco, proteger o deep work |
| `roast` | Painel adversarial de 5 ângulos destrói uma ideia → veredito GO/RESHAPE/KILL + teste mais barato | estressar/validar uma ideia antes de construir |
| `meetings` | Gate anti-reunião: precifica em $ (ASYNC/NOT-READY/MEET), agenda decision-first, action items com dono | decidir se a reunião vale, transformar notas em tarefas |
| `reflect` | Zoom-out no meio da conversa: reavalia direção, premissas e viés em 5 dimensões | "dá um passo atrás", sanity check, sair do modo-detalhe |
| `handoff` | Compacta a conversa num doc de handoff (redige segredos) pra outro agente/sessão pegar | trocar de máquina, encerrar o dia no meio da tarefa |

```bash
npx skills add alirezarezvani/claude-skills
```

---

<a id="grp-tokens"></a>
## 🦴 Economia de tokens — pacote `JuliusBrussee/caveman`

Faz o agente responder em "caveman speak": corta artigo, filler e pleonasmo, mantendo 100% da substância técnica — código, comandos, nomes de API, mensagens de erro e números ficam **verbatim** (MIT, por [Julius Brussee](https://github.com/JuliusBrussee/caveman)). O autor mede −65% de tokens de output em prosa e −8,5% numa run agêntica completa, e publica um `docs/HONEST-NUMBERS.md` com os casos em que o modo **não** compensa. Preserva o idioma de quem escreve — se você escreve em PT, ele responde em PT.

| Skill | O que faz | Quando usar | Onde |
|---|---|---|:-:|
| `caveman` | O núcleo: 6 níveis de compressão (`lite` · `full` · `ultra` + `wenyan-*`, chinês clássico). Desliga sozinho em aviso de segurança, confirmação de ação irreversível e sequência multi-passo que ficaria ambígua comprimida | sessão longa comendo contexto, cortar custo de output, "seja breve" | 🟢 |
| `caveman-help` | Cartão de referência dos modos e comandos. One-shot, não persiste nada | esqueceu qual nível faz o quê | 🟢 |
| `caveman-commit` | Commit em Conventional Commits: assunto ≤50 chars, imperativo, corpo só quando o "porquê" não é óbvio | gerar mensagem de commit | 🟢 |
| `caveman-review` | Code review de uma linha por achado — `L<linha>: problema. fix.` — com severidade 🔴 bug · 🟡 risco · 🔵 nit · ❓ dúvida | revisar PR/diff sem enrolação | 🟢 |
| `caveman-compress` | Comprime arquivos de **memória** (CLAUDE.md, todos, preferências) pra economizar token de *input* — o resto do pacote economiza *output*. Backup legível fica fora da árvore do projeto | CLAUDE.md engordando a cada sessão | 🔧 |
| `cavecrew` | Três subagentes que devolvem output comprimido (achar código · editar 1-2 arquivos · revisar diff): o tool-result que volta pro contexto principal fica ~60% menor | delegar sem estourar o contexto | 🔧 |
| `caveman-stats` | Tokens reais da sessão e economia estimada, lidos do log do Claude Code — inclui o custo das regras injetadas e o saldo líquido | conferir se está de fato valendo a pena | 🔧 |

```bash
# tudo: detecta seus agentes e instala plugin + hooks + statusline
npx -y github:JuliusBrussee/caveman

# só o plugin do Claude Code, sem hooks
claude plugin marketplace add JuliusBrussee/caveman && claude plugin install caveman@caveman
```

> ⚠️ **Repare que os hooks ligam o modo sozinho.** A instalação completa adiciona um hook de `SessionStart` que ativa o nível `full` em toda sessão e todo projeto, e um de `UserPromptSubmit` que reinjeta as regras a cada turno (~1.250 tokens de *input* por turno, pela conta do próprio autor). Em sessão de respostas curtas isso fica **net-negativo** — e, pra crédito dele, o `/caveman-stats` fala isso na sua cara em vez de esconder atrás do número bruto de economia. Se você prefere opt-in, instale com `--minimal` e chame `/caveman` só quando quiser.

<a id="tokeneconomizer"></a>
🧩 **Plugin, não skill: [TokenEconomizer](https://github.com/microsoft/TokenEconomizer)** (Microsoft Research + UC Berkeley, Apache-2.0). Aprende com as sessões que o agente já rodou num repositório e corta desperdício nas seguintes. Três mecanismos, cada um com chave própria:

| Mecanismo | O que faz | Padrão |
|---|---|---|
| Loop guard | Turno repetindo as mesmas falhas → um modelo-juiz confere se travou e manda redirecionamento. Nunca para o turno sozinho | ligado |
| Corte de ferramentas | Tira das próximas sessões a ferramenta sem uso por várias sessões; um comando devolve | ligado |
| Micro-skills | Aprende fatos do repo (o comando de teste que funciona, o build que roda antes) e injeta no início da sessão | desligado |

O artigo mede **18,4–30,9% de custo médio menor** no SWE-Bench, em 5 combinações de agente e modelo. Claude Code (testado de 2.1.300 a 2.1.310), Codex, Copilot CLI e Pi. 🔧 Precisa de Python 3.10+.

```bash
git clone https://github.com/microsoft/TokenEconomizer.git
claude plugin marketplace add "$PWD/TokenEconomizer"
claude plugin install tokeneconomizer@tokeneconomizer
```

> ⚠️ **Comece com o corte em modo proposta:** integração que você só chama no fim de certas tarefas (Slack, Notion) entra na conta de "sem uso". `/tokeneconomizer:config set toolprune=propose --global` só propõe; `toolprune apply` aplica.
>
> ⚠️ **Windows:** os hooks rodam pelo `sh` do Git. Se `python3` no PATH for o atalho da Microsoft Store, cada hook perde ~1 s; aponte o Python real com `TE_PYTHON`.
>
> ⚠️ **CLI atualizado antes de instalar:** um Claude Code antigo (2.1.220) regravou o `settings.json` e apagou uma chave de hook que não conhecia. E deixe o clone no lugar: o plugin roda a partir dele.

---

<a id="grp-enxuto"></a>
## ✂️ Código enxuto — `DietrichGebert/ponytail`

A gêmea de código da `caveman`: a caveman enxuga a **prosa**, a ponytail enxuga o **código**. **2 de 6 skills**, por [DietrichGebert](https://github.com/DietrichGebert/ponytail) (MIT).

| Skill | Pra que serve | Quando usar | Onde | Fonte |
|---|---|---|---|---|
| `ponytail` | Modo **"dev sênior preguiçoso"**: a menor mudança que resolve por completo, reusa o que já existe, prefere stdlib a dependência nova e nunca corta validação nem segurança. Fecha toda resposta com **o que pulou, o que não checou e o risco** | `/ponytail [lite\|full\|ultra]`, "faz o mais simples", "tá over-engineered" | 🟢 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| `ponytail-debt` | Lista todo comentário `shortcut:` que a ponytail deixou pra depois: o livro-razão da dívida consciente | "o que ficou de atalho nesse repo?" | 🔧 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |

> ⚠️ **Plugin × skill solta:** o plugin oficial instala hooks que ligam o modo em **toda** sessão e injetam as regras em todo subagente. Instalando só as skills, ela fica opt-in (`/ponytail`). Os números do README (−53% de código, −26% de custo) foram medidos com o plugin inteiro — não espere o mesmo da skill solta.
> 📊 **A distribuição, não só a média:** no [benchmark de 07/10 do próprio autor](https://github.com/DietrichGebert/ponytail/blob/main/benchmarks/results/2026-10-07-agentic.md), ela pega **mais** bug injetado no total (66% × 46% sem skill), porque escreve teste onde a lógica pede (98% × 68%). Mas, onde já existe teste, o dela é mais raso (pega 69% × 77%).
> 💡 Ficaram fora desta curadoria: `ponytail-review` (já há rotas demais pra revisar diff), `ponytail-audit`, `ponytail-gain` e `ponytail-help`.

---

<a id="grp-video"></a>
## 🎬 Vídeo — pacote `remotion-dev/skills`
Vídeo programático em React (14 skills, por [Remotion](https://github.com/remotion-dev/skills)). Reels, ads, vídeos data-driven. — 🔧 **todas precisam de ambiente** (Node/render → Claude Code)

| Skill | O que faz | Quando usar |
|---|---|---|
| `remotion-best-practices` | Guarda-chuva — puxa as outras quando não se sabe qual usar | vídeo em Remotion sem saber qual skill |
| `remotion-create` | Cria um projeto/composition de vídeo novo | começar projeto de vídeo |
| `remotion-markup` | Markup React pro vídeo (animação, layout, tipografia, áudio, timing) | escrever/animar a composition |
| `remotion-render` | Renderiza em vídeo (MP4) ou frame (still) | exportar vídeo ou frame |
| `remotion-captions` | Legendas/subtítulos animados (estilo Reels) | pôr legenda no vídeo |
| `remotion-interactivity` | Deixa o vídeo editável/paramétrico no Studio | vídeo paramétrico ou editável |
| `remotion-saas` | Arquitetura de apps/produtos com Remotion embutido | feature de vídeo dentro de um app |
| `remotion-studio` | Abre a prévia do vídeo no Remotion Studio | ver o vídeo antes de exportar |
| `remotion-maps` | Mapa animado dentro do vídeo | rota, viagem, localização |
| `remotion-multimedia` | Lê e converte mídia dentro de um projeto Remotion | mexer em vídeo ou áudio no projeto |
| `remotion-docs` | Busca na documentação oficial | dúvida de API ou componente |
| `remotion-upgrade` | Atualiza o Remotion e os pacotes ligados a ele | projeto em versão antiga |
| `remotion-license` | Explica a licença e quando ela é paga | antes de uso comercial |
| `mediabunny` | Multimídia no browser (cortar, aparar, metadata de vídeo/áudio) | manipular mídia no navegador |

> ⚠️ Licença da Remotion é **não-MIT**: a lib pede licença comercial acima de ~3 pessoas. Ver termos antes de uso em produção.

---

<a id="grp-hyperframes"></a>
## 🎬 Vídeo — pacote `heygen-com/hyperframes`
Vídeo programático em **HTML** (as 7 skills publicadas, por [HeyGen](https://github.com/heygen-com/hyperframes) · conferido na v0.8.217, 29/10/2026). Mesma mecânica do Remotion acima — Chrome headless + FFmpeg — mas a autoria é HTML puro **sem build step**, e a licença é **Apache-2.0, sem taxa por render**. — 🔧 **todas precisam de ambiente** (Node ≥22 + FFmpeg → Claude Code)

**Core (4)** — o que a instalação padrão traz

| Skill | O que faz | Quando usar |
|---|---|---|
| `hyperframes` | **Router — leia primeiro.** Contrato de render, loop de trabalho e o que cada tipo de vídeo pede (filme de lançamento, explainer, clipe vertical, gráfico, mapa, legenda, overlay). As referências dele cobrem formato, movimento, visual, legenda, som, roteiro e storyboard | qualquer "faz/edita/anima/renderiza um vídeo" |
| `hyperframes-cli` | O CLI por tarefa: scaffold, checagem, ver frames, editar a timeline, preview, render local ou em cloud, publicar, histórico do projeto. Lê o JSON de saída e recupera de falha de build ou render | rodar ou depurar build e render |
| `hyperframes-registry` | **~450 blocos prontos** instalados como código editável: transições, overlays, títulos, tipografia cinética, legendas, gráficos, mapas, 3D, movimentos de câmera | antes de construir à mão qualquer efeito com nome (glitch, film grain, um gráfico) |
| `media-use` | Busca ou gera a mídia do vídeo: música, SFX, imagem, ícone, logo, narração, avatar, vídeo gerado, transcrição, recorte, color grade — com HeyGen ou ferramentas locais grátis — e mixa o áudio | precisa de qualquer mídia, ou a filmagem ficou escura e sem vida |

**Sob demanda (3)**

| Skill | O que faz | Quando usar |
|---|---|---|
| `figma` | Traz o Figma pro vídeo: assets renderizados, tokens de marca, componentes, frames de storyboard reconstruídos como movimento, shaders | colou um link `figma.com` |
| `slideshow` | **Apresentação ao vivo** em vez de MP4: slides, revelações em etapas, hotspots com ramificação e modo apresentador com notas (`hyperframes present`); também converte uma página existente | quer um deck, não um vídeo renderizado |
| `remotion-to-hyperframes` | Porta vídeo feito em outra ferramenta e confere **quadro a quadro** contra o original: Remotion primeiro, também Motion Canvas, Lottie, Three.js, p5.js, canvas, ou renders de Manim, After Effects e Blender | migrar ou reaproveitar trabalho de outra ferramenta |

```bash
# Claude Code — plugin versionado (traz as 7; atualiza pelo /plugin)
claude plugin marketplace add heygen-com/hyperframes
claude plugin install hyperframes@hyperframes

# Avulso, em qualquer agente — instala o core (4)
npx hyperframes skills update
npx hyperframes skills update slideshow   # uma das sob demanda
```

> ⚠️ **Não use `npx skills add` sem `--skill`** num run não-interativo: ele instala as **7** de uma vez, em vez do core.
>
> ⚠️ **A versão do CLI importa.** Até a **0.8.191**, o `skills update` apagava as skills instaladas que o upstream aposentou; a partir da 0.8.192 nenhum comando remove skill. Dentro de um projeto com o `hyperframes` fixado numa versão antiga, o `npx` usa a versão do projeto. Rode o update fora dele ou com `npx hyperframes@latest skills update`.
>
> 🗂️ **Instalou antes de 21/10/2026?** Oito skills que esta lista já trouxe foram aposentadas no upstream: `hyperframes-core`, `-animation`, `-keyframes`, `-creative`, `talking-head-recut`, `motion-graphics`, `faceless-explainer` e `embedded-captions`. O CLI atual não as remove: elas ficam na sua máquina, sem atualização. As 4 de domínio (`-core`, `-animation`, `-keyframes`, `-creative`) viraram guias dentro do router `hyperframes`; os 4 workflows foram aposentados.

**Remotion ou HyperFrames?** Os dois renderizam com Chrome headless + FFmpeg. A diferença é a autoria: Remotion aposta em componentes React (precisa de bundler, handoff em JSX); HyperFrames aposta em HTML puro que humano e agente escrevem igual, e um `index.html` já roda no navegador sem build. Pra pipeline dirigido por agente, HTML costuma ganhar. Na licença não tem empate: Apache-2.0 sem taxa por render, contra a licença comercial da Remotion acima de ~3 pessoas.

---

> 🎥 **Fora dos dois pacotes acima:**
> | Skill | Pra que serve | Quando usar | Onde | Fonte |
> |---|---|---|---|---|
> | `ui-demo` | **Grava a tela do seu app** e devolve vídeo de demo com cursor visível e ritmo natural, dirigindo o Playwright | GIF pro README, captura pro post, tutorial da interface | 🔧 | [affaan-m/ECC](https://github.com/affaan-m/ECC) |
| [NVIDIA/skillspector](https://github.com/NVIDIA/skillspector) | `skill-inspector` + o scanner SkillSpector | Apache-2.0 | `npx skills add NVIDIA/skillspector -g` · CLI: `uv tool install git+https://github.com/NVIDIA/skillspector.git` |
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | `security-audit` | MIT | `npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit -g` |
> | `brag` | Projeto pronto vira **vídeo de lançamento** curto e compartilhável (motor HyperFrames). Lê o código do projeto direto: não precisa de URL no ar nem screenshot | "faz um vídeo de lançamento", mostrar o que você construiu | 🔧 | [latent-spaces/brag](https://github.com/latent-spaces/brag) |
> | `video-de-lancamento` | Vídeo de lançamento com **direção de arte premium**: a interface real do app se transforma, texto na batida da música, 16:9 e 9:16. Estuda 1 a 3 vídeos de referência quadro a quadro antes de criar (motor HyperFrames) | lançar app ou feature em vídeo a partir de prints, música e uma referência que você ama | 🔧 | [Matheus Gobbi](https://matheusgobbi.com) |

> ⚠️ **`brag` — atenção à licença da trilha:** o código da skill é MIT, mas ela vem com **faixas de música de terceiro** (~13 MB) que **não** são cobertas por essa licença — o próprio README do projeto pede pra verificar e documentar os termos antes de publicar ou redistribuir. Se o vídeo for a público, troque por trilha própria ou confirme a licença na fonte.

> ℹ️ **`video-de-lancamento`** não está no GitHub e o autor não declarou licença: baixe o zip direto no site dele e não redistribua. **Qual dos 2 usar:** referência + música + acabamento premium → `video-de-lancamento`; rápido, direto do código, sem print → `brag`.

---

## 🎬 Vídeo — engenharia reversa · `JuneYaooo/rea-video`
Desmonta um vídeo pronto (Reel, TikTok, Short, anúncio) tomada por tomada e diz como foi feito, por [JuneYaooo](https://github.com/JuneYaooo/rea-video). — 🔧 **precisa de ambiente** (Python ≥ 3.10 + ffmpeg)

| Skill | O que faz | Quando usar | Onde |
|---|---|---|---|
| `rea-video` | Classifica cada tomada (filmada, IA, 3D, animação, código, gravação de tela), mede cortes, ritmo e batida, extrai legenda e som separado (voz, música, efeitos) e escreve o plano de remake | "como esse vídeo foi feito?", "é IA?", "quero refazer esse reel" | 🔧 |

Instalar: `pip install "rea-video[ocr] @ git+https://github.com/JuneYaooo/rea-video"` (com Python do Homebrew, use `pipx`) e copiar `skills/rea-video/` do repo para `~/.claude/skills/`. Baixa ~380 MB de modelos de áudio no primeiro uso. As instruções da skill vêm em chinês; o relatório sai em inglês com `--lang en`.

🧩 **Plugin, não skill: [claude-video-vision](https://github.com/jordanrendric/claude-video-vision)** (jordanrendric, MIT). Faz o Claude assistir um vídeo: frames + fala transcrita com tempo (Whisper local ou Gemini). Aceita arquivo ou link do YouTube. 🔧 Só Claude Code.

**Quando usar:** "assiste esse vídeo", `/watch-video <arquivo>`.

**Instalar:** `/plugin marketplace add https://github.com/jordanrendric/claude-video-vision` e depois `/plugin install claude-video-vision`.

---

<a id="grp-video-luz"></a>
## 🎬 Vídeo — pack "Luz, câmera, prompt" · Matheus Gobbi
Sete skills em português para criar e editar vídeo pelo Claude, por [Matheus Gobbi](https://matheusgobbi.com/skills). — 💳 **pack pago** · 🔧 **todas precisam de ambiente** (Node + FFmpeg → Claude Code; a `produto-3d` pede também o Blender, que é grátis)

| Skill | O que faz | Quando usar | Onde |
|---|---|---|---|
| `reels-motion` | Vídeo curto animado, sem rosto: um objeto atravessa o filme virando a cena seguinte, com narração, trilha e som | "vídeo animado explicando X" | 🔧 |
| `filme-epico` | Filme curto com cara de cinema feito em código: partículas de luz que formam texto, objeto e número | "faz um trailer", "abertura épica" | 🔧 |
| `som-de-cinema` | Acha cortes e movimentos de um vídeo pronto e põe efeitos e trilha no tempo certo | "põe som nesse vídeo" | 🔧 |
| `produto-3d` | Modela o produto por medida no Blender e filma como comercial: vista explodida, raio X, giro | "vídeo 3D desse produto" | 🔧 |
| `corte-automatico` | Tira silêncio, erro e tomada repetida de gravação falada, com legenda e zoom | "tira os silêncios" | 🔧 |
| `clonar-estilo` | Mede a edição de um vídeo de referência e monta o seu no mesmo ritmo | "edita igual a esse vídeo" | 🔧 |
| `remix` | Transforma música, fala ou áudio solto em remix no estilo pedido | "versão funk desse áudio" | 🔧 |

Instalar: comprar no [site do autor](https://matheusgobbi.com/skills) e seguir o guia que vem no zip (as pastas vão para `~/.claude/skills/`). `corte-automatico`, `clonar-estilo` e `remix` baixam modelos no primeiro uso, de 1 a 6 GB cada.

---

<a id="grp-video-efeitos"></a>
## 🎬 Vídeo — efeitos e filmes em código
21 skills avulsas, cada uma com um tipo de vídeo. — 🔧 **quase todas precisam de ambiente** (a maioria pede FFmpeg; muitas, Python ou Node)

| Skill | Pra que serve | Quando usar | Onde | Fonte |
|---|---|---|---|---|
| `cinematic-film` | Um tema vira **documentário narrado**: uma câmera passeia por fotos, mapas e números, e cada golpe cai na palavra falada | "faz um documentário sobre…", vídeo no estilo Vox | 🔧 | [Moh4696/cinematic-skill](https://github.com/Moh4696/cinematic-skill) |
| `match-cut` | Cortes rápidos com a **mesma forma travada no mesmo lugar**. Busca imagens de domínio público em museus e grava os créditos | "faz um match cut de círculos" | 🔧 | [thomasmillercarr/match-cut-skill](https://github.com/thomasmillercarr/match-cut-skill) ⚠️ *sem licença declarada* |
| `ascii-video` | Refaz um vídeo com **letras coloridas**; também faz visualizador de música | "passa esse vídeo para ASCII" | 🔧 | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent/tree/main/skills/creative/ascii-video) |
| `dotfx` | Foto ou vídeo em **trama de pontos**: duas cores, LED, meio-tom, pixel. Mantém o som | "deixa em duas cores com pontinhos" | 🔧 | [thibaud360/dotfx](https://github.com/thibaud360/dotfx) |
| `launch-video` | **Roteiro de vídeo de lançamento** de 30 a 45 s: 7 momentos e regras de prova real. Só instrução; não cuida de música | "trailer do meu produto" | 🔧 | [charlie947/motion-graphics-skills](https://github.com/charlie947/motion-graphics-skills) |
| `motion-studio` | Uma frase vira **filme curto em código** (three.js, HTML, Blender): olha os próprios quadros e conserta o que parece falso | cena 3D ou motion livre a partir de uma ideia | 🔧 | [seeconever/motion-studio](https://github.com/seeconever/motion-studio) |
| `papercraft` | Um **mundo de livro pop-up**: peças de papel que se levantam em dobradiça, sombra macia e cara de miniatura. Sai vídeo (9:16, 16:9, quadrado, 4K), cena interativa, página ou jogo | "faz essa cena em papel", "estilo livro pop-up" | 🔧 | [xikhar/papercraft](https://github.com/xikhar/papercraft) |
| `line-art-animation` | **Desenho de traço fino que se mexe**, em SVG: gente que anda, corre e pedala, rua com vento, dia e noite. Vira parte de um site ou vídeo | "animação de traço", "uma ruazinha viva desenhada à caneta" | 🔧 | [JDhruv14/line-art-animation](https://github.com/JDhruv14/line-art-animation) |
| `make-the-film` | O **processo de um filme curto**: achar a ideia, testar a maior dúvida, montar um rascunho inteiro cedo, olhar e consertar. Só instrução | "faz um filme curto sobre…" | 🟢 | [JamesDimachkie/make-the-film](https://github.com/JamesDimachkie/make-the-film) |
| `cinetic-studio` | Dirige e finaliza **motion com tipografia forte**: passagens de cena, ritmo, som e revisão quadro a quadro | "motion de lançamento", "tipografia animada" | 🔧 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) |
| `cinetic` | Kit de peças em **Remotion**, do mesmo autor: cenas, transições e ferramentas de montagem | montar motion em React | 🔧 | [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) |
| `cinecode` | **Curta, anúncio ou clipe** todo em código, com você escolhendo estilo e música. ⚠️ *traz um vigia (hooks) que roda enquanto a skill está ativa; leia o `SKILL.md` antes* | "faz um curta", "clipe com a minha música" | 🔧 | [sarpstar/cinecode](https://github.com/sarpstar/cinecode) |
| `rudywizz-motion` | Motor de **motion vertical**: títulos, rota no mapa, corrida de barras e legendas, com câmera e cor à parte | "mapa animado com rota", "corrida de barras" | 🔧 | [Rudywizz/rudywizz-motion](https://github.com/Rudywizz/rudywizz-motion) |
| `threejs-cinematic-scenes` | Uma imagem de referência vira **cena 3D com lente de cinema**, luz de fim de tarde e corte na música | "cena 3D com cara de cinema" | 🟢 | [michaelheina/threejs-cinematic-skill-for-agents](https://github.com/michaelheina/threejs-cinematic-skill-for-agents) |
| `3d-showdeck` | **Apresentação em 3D** num arquivo HTML só, sem internet, conferida por 22 itens | "apresentação em 3D", "keynote com cara de filme" | 🔧 | [dr-jun/3d-showdeck](https://github.com/dr-jun/3d-showdeck) |
| `vitrine-*` (5) | **Cena 3D em tempo real**: direção de arte (`-director`), materiais e luz em WebGPU (`-threejs-webgpu`), peças no Blender (`-blender`), som no espaço (`-soundscape`) e conferência visual (`-visual-qa`) | "critica esta cena 3D", "vidro mais real" | 🔧 | [felixpy/vitrine](https://github.com/felixpy/vitrine) |
| `dopamine` | A sua fala gravada vira filme de 20 a 60 s com cenas 3D, palavras gigantes e música na batida. 💳 *pack liberado para quem doa a uma ONG; gerar a pessoa por IA é pago à parte* | "um filme comigo falando" | 🔧 | [Gabriel Zim](https://gabrielzim.com.br/pack3D) |

```bash
npx skills add Moh4696/cinematic-skill --skill cinematic-film -g
npx skills add NousResearch/hermes-agent --skill ascii-video -g
npx skills add thibaud360/dotfx --skill dotfx -g
npx skills add charlie947/motion-graphics-skills --skill launch-video -g
npx skills add seeconever/motion-studio --skill motion-studio -g
npx skills add xikhar/papercraft -g
```

As de `make-the-film` até `vitrine-*` na tabela: clone o repositório da coluna Fonte e copie a pasta que tem o `SKILL.md` para `~/.claude/skills/<nome da skill>`. A `rudywizz-motion` pede ainda um `npm install` dentro da pasta dela.

`match-cut`: clone o repo e copie a pasta para `~/.claude/skills/match-cut`. `dopamine`: siga o guia do pack, na página do autor.

`line-art-animation` é instalada a partir do clone, que precisa ficar no lugar (Node 22.18 ou mais novo):

```bash
git clone https://github.com/JDhruv14/line-art-animation.git
claude plugin marketplace add "$PWD/line-art-animation"
claude plugin install line-art-animation@line-art-animation-kit
```

🧩 **Plugin, não skill: [animation-skills](https://github.com/artemnovitckii/claude-animation-skills)** (artemnovitckii, MIT). **16 estilos de cena vertical** feitos em código, sem gerador pago: colagem de papel com mapa (`vox`), gráfico que se desenha (`graph`), rota no mapa em 3D (`map-route`), vista explodida de um aparelho (`breakdown`), espaço em vetor (`kurzgesagt`), palitinho (`stick-figure`), traço preto e branco (`dan-koe`, `minimalistic-graphics`) e cenas com cara de jogo antigo ou de blocos (`ps2`, `low-poly`, `sims`, `roblox`, `minecraft`), entre outros. Você chama pelo nome, como `/animation-skills:graph`. 🔧 Só Claude Code, com FFmpeg e Node; na primeira vez ele baixa o que falta. A voz automática é opcional, pesa cerca de 1 GB e só serve ao palitinho e ao "e se?" em 3D.

```bash
/plugin marketplace add artemnovitckii/claude-animation-skills
/plugin install animation-skills@claude-animation-skills
```

> 💡 **Qual usar:** filme a partir de um pedido aberto → `make-the-film` · rota no mapa ou barras em pé → `rudywizz-motion` · só a cena 3D → `threejs-cinematic-scenes` ou `vitrine-*` · história real com mapa e fotos → `cinematic-film` · efeito sobre um vídeo pronto → `dotfx` ou `ascii-video` · abertura que prende → `match-cut` · história em miniatura de papel → `papercraft` · mapa, gráfico ou vista explodida para um Reel → `animation-skills` · lançamento caprichado, na batida da música → `video-de-lancamento`.

---

## 🔬 Engenharia reversa de software — `morluto/rea`
<a id="grp-software-reverso"></a>
Desmonta app nativo, Electron/JS, pacote, firmware ou página web até o binário para explicar como uma feature funciona, por [morluto](https://github.com/morluto/rea) (MIT). — 🔧 **precisa de ambiente** (Node + o MCP `rea`)

| Skill | O que faz | Quando usar | Onde |
|---|---|---|---|
| `reverse-engineer-anything` | Decompila, compara versões, captura comportamento em execução e guia uma reconstrução | "como esse app faz X?", "o que mudou nessa versão?" | 🔧 |

Instalar: `npx rea-agents setup` (registra o MCP e a skill) ou, no Claude Code, `/plugin marketplace add morluto/rea`. A skill sozinha é só instrução: sem o MCP, ela explica o que falta. Não confundir com a `rea-video` (vídeo).

---

<a id="grp-carrossel"></a>
## 🖼️ Carrossel renderizado — suíte `tenfoldmarc/carousel-suite-skill`
Tópico → copy aprovada → **PNGs 1080×1440** (Instagram 4:5) renderizados com Puppeteer num template HTML da sua marca (4 skills, por [@tenfoldmarc](https://github.com/tenfoldmarc/carousel-suite-skill)). O primeiro `/carousel` roda um setup de ~10 min: nome, @, nicho, voz, paleta, fontes, personagens e 3 slides-modelo (capa, conteúdo, CTA) que você aprova um a um. Depois disso, todo carrossel sai do mesmo template. — 🔧 **todas precisam de ambiente** (Node ≥18 + Puppeteer)

| Skill | O que faz | Quando usar | Onde |
|---|---|---|---|
| `carousel` | A mãe: setup da marca na 1ª vez; depois tópico → copy (aprovação antes do render) → PNGs → entrega | "faz um carrossel de X pronto pra postar" | 🔧 |
| `carousel-copy` | Só o conteúdo: JSON de 5 a 10 slides (hook, conteúdo, CTA com palavra pra comentar), com fórmulas de hook | escrever os slides sem renderizar | 🔧 |
| `carousel-design` | Só o render: JSON de slides → PNGs pelo template aprovado | já tem o texto e quer as imagens | 🔧 |
| `carousel-idea` | 5 a 10 pautas de carrossel pro seu nicho: hook, estrutura e palavra do CTA | "ideias de carrossel" | 🔧 |

```bash
git clone https://github.com/tenfoldmarc/carousel-suite-skill /tmp/carousel-install
cp -r /tmp/carousel-install/carousel* ~/.claude/skills/
```

> ⚠️ **Sem licença declarada:** o autor manda instalar copiando, mas o repo não diz o que você pode fazer com o código. Use pra você; não redistribua.
>
> ⚠️ **Grava dentro da pasta da skill:** config, template, imagens, `node_modules` do Puppeteer e os PNGs ficam em `~/.claude/skills/carousel/`. Se essa pasta é um repo git, ponha `output/`, `assets/` e `package*.json` no `.gitignore`.
>
> 🪟 **Feita pro Mac:** o setup abre os slides no Preview e a entrega seleciona os arquivos no Finder pro AirDrop. Em outros sistemas, ela entrega o caminho da pasta.

O texto em CAIXA ALTA e o bloco de "terminal" em cada slide dão cara de conteúdo tech. Se você só quer o texto do carrossel, pra qualquer rede, uma skill de escrita resolve sem o render.

---

<a id="grp-integracoes"></a>
## 🔌 Integrações & mídia por IA

| Skill | Pra que serve | Quando usar | Onde | Fonte |
|---|---|---|---|---|
| `genmedia` / `genmedia-workflow` | Gera imagem/vídeo por IA (fal.ai), com pipeline multi-etapa | gerar imagem/vídeo por IA | 🔧 | [VoltAgent](https://github.com/VoltAgent/awesome-agent-skills) |
| `typefully` | Agendar/publicar em X · LinkedIn · Threads · Bluesky · Mastodon | agendar post nas redes | 🔧 | [VoltAgent](https://github.com/VoltAgent/awesome-agent-skills) |
| `gsap-core` / `gsap-react` / `gsap-scrolltrigger` / `gsap-timeline` | Animação web com GSAP (GreenSock) | animar UI, scroll animation | 🟢 | [VoltAgent](https://github.com/VoltAgent/awesome-agent-skills) |

---

<a id="grp-documentos"></a>
## 📄 Documentos & notas

| Skill | Pra que serve | Quando usar | Onde | Fonte |
|---|---|---|---|---|
| `docx` | Cria e edita Word: controle de alterações, comentários, formatação preservada | trabalhar com documento Word | 🔧 | [Anthropic](https://github.com/anthropics/skills) |
| `academic-pptx` | Apresentação `.pptx` no método de consultoria: título que afirma, uma prova por slide, fontes | apresentação formal, defesa, pitch | 🔧 | [Gabberflast/academic-pptx-skill](https://github.com/Gabberflast/academic-pptx-skill) |
| `obsidian-markdown` | A escrita própria do Obsidian: links entre notas, callouts, propriedades | escrever ou editar nota do cofre | 🟢 | [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) |
| `obsidian-bases` | Arquivos `.base`: tabelas, cartões e fórmulas sobre as notas | "tabela das minhas notas de X" | 🟢 | [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) |
| `json-canvas` | Arquivos `.canvas`: quadro com notas, links e setas | mapa mental dentro do Obsidian | 🟢 | [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) |
| `obsidian-cli` | Comanda o Obsidian aberto pela linha de comando | "joga isso na nota de hoje" | 🔧 | [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) |
| `defuddle` | Tira o texto limpo de uma página, sem menu e sem anúncio | ler artigo por link | 🔧 | [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) |

```bash
npx skills add obsidianmd/obsidian-skills --skill obsidian-markdown   # troque pelo nome da skill
npx skills add Gabberflast/academic-pptx-skill
```

---

<a id="grp-notion"></a>
## 🗂️ Notion & produtividade — `makenotion`
Skills oficiais do Notion Cookbook ([makenotion](https://github.com/makenotion/claude-code-notion-plugin)) — trabalhar bem dentro do workspace. 🔧 **precisam da conexão com o Notion** (MCP/conector).

| Skill | O que faz | Quando usar |
|---|---|---|
| `notion-knowledge-capture` | Transforma conversa/decisões em doc estruturada no Notion (com links) | salvar decisão ou insight no Notion |
| `notion-meeting-intelligence` | Prepara reunião: junta contexto + research → pre-read + agenda | preparar uma reunião |
| `notion-research-documentation` | Pesquisa no workspace e sintetiza em relatório com citações | pesquisar no workspace e documentar |
| `notion-spec-to-implementation` | Converte spec em tasks/plano com acceptance criteria | quebrar spec em tasks |

---

<a id="grp-legal"></a>
## ⚖️ Legal & Compliance — `anthropics/claude-for-legal`
Suíte **oficial da Anthropic** (8.9k⭐): **151 skills em 12 plugins** pra fluxos jurídicos e de compliance. Instala como **plugin** no Claude Code. 🔧 é plugin — não é `npx skills add`.

| Plugin | O que faz | Quando usar |
|---|---|---|
| `commercial-legal` | Revisa contratos de fornecedor/NDA/SaaS contra o playbook, rastreia renovações e prazos de cancelamento, roteia escalonamentos | revisar contrato, NDA, SaaS |
| `corporate-legal` | Diligência de M&A em escala (revisão tabular citada), monta disclosure schedules e closing checklists, minutas de board, prazos societários | diligência de M&A, atos societários |
| `employment-legal` | Revisa contratações/demissões por risco jurisdicional, classifica trabalhadores, rastreia licenças, conduz investigações, redige políticas | contratações, demissões, políticas de RH |
| `privacy-legal` | Triagem de tratamento de dados, gera PIAs, revisa DPAs (controlador/operador), responde DSAR no prazo legal, monitora desvio de política | PIA, DPA, DSAR, dados pessoais |
| `ip-legal` | Clearance de marca + freedom-to-operate, triagem de patenteabilidade, cease-and-desist e DMCA, compliance de open source, prazos de registro | marca, patente, open source |
| `litigation-legal` | Gerencia portfólio de litígios (prazos, holds, demandas), claim charts, cronologias, prep de depoimento, privilege logs, minutas de peças | gerenciar litígios e prazos |
| `regulatory-legal` | Vigia feeds regulatórios, faz diff de novas regras vs. sua política, rastreia prazos de comentário, escreve o digest de segunda | acompanhar mudanças regulatórias |
| `product-legal` | Revisa lançamentos contra sua calibragem de risco, "isso é problema?" em minutos, checa claims de marketing, sinaliza o que precisa de revisão | revisar lançamento e claims |
| `ai-governance-legal` | Triagem de casos de uso de IA contra seu registro, impact assessments, revisa termos de IA de fornecedores, mantém a política de IA atual | avaliar uso de IA na empresa |
| `law-student` | Estuda direito: método socrático, briefing de casos, outlines, prep de prova/OAB, correção de IRAC, cronograma de estudo | estudar direito, prep de prova |
| `legal-clinic` | Monta a clínica jurídica, onboarding de alunos, intake estruturado, rastreia prazos, handoff de casos (dentro da ABA Formal Op. 512) | operar clínica jurídica acadêmica |
| `legal-builder-hub` | Descobre, avalia e instala skills legais da comunidade — com gate de revisão de segurança antes de qualquer coisa entrar no ambiente | avaliar e instalar skills legais |

**Instalar** (no Claude Code):
```
/plugin marketplace add anthropics/claude-for-legal
```
Depois `/plugin` → Browse plugins → instale os que quiser.

> ⚠️ Não representa posições jurídicas da Anthropic — é ferramenta de apoio ao advogado, não parecer. O profissional é responsável pelas posições tomadas.

---

<a id="grp-auditoria"></a>
## 🔍 Auditoria de código & higiene do setup

**10 skills** pra achar o problema antes do usuário achar — e pra manter o **próprio** setup do agente enxuto. Uma de [shadcn](https://github.com/shadcn/improve) (MIT), uma da [NVIDIA](https://github.com/NVIDIA/skillspector) (Apache-2.0), uma da [Cloudflare](https://github.com/cloudflare/security-audit-skill) (MIT) e 7 garimpadas do [affaan-m/ECC](https://github.com/affaan-m/ECC) (MIT), um mega-harness de 300+ skills do qual vale trazer **peças**, não o conjunto inteiro.

> 💡 **A régua entre elas:** varrer a base e sair com plano → `improve` · "tá pronto pra subir?" → `production-audit` · "o botão não faz nada" → `click-path-audit` · "vou plugar um MCP" → `mcp-dependency-review` · "essa skill é segura pra instalar?" → `skill-inspector` · auditoria completa com relatório → `security-audit` · revisar **um diff** → use o `/code-review` nativo, não estas.

| Skill | Pra que serve | Quando usar | Onde | Fonte |
|---|---|---|---|---|
| `improve` | **Consultor sênior read-only**: varre a base, acha as oportunidades de maior valor (bug, segurança, performance, cobertura de teste, dívida técnica, migração, DX, próximos passos de produto) e escreve **planos self-contained pra outro modelo/agente mais barato executar**. Nunca edita código | "audita esse repo", "o que fazer nesse projeto agora", gerar plano de handoff | 🟢 | [shadcn/improve](https://github.com/shadcn/improve) |
| `production-audit` | Prontidão pra produção por lentes (config, segredo, migração, permissão, caminho de erro), com **evidência local** — sem mandar o repo pra serviço externo | véspera de deploy, revisão pós-merge, "o que quebra em produção?" | 🟢 | [affaan-m/ECC](https://github.com/affaan-m/ECC) |
| `click-path-audit` | Segue o **caminho do clique** ponta a ponta: o handler existe, chega no backend, persiste e volta pra tela. Acha o bug em que duas funções individualmente certas **se cancelam** | "o botão não faz nada", "salvou mas sumiu", depois de refactor que mexeu em estado compartilhado | 🟢 | [affaan-m/ECC](https://github.com/affaan-m/ECC) |
| `ai-regression-testing` | Ataca o ponto cego do código escrito por IA — **o mesmo modelo escreve e revisa**. Teste de API em sandbox sem depender do banco | depois de uma leva grande de código gerado; "por que só quebra em produção?" | 🟢 | [affaan-m/ECC](https://github.com/affaan-m/ECC) |
| `config-gc` | **Faxina do setup do agente**: varre skills, memória, hooks, permissões, MCPs e cache atrás do que é redundante, obsoleto ou órfão, confirmando cada exclusão | "meu setup tá inchado", revisão periódica. ⚠️ *ela lê a pasta de config inteira — revise o escopo antes de deixar apagar* | 🔧 | [affaan-m/ECC](https://github.com/affaan-m/ECC) |
| `skill-stocktake` | **Inventário crítico das suas skills**: avalia qualidade, aponta sobreposição e sugere fusão ou aposentadoria. Tem modo rápido e completo. ⚙️ *precisa de `jq`* | depois de instalar muita coisa de uma vez; "quais skills eu nunca uso?" | 🔧 | [affaan-m/ECC](https://github.com/affaan-m/ECC) |
| `loop-design-check` | Desenha e revisa **loop de agente autônomo** contra os cinco modos de falha: girar queimando token, burlar o verificador, ou levar uma resposta errada até o fim | montar ou revisar um loop/cron/agente em background | 🟢 | [affaan-m/ECC](https://github.com/affaan-m/ECC) |
| `mcp-dependency-review` | **Revisão estática da config de MCP** (`.mcp.json`, Cursor, VS Code, Claude) atrás de pacote com versão solta — `@latest`, sem versão, branch de git — antes de aprovar ou subir no CI. Não executa nenhum servidor | antes de plugar ou atualizar um MCP, revisar o `.mcp.json` de um repo | 🟢 | [affaan-m/ECC](https://github.com/affaan-m/ECC) |
| `skill-inspector` | **Essa skill é segura pra instalar?** Roda o scanner SkillSpector (71 padrões em 17 categorias: prompt injection, exfiltração, MCP tool poisoning, código perigoso, CVE via OSV.dev) e depois lê o código atrás de intenção, permissão sobrando e persistência. Veredito `APPROVE` / `CAUTION` / `REJECT`. ⚙️ *precisa do CLI `skillspector` (Python 3.12+); sem ele, cai em revisão manual* | antes de instalar skill de repo desconhecido, auditar as skills que você já tem | 🔧 | [NVIDIA/skillspector](https://github.com/NVIDIA/skillspector) |
| `security-audit` | **Auditoria de segurança do código em 6 fases**: mapeia arquitetura e fronteiras de confiança, caça falhas por classe de ataque (web/auth, client-side, IA/LLM, cloud, supply chain, isolamento de dados, mobile), manda cada suspeita para um verificador novo tentar derrubar e entrega `findings.json` validado por schema + `REPORT.md` só com o que se confirmou. Rodadas são cumulativas. ⚠️ *Apesar do autor, não audita conta Cloudflare: serve para qualquer codebase; o fluxo completo usa vários subagentes* | "audita a segurança deste app", pen test, antes de abrir o app ao público | 🔧 | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) |

> 🧹 **Sobre as duas últimas:** é raro um catálogo de skills indicar skills que **removem** skills. `config-gc` e `skill-stocktake` são a ponta de saída — se você instala muita coisa (como quem lê este repo), elas evitam que o setup vire um depósito.

---

<a id="grp-seguranca"></a>
## 🛡️ Segurança na prática — `mukul975/Anthropic-Cybersecurity-Skills`
8 escolhidas de um pacote com mais de 800, por [mukul975](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) (Apache-2.0). O nome do repo cita a Anthropic, mas ele **não é oficial**.

> ⚠️ **Só no que é seu ou com autorização por escrito.** Algumas atacam de verdade o sistema testado.

| Skill | Pra que serve | Quando usar | Onde | Fonte |
|---|---|---|---|---|
| `implementing-secret-scanning-with-gitleaks` | Acha senha e chave no código e no histórico, e barra antes do commit | antes de abrir um repo ao público | 🔧 | [mukul975](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) |
| `testing-api-for-broken-object-level-authorization` | Testa se um usuário consegue ler o dado de outro | depois de mexer em permissão | 🔧 | [mukul975](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) |
| `exploiting-excessive-data-exposure-in-api` | Compara o que a API devolve com o que a tela mostra | antes de publicar o app | 🔧 | [mukul975](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) |
| `detecting-malicious-npm-packages` | Examina pacote e lockfile atrás de código malicioso | antes de instalar dependência | 🔧 | [mukul975](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) |
| `auditing-mcp-servers-for-tool-poisoning` | Procura instrução escondida e mudança suspeita em servidor MCP | antes de ligar um MCP | 🔧 | [mukul975](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) |
| `securing-agentic-ai-tool-invocation` | Controles para agente que executa ação: lista permitida, aprovação e registro | agente com acesso a coisa real | 🟢 | [mukul975](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) |
| `implementing-dmarc-dkim-spf-email-security` | Configura SPF, DKIM e DMARC sem derrubar a entrega | domínio novo, e-mail no spam | 🟢 | [mukul975](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) |
| `validating-backup-integrity-for-recovery` | Restaura o backup num teste e confere | antes de uma migração grande | 🔧 | [mukul975](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) |

```bash
npx skills add mukul975/Anthropic-Cybersecurity-Skills --skill implementing-secret-scanning-with-gitleaks
```

> ⚠️ Não instale o pacote sem `--skill`: são centenas de skills disputando o mesmo contexto.

---

<a id="grp-qa"></a>
## 🧪 QA & testes — pacote `petrkindlmann/qa-skills`

Pacote de QA bem acima da média: cada skill diz o que **não** é e pra qual mandar, e várias trazem lista de "não faça" escrita pra agente. **21 de 50 skills**, por [Petr Kindlmann](https://github.com/petrkindlmann/qa-skills) (MIT).

> 💡 **A régua com as vizinhas:** E2E novo → `playwright-automation` · bug vago → `bug-reproduction` · "tá pronto pra subir?" → `production-audit` olha o código, `release-readiness` decide o go/no-go · agente de IA → `ai-system-testing`.

| Skill | Pra que serve | Quando usar | Onde | Fonte |
|---|---|---|---|---|
| `qa-do` | Roteador do pacote: situação de QA em linguagem comum → as 1–2 skills certas, executadas com evidência | "por onde começo o QA?", "valida esse app" | 🟢 | [petrkindlmann/qa-skills](https://github.com/petrkindlmann/qa-skills) |
| `qa-start` | Projeto sem QA nenhum: contexto → estratégia → plano numa rodada | "QA do zero" | 🟢 | idem |
| `qa-project-context` | Cria o arquivo de contexto de QA (stack, CI, ambientes, riscos) que as outras skills leem primeiro | primeira vez de QA num repo | 🟢 | idem |
| `risk-based-testing` | Matriz impacto × probabilidade: onde vale gastar teste | "o que pode quebrar?" | 🟢 | idem |
| `exploratory-testing` | Sessão exploratória com charter e heurísticas; achado vira teste automatizado | "caça bug" | 🟢 | idem |
| `playwright-automation` | Suíte Playwright de produção, com lista de "não faça" pra agente | "escreve teste E2E" | 🟢 | idem |
| `api-testing` | API REST/GraphQL com schema (Zod, AJV), auth e CRUD | "testa o endpoint" | 🟢 | idem |
| `mobile-testing` | Detox, Maestro e Appium: deep link, permissão, offline | "teste mobile" | 🟢 | idem |
| `accessibility-testing` | WCAG 2.2 AA com axe, teclado e leitor de tela | "a11y", "WCAG" | 🟢 | idem |
| `security-testing` | OWASP Top 10 (2025) automatizado no CI | "teste de segurança" | 🟢 | idem |
| `database-testing` | Migração ida e volta, constraints, drift e seed | "testa a migration" | 🟢 | idem |
| `email-testing` | Confirmação de cadastro, magic link e OTP com caixa de captura | "testa o e-mail de cadastro" | 🟢 | idem |
| `ai-bug-triage` | Falha de CI → impressão digital + LLM: classifica, deduplica e escreve o ticket | "classifica as falhas do CI" | 🟢 | idem |
| `bug-reproduction` | Relato vago → repro mínima → teste que falha antes do fix; git bisect | "reproduz esse bug" | 🟢 | idem |
| `test-reliability` | Teste instável: classifica o flake, quarentena, correção com evidência | "teste flaky" | 🟢 | idem |
| `ai-system-testing` | Testa feature ou agente de IA (eval, alucinação, injeção indireta); traz um detector de prompt injection | "testa nosso agente" | 🔧 | idem |
| `agentic-browser-testing` | E2E por objetivo: um agente de navegador explora o app e afirma o resultado | "deixa um agente explorar o app" | 🔧 | idem |
| `release-readiness` | Go/no-go com evidência: checklist, smoke, rollback | "tá pronto pra lançar?" | 🟢 | idem |
| `qa-report-humanizer` | Tira o tom de IA de relatório e bug report sem inventar fato | "humaniza o relatório" | 🟢 | idem |
| `synthetic-monitoring` | Sondas agendadas em produção, alerta e SLA | "monitoramento sintético" | 🟢 | idem |
| `qa-metrics` | Métrica de QA com fórmula e a ação quando fica vermelha | "taxa de flaky", "MTTR" | 🟢 | idem |

> 💡 Ficaram fora desta curadoria as 29 que pedem ferramenta específica (Cypress, TestRail/Xray, BrowserStack, k6, Pact, Allure/Grafana, LitmusChaos) ou um time de QA dedicado. Instale da fonte a que precisar.
> ⚠️ No Windows, o `git clone` do repo falha no checkout por caminho longo: `git config core.longpaths true` e `git restore --source=HEAD :/` resolvem. O `npx skills add` não tem esse problema.

---

<a id="grp-entender"></a>
## 🧭 Entender codebase — plugin `Egonex-AI/Understand-Anything`

**9 skills** de um plugin ([Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything), MIT) que transforma um repositório num **grafo de conhecimento**: cada arquivo resumido, as dependências entre eles, as camadas da arquitetura e um tour guiado, com um painel web local pra navegar. — 🔧 **todas precisam de ambiente** (Node + o núcleo do plugin)

> ⚠️ **Instale como plugin, não como skill solta.** Os scripts das skills importam o núcleo do plugin (`@understand-anything/core`); copiar só as pastas de skill quebra. Pelo `/plugin`, o Claude Code resolve isso.
> 💡 **Custo:** a análise completa dispara um subagente por lote de arquivos e pode custar milhões de tokens. Na primeira rodada, recorte numa subpasta (`src/`, por exemplo).
> ⚠️ **Alias de import:** o mapa de imports só lê o `tsconfig.json` da raiz. Em projeto Vite, o alias `@/` costuma morar no `tsconfig.app.json` e essas arestas somem do grafo — confira antes de confiar nas dependências.

| Skill | Pra que serve | Quando usar | Onde |
|---|---|---|---|
| `understand` | Analisa o repo e gera o grafo (`knowledge-graph.json`) | primeira vez num codebase grande ou herdado | 🔧 |
| `understand-dashboard` | Abre o painel web local pra explorar o grafo | depois do `/understand`, pra navegar | 🔧 |
| `understand-chat` | Responde perguntas sobre o código usando o grafo | "como funciona X?", "onde mora Y?" | 🔧 |
| `understand-explain` | Explicação a fundo de um arquivo, função ou módulo | antes de mexer numa peça que você não conhece | 🔧 |
| `understand-diff` | Lê um diff ou PR contra o grafo: o que mudou, o que é afetado e o risco | revisar o impacto de uma mudança | 🔧 |
| `understand-onboard` | Gera um guia de onboarding do projeto | entrar num projeto novo ou receber alguém no time | 🔧 |
| `understand-domain` | Extrai o domínio de negócio (fluxos e regras) num grafo próprio | entender o "o quê" do negócio, não só o código | 🔧 |
| `understand-knowledge` | Grafo de uma base de notas em Markdown no padrão "LLM wiki" | organizar uma pasta de notas ou documentação | 🔧 |
| `understand-figma` | Grafo de design de um arquivo do Figma (páginas, telas, componentes, tokens) | ligar design e código. ⚠️ usa a API REST do Figma: precisa de token | 🔧 |

---

<a id="grp-dados"></a>
## 📈 Dados, pesquisa & saúde — `K-Dense-AI/scientific-agent-skills`

**24 de 177** skills do pacote científico da [K-Dense](https://github.com/K-Dense-AI/scientific-agent-skills) (MIT; o antigo `claude-scientific-skills`). O resto é bio, química, física e clínica de nicho. Instale uma por uma: `npx skills add https://github.com/K-Dense-AI/scientific-agent-skills --skill <skill> -g`.

### Forecast

| Skill | Pra que serve | Quando usar | Onde | Fonte |
|---|---|---|---|---|
| `timesfm-forecasting` | Forecast **zero-shot** de série temporal com o **TimesFM**, do Google: prepara o CSV, devolve **quantis** (não só a média), aceita covariáveis e avalia com janela móvel | projetar vendas, demanda ou qualquer série com intervalo de confiança | 🔧 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `statsmodels` | **Baseline clássico e explicável**: OLS, GLM, ARIMA/SARIMAX/ETS, regressão com erro HAC, efeito marginal e diagnóstico | "qual o driver disso?", "a série é estacionária?", baseline pra comparar com o forecast de IA | 🟢 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |

### Dados

| Skill | Pra que serve | Quando usar | Onde | Fonte |
|---|---|---|---|---|
| `polars` | DataFrame rápido com consulta preguiçosa, streaming fora da memória e migração de pandas | ETL pesado em CSV/Parquet, "o pandas tá lento" | 🔧 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `seaborn` | Gráfico estatístico rápido (distribuição, relação, categoria, heatmap) com a incerteza explícita | gráfico exploratório | 🔧 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `matplotlib` | Controle fino de cada elemento do gráfico; export PNG/PDF/SVG | gráfico sob medida | 🔧 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `scientific-visualization` | Figura honesta e acessível: painéis, incerteza, dado faltante, contraste de cor | gráfico que vai pra deck, artigo ou post | 🔧 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `scikit-learn` | Machine learning clássico: classificação, regressão, clustering, pipeline e avaliação | segmentar usuário, prever churn | 🔧 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `shap` | Explica quanto cada variável pesou na previsão de um modelo | "por que o modelo disse isso?" | 🔧 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `pymc` | Modelo bayesiano (hierárquico, MCMC) com checagem preditiva | pouca amostra, A/B bayesiano | 🔧 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `statistical-analysis` | Análise guiada: escolhe o teste, confere premissas, tamanho de efeito, relatório APA | "isso é significativo?", comparar grupos | 🔧 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `statistical-power` | Tamanho de amostra, poder e efeito mínimo detectável | "quantos usuários preciso pro teste A/B?" | 🔧 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `experimental-design` | Desenha o experimento antes de coletar: randomização, bloco, fatorial | planejar um teste de produto ou de preço | 🔧 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `markitdown` | Converte PDF, Office, planilha e páginas em Markdown (MarkItDown, Microsoft) | "lê esse PDF/PPT", ingestão para RAG | 🔧 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `liteparse` | Lê PDF/Office/imagem localmente com a posição de cada texto e OCR | PDF de layout difícil, lote de documentos | 🔧 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |

### Pesquisa

| Skill | Pra que serve | Quando usar | Onde | Fonte |
|---|---|---|---|---|
| `literature-review` | Revisão de literatura sistemática ou narrativa (PubMed, arXiv, Semantic Scholar) com busca reprodutível | "o que a literatura diz sobre X" | 🔧 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `paper-lookup` | Busca em 18 APIs acadêmicas: artigo, DOI, quem cita, PDF aberto | "acha o paper", "quem cita isso" | 🔧 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `scientific-critical-thinking` | Avalia a qualidade de uma evidência: viés, confusão, GRADE | "esse estudo prova isso?" | 🟢 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `hypothesis-generation` | Transforma observação em hipótese testável, com rivais e plano de análise | dado estranho, antes de mexer | 🔧 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `market-research-reports` | Relatório de mercado com evidência rastreável e TAM/SAM/SOM | dimensionar mercado, pitch | 🔧 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `what-if-oracle` | Cenários "e se" (favorável, base, adverso, coringa) com gatilho de decisão | testar um plano sob incerteza | 🟢 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |

### Saúde & farmacologia

> ⚠️ Apoio de pesquisa, **nunca decisão clínica**: revise com um profissional de saúde.

| Skill | Pra que serve | Quando usar | Onde | Fonte |
|---|---|---|---|---|
| `database-lookup` | Consulta APIs públicas documentadas (inclusive regulatórias, como openFDA) com procedência | conferir um dado na fonte em vez de inferir | 🟢 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `primekg` | Grafo de conhecimento PrimeKG: gene, remédio, doença, fenótipo e caminhos entre eles | relação remédio-doença com fonte (CSV de vários GB) | 🔧 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `pkpd-modeling` | Farmacocinética: meia-vida, AUC, depuração, regime de dose, interação entre remédios | "quanto tempo esse remédio fica no corpo" | 🔧 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |
| `clinical-decision-support` | Documentação de avaliação de apoio à decisão clínica, só para pesquisa | dossiê de validação de um motor clínico | 🔧 | [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) |

> 💡 **Use em par:** forecast de modelo de fundação sem baseline clássico não prova nada. Entregue o TimesFM ao lado de um ETS/SARIMAX e mostre os quantis.
> ⚠️ **Antes de instalar:** a `timesfm-forecasting` cria o venv (com PyTorch) na pasta em que você está — rode de fora de qualquer repo. O checkpoint do modelo (~0,8 GB) baixa no cache do Hugging Face. Os pesos do TimesFM 2.5 são Apache-2.0; os do 3.0 são **não comerciais**.
> ⚠️ **Autocitação:** 137 das 177 skills do pacote (incluindo quase todas desta seção) trazem uma seção que manda o agente **pôr o paper da K-Dense no seu relatório ou código**. Apague essa seção do `SKILL.md` se não quiser.

---

## 💰 Ofertas (método Hormozi) — `alexsmedile/hormozi-skills`
<a id="grp-ofertas"></a>
18 skills para sair da ideia e chegar numa oferta vendável com os frameworks do Alex Hormozi, por [Alessandro Smedile](https://github.com/alexsmedile/hormozi-skills) (MIT). A maioria entrega um documento pronto (oferta, preço, pitch, landing page). — 🟢 instrução pura, menos a `create-plugin`

| Skill | O que faz | Quando usar | Onde |
|---|---|---|---|
| `idea-to-product` | Fluxo completo: ideia → oferta → pitch | tem a ideia e nenhuma oferta | 🟢 |
| `hormozi-offer` | Monta a Grand Slam Offer do zero | começar uma oferta ou refazer a que não vende | 🟢 |
| `audit-offer` | Acha os pontos fracos pela Value Equation | oferta não converte | 🟢 |
| `market-research` | Micro-nichos com nota, dores e plano de validação | nicho largo demais, validar demanda | 🟢 |
| `business-model` · `dfy-dwy-diy` | Escolhem o modelo de negócio e o formato de entrega | dúvida entre serviço e produto | 🟢 |
| `pricing-strategy` | Preço ancorado no valor, com faixas | preço no chute | 🟢 |
| `bonus-stack` · `value-perception` · `value-accelerator` · `effort-reduction` | Sobem o valor percebido e encurtam o caminho até o resultado | oferta boa que parece cara | 🟢 |
| `offer-angles` · `objection-destroyer` | Ângulos de posicionamento e resposta a objeções | mensagem genérica, cliente que hesita | 🟢 |
| `productize` | Transforma serviço em produto, com escada de ofertas | renda presa ao tempo | 🟢 |
| `hormozi-hooks` · `hormozi-pitch` · `landing-page-copy` | Ganchos, pitch e página de vendas | hora de vender | 🟢 |
| `create-plugin` | Estrutura um repo como plugin do Claude Code e do Codex | publicar suas skills | 🔧 |

**Instalar** (no Claude Code; traz também os subagentes, com o `hormozi-orchestrator` coordenando):
```
/plugin marketplace add alexsmedile/hormozi-skills
/plugin install hormozi-skills@hormozi-skills
```

> `business-model` e `pricing-strategy` têm o mesmo nome de skills do pacote de Produto & PM. Se copiar as pastas à mão, renomeie para não sobrescrever.

---

## 🦾 Squads de agentes — `ohmyjahh/xquads-squads`
<a id="grp-squads"></a>
15 squads em português, com 183 agentes-persona segundo o autor, por [Xquads](https://github.com/ohmyjahh/xquads-squads) (MIT declarado em cada skill; o repo não tem arquivo de licença). Cada squad tem um chefe que escolhe o especialista. — 🟢 instrução pura

| Skill | O que faz | Quando usar | Onde |
|---|---|---|---|
| `xquads` | Porta de entrada: entende o pedido e chama o squad certo | não sabe qual especialista chamar | 🟢 |
| `copy-squad` · `copy-master` | Copywriters clássicos; a segunda soma persuasão, negociação e pitch | headline, VSL, e-mail, carta de vendas | 🟢 |
| `hormozi-squad` | Oferta, leads, preço, fechamento e retenção | conversar sobre a oferta (o pacote acima gera os documentos) | 🟢 |
| `marketing-squad` · `traffic-masters` | Campanha integrada e tráfego pago | lançar campanha, auditar anúncios | 🟢 |
| `brand-squad` · `storytelling` · `movement` | Marca, narrativa e comunidade | naming, pitch, manifesto | 🟢 |
| `data-squad` · `design-squad` | Métricas e growth; design system e DesignOps | churn, retenção, biblioteca de componentes | 🟢 |
| `c-level-squad` · `advisory-board` | Executivos e conselheiros virtuais | go-to-market, decisão difícil | 🟢 |
| `claude-code-mastery` | Hooks, MCP, subagentes e contexto | configurar o Claude Code | 🟢 |
| `cybersecurity` | Segurança ofensiva e defensiva | só com autorização: pentest contratado, CTF, defesa própria | 🟢 |

**Instalar:**
```bash
git clone https://github.com/ohmyjahh/xquads-squads.git
cd xquads-squads
bash install.sh --list                # ver os squads
bash install.sh xquads copy-squad     # só os que interessam
```

> As personas simulam o estilo de pessoas reais: servem de método, não são a opinião delas.

---

<a id="grp-research"></a>
## 🔎 Research & ✨ meta

| Skill | Pra que serve | Quando usar | Onde | Fonte |
|---|---|---|---|---|
| `last30days` | Pesquisa o que as pessoas **realmente falam** de um tópico nos últimos 30 dias (Reddit/X/YT/TikTok, ranqueado por engajamento) | achar tendência real sobre um tema | 🔧 | [mvanhorn](https://github.com/mvanhorn) |
| `prompt-master` | **Gerador** de prompt pronto-pra-colar, roteado por ferramenta-alvo (ChatGPT/Midjourney/Cursor…) | escrever prompt pra uma ferramenta | 🟢 | [nidhinjs](https://github.com/nidhinjs) |
| `prompt-engineer` | Engenharia/avaliação de prompt (chain-of-thought, few-shot, structured output) | criar e avaliar prompts/system prompts | 🟢 | [jeffallan/claude-skills](https://github.com/jeffallan/claude-skills) |
| `skill-builder` | **Fábrica de skills**: transforma doc/repo/PDF/vídeo numa skill pronta (via MCP `skill-seekers`) | converter documentação em skill | 🔧 | [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) |
| `find-skills` | Descobrir e instalar novas skills | procurar skill pra uma tarefa | 🔧 | skills.sh |
| `ara-compiler` | PDF, repo ou notas viram um material organizado: afirmações, conceitos e provas | estudar um assunto a fundo | 🔧 | [Orchestra-Research](https://github.com/Orchestra-Research/AI-Research-SKILLs) |
| `ara-research-manager` | No fim da sessão, guarda decisões, testes e becos sem saída | fechar uma sessão de pesquisa | 🔧 | [Orchestra-Research](https://github.com/Orchestra-Research/AI-Research-SKILLs) |
| `ara-rigor-reviewer` | Dá nota ao rigor de uma pesquisa em 6 pontos | antes de publicar ou decidir | 🔧 | [Orchestra-Research](https://github.com/Orchestra-Research/AI-Research-SKILLs) |

---

<a id="grp-autorais"></a>
> 📄 **Documentação que não apodrece:** `living-docs-governance` — dá papel canônico a cada doc do projeto (constituição, mapa, status, histórico) e faz o resto **linkar em vez de copiar**, pra mesma verdade não divergir em N lugares. Use quando a doc começa a contradizer o código, ou quando o agente perde contexto entre sessões. 🟢 · [affaan-m/ECC](https://github.com/affaan-m/ECC) (MIT).

## ✨ Autorais (deste catálogo)

Skills escritas por mim, publicadas **aqui mesmo** — copie a pasta pro seu `~/.claude/skills/` (ou suba o `SKILL.md` no claude.ai web).

| Skill | Pra que serve | Quando usar | Onde | Fonte |
|---|---|---|---|---|
| [`lighthouse-95`](skills/lighthouse-95/SKILL.md) | Levar um site a **95+ em todas as categorias do Lighthouse** (mobile E desktop): loop medir→identificar a causa exata no JSON→corrigir→re-medir, playbook de fixes (font instancing/subsetting, LCP, TBT, CSS crítico, a11y) e armadilhas que custam rounds (deploy stale, preload guloso, variância) | site com nota baixa no Lighthouse, FCP/LCP/TBT/CLS ruins | 🔧 | este repo |
| [`design-por-referencia`](skills/design-por-referencia/SKILL.md) | **Método anti-vibe-coding pra landings de nível agência**: referências premiadas screenshotadas por seção → prancheta de fotos → 2-3 direções com animação-assinatura → estrutura de landing comprovada → gates de qualidade. O dono só vota e aprova | landing/site "com cara de IA", redesign premium, construir landing a partir de um site de referência | 🔧 | [aliborhothamud/design-por-referencia-skill](https://github.com/aliborhothamud/design-por-referencia-skill) ⭐ AUTORAL, MIT |
| [`llm-purchase-intent`](skills/llm-purchase-intent/SKILL.md) | **Intenção de compra com painel sintético de IA** pelo método SSR (Maier et al. 2025, PyMC Labs + Colgate-Palmolive): 100 personas sorteadas do seu público respondem em texto livre a cada conceito de produto, preço ou plano; o texto vira nota de 1 a 5 por similaridade com frases-âncora. Compara conceitos lado a lado (pareado, com intervalo de confiança) e levanta objeções e o que faria a pessoa comprar. Ordena ideias, não prevê conversão | testar preço, plano pago, paywall ou assinatura antes de ter cliente para perguntar; "qual conceito converte mais" | 🔧 | [aliborhothamud/llm-purchase-intent](https://github.com/aliborhothamud/llm-purchase-intent) ⭐ AUTORAL, MIT |

```bash
# instalar a lighthouse-95:
mkdir -p ~/.claude/skills/lighthouse-95
curl -o ~/.claude/skills/lighthouse-95/SKILL.md https://raw.githubusercontent.com/aliborhothamud/claude-melhores-skills/master/skills/lighthouse-95/SKILL.md

# instalar a design-por-referencia (repo próprio):
npx skills add aliborhothamud/design-por-referencia-skill -g

# instalar a llm-purchase-intent (repo próprio; precisa de Python 3 e do CLI claude):
npx skills add aliborhothamud/llm-purchase-intent -g
```

---

## 🙏 Fontes & créditos

Toda skill acima é obra dos autores abaixo. Este catálogo só organiza e recomenda. Instale da fonte e respeite a licença de cada uma.

| Fonte | O que traz | Licença | Instalar |
|---|---|---|---|
| [obra/superpowers](https://github.com/obra/superpowers) | Processo (brainstorming, TDD, debugging, planos) | ver repo | `/plugin marketplace add` |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 48 skills de marketing | MIT | `npx skills add coreyhaines31/marketingskills@<skill>` |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | 10 skills de motion & design engineering (autor do Sonner/Vaul) | MIT | `npx skills add emilkowalski/skills --skill <skill>` |
| [Leonxlnx/taste-skill-classics](https://github.com/Leonxlnx/taste-skill-classics) | 6 skills de direção estética anti-slop (a versão com dials + 5 direções fechadas) | MIT | `npx skills add https://github.com/Leonxlnx/taste-skill-classics --skill <skill>` |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | 8 garimpadas de um harness de 300+ skills (auditoria, higiene de setup, Vite, demo em vídeo, doc viva, versão de MCP) | MIT | `npx skills add https://github.com/affaan-m/ECC --skill <skill>` |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | Diagrama editorial com marca, 45 tipos, HTML+SVG+PNG | MIT | `npx skills add cathrynlavery/diagram-design` |
| [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) | Conceito técnico explicado como máquina isométrica | MIT | `npx skills add wheresryan22/anatomy -g` |
| [DominikScholz/open-bot-avatar](https://github.com/DominikScholz/open-bot-avatar) | Avatar 3D animado de agente a partir de uma silhueta SVG + olhos (`generate-avatar`); editor web em dominikscholz.github.io/open-bot-avatar | MIT | `git clone` do repo + `ln -s "$PWD/skills/generate-avatar" ~/.claude/skills/generate-avatar` (o validador usa o repo inteiro) |
| [achimala/dream-loop](https://github.com/achimala/dream-loop) | Loop imagem-alvo × screenshot ao vivo com crítico em subagente (`dream-loop`); precisa de geração de imagem e visão, Blender opcional | MIT | `npx skills add achimala/dream-loop` |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Código enxuto (ponytail, ponytail-debt) | MIT | `npx skills add DietrichGebert/ponytail --skill <skill>` *(só as skills, sem os hooks do plugin)* |
| [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) | Engenharia reversa de vídeo tomada por tomada + plano de remake | Apache-2.0 | `pip install "rea-video[ocr] @ git+https://github.com/JuneYaooo/rea-video"` + copiar `skills/rea-video/` |
| [jordanrendric/claude-video-vision](https://github.com/jordanrendric/claude-video-vision) | Plugin: o Claude assiste vídeo (frames + fala transcrita) | MIT | `/plugin marketplace add https://github.com/jordanrendric/claude-video-vision` + `/plugin install claude-video-vision` |
| [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) | 9 skills que transformam um repo em grafo de conhecimento + painel web | MIT | `/plugin marketplace add Egonex-AI/Understand-Anything` e `/plugin install understand-anything` |
| [mjmirza/app-store-compliance](https://github.com/mjmirza/app-store-compliance) | Plugin: auditoria pré-envio App Store / Google Play + hook que trava envio com risco crítico | OpenRoots ORA 2.3 | `claude plugin marketplace add mjmirza/app-store-compliance` + `claude plugin install app-store-compliance@app-store-compliance-marketplace` |
| [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 24 de 177: forecast, dados, pesquisa e farmacologia | MIT *(pesos do TimesFM 2.5: Apache-2.0; os do 3.0 são não comerciais)* | `npx skills add https://github.com/K-Dense-AI/scientific-agent-skills --skill <skill>` |
| [alexsmedile/hormozi-skills](https://github.com/alexsmedile/hormozi-skills) | 18 skills de oferta, preço e pitch | MIT | `/plugin marketplace add alexsmedile/hormozi-skills` |
| [ohmyjahh/xquads-squads](https://github.com/ohmyjahh/xquads-squads) | 15 squads de agentes-persona | MIT (declarado nas skills) | `bash install.sh` |
| [morluto/rea](https://github.com/morluto/rea) | Engenharia reversa de app e binário (MCP + skill) | MIT | `npx rea-agents setup` |
| [social-media-skills/skills](https://github.com/social-media-skills/skills) | 106 skills de social media (plugin) | MIT | `/plugin marketplace add social-media-skills/skills` |
| [shadcn/improve](https://github.com/shadcn/improve) | Consultor read-only que escreve plano pra outro agente executar | MIT | `npx skills add https://github.com/shadcn/improve --skill improve` |
| [tryopendata/skills](https://github.com/tryopendata/skills) | `svg-design` — logo e ícone escritos direto em SVG | MIT | `/plugin marketplace add tryopendata/skills` |
| [latent-spaces/brag](https://github.com/latent-spaces/brag) | Projeto pronto → vídeo de lançamento | MIT *(a trilha inclusa é de terceiro — ver aviso na seção Vídeo)* | `npx skills add https://github.com/latent-spaces/brag --skill brag` |
| [matheusgobbi.com](https://matheusgobbi.com) | `video-de-lancamento` — vídeo de lançamento premium (Matheus Gobbi) | não declarada *(só link; não redistribuir)* | baixar o zip no site e descompactar em `~/.claude/skills/video-de-lancamento/` |
| [matheusgobbi.com/skills](https://matheusgobbi.com/skills) | Pack "Luz, câmera, prompt" — 7 skills de vídeo (Matheus Gobbi) | 💳 paga, uso próprio *(só link; não redistribuir)* | comprar no site e seguir o guia do zip |
| [zarazhangrui/frontend-slides](https://github.com/zarazhangrui/frontend-slides) | Deck HTML animado; converte PPT/PPTX | MIT | `npx skills add https://github.com/zarazhangrui/frontend-slides --skill frontend-slides` |
| [raphaelsalaja/skill](https://github.com/raphaelsalaja/skill) | 3 auditoras de motion (12 princípios, AnimatePresence, pseudo-elementos) | ⚠️ sem licença declarada | `npx skills add https://github.com/raphaelsalaja/skill --skill <skill>` |
| [0xdesign/design-plugin](https://github.com/0xdesign/design-plugin) | `design-lab` — 5 variações de UI + plano | ⚠️ sem licença declarada | `npx skills add https://github.com/0xdesign/design-plugin --skill design-lab` |
| [phuryn/pm-skills](https://github.com/phuryn/pm-skills) | Metodologia de produto/PM | MIT | `npx skills add phuryn/pm-skills@<skill>` |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Fluxo de engenharia (to-spec, prototype, diagnosing-bugs, research, teach) | MIT | `npx skills add mattpocock/skills --skill <skill> -g` |
| [remotion-dev/skills](https://github.com/remotion-dev/skills) | Vídeo em React | Remotion (não-MIT) | `npx skills add remotion-dev/skills@<skill>` |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | Vídeo em HTML (7 skills) | Apache-2.0 | `claude plugin marketplace add heygen-com/hyperframes` · ou `npx hyperframes skills update` |
| [supabase/agent-skills](https://github.com/supabase/agent-skills) | Supabase oficial | ver repo | `npx skills add supabase/agent-skills@supabase` |
| [cap-go/capacitor-skills](https://github.com/cap-go/capacitor-skills) | Capacitor best practices | ver repo | `npx skills add cap-go/capacitor-skills@capacitor-best-practices` |
| [capawesome-team/skills](https://github.com/capawesome-team/skills) | Plugins Capacitor | ver repo | `npx skills add capawesome-team/skills@capacitor-plugins` |
| [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | Integrações (fal, stripe, sentry, gsap, typefully…) | mistas | `npx skills add VoltAgent/awesome-agent-skills@<skill>` |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | Auditoras de UI/eng (web-design-guidelines, react-best-practices…) | MIT | `npx skills add vercel-labs/agent-skills` |
| [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | Produtividade de founder (capture, weekly-review, deep-work, roast, meetings, reflect, handoff) | MIT | `npx skills add alirezarezvani/claude-skills` |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Economia de token (caveman, commit, review, compress, cavecrew, stats) | MIT | `npx -y github:JuliusBrussee/caveman` |
| [makenotion/claude-code-notion-plugin](https://github.com/makenotion/claude-code-notion-plugin) | Skills do Notion | ver repo | ver repo |
| [jeffallan/claude-skills](https://github.com/jeffallan/claude-skills) | Dev specialists (react-expert, typescript-pro, secure-code-guardian, prompt-engineer) | ver repo | `npx skills add jeffallan/claude-skills@<skill>` |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Suíte de UI/UX (não alucina interface) | MIT | via skills.sh |
| [yusufkaraaslan/Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers) | Fábrica de skills (skill-builder / MCP) | ver repo | ver repo |
| [Anthropic](https://github.com/anthropics/skills) | frontend-design, canvas-design (oficiais) | Apache 2.0 | vêm com o Claude Code |
| [anthropics/claude-for-legal](https://github.com/anthropics/claude-for-legal) | 151 skills legais em 12 plugins (oficial) | ver repo | `/plugin marketplace add anthropics/claude-for-legal` |
| [Xcode (Apple)](https://developer.apple.com/xcode/) | Plugin oficial: MCP do Xcode + 16 skills da Apple (build, simulador, preview SwiftUI, docs) | Apple (vem com o Xcode) | `claude plugin install xcode@claude-plugins-official` (no Terminal) |
| [petrkindlmann/qa-skills](https://github.com/petrkindlmann/qa-skills) | 21 skills de QA e automação de testes | MIT | `npx skills add petrkindlmann/qa-skills <skill>` |
| [canva-sdks/canva-skills](https://github.com/canva-sdks/canva-skills) | 7 skills oficiais da Canva | Apache-2.0 | `/plugin marketplace add canva-sdks/canva-skills` |
| [tenfoldmarc/carousel-suite-skill](https://github.com/tenfoldmarc/carousel-suite-skill) | Carrossel de Instagram renderizado em PNG (4) | ⚠️ sem licença declarada | clone + copiar as 4 pastas `carousel*` |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Plugin que corta custo por repositório (loop guard, corte de ferramentas, micro-skills) | Apache-2.0 | clone + `claude plugin marketplace add "$PWD/TokenEconomizer"` |
| [blacktwist/social-media-skills](https://github.com/blacktwist/social-media-skills) | 14 skills de redes sociais | MIT | `npx skills add blacktwist/social-media-skills --skill <skill>` |
| [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) | 5 skills de Obsidian (oficial) | MIT | `npx skills add obsidianmd/obsidian-skills --skill <skill>` |
| [Gabberflast/academic-pptx-skill](https://github.com/Gabberflast/academic-pptx-skill) | Apresentação formal em .pptx | MIT | `npx skills add Gabberflast/academic-pptx-skill` |
| [mukul975/Anthropic-Cybersecurity-Skills](https://github.com/mukul975/Anthropic-Cybersecurity-Skills) | 8 skills de segurança (não é oficial) | Apache-2.0 | `npx skills add mukul975/Anthropic-Cybersecurity-Skills --skill <skill>` |
| [Orchestra-Research/AI-Research-SKILLs](https://github.com/Orchestra-Research/AI-Research-SKILLs) | 3 skills de pesquisa (ARA) | MIT | clone + copiar as pastas de `22-agent-native-research-artifact/` |
| [nolly-studio/cult-ui](https://github.com/nolly-studio/cult-ui) | `components-build` | MIT | `npx skills add nolly-studio/cult-ui --skill components-build` |
| [ibelick/skills](https://github.com/ibelick/skills) | `fixing-motion-performance` | MIT | `npx skills add ibelick/skills --skill fixing-motion-performance` |
| [Moh4696/cinematic-skill](https://github.com/Moh4696/cinematic-skill) | `cinematic-film` | MIT | `npx skills add Moh4696/cinematic-skill --skill cinematic-film` |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | `ascii-video` | MIT | `npx skills add NousResearch/hermes-agent --skill ascii-video` |
| [thibaud360/dotfx](https://github.com/thibaud360/dotfx) | `dotfx` | MIT | `npx skills add thibaud360/dotfx --skill dotfx` |
| [charlie947/motion-graphics-skills](https://github.com/charlie947/motion-graphics-skills) | `launch-video` | MIT | `npx skills add charlie947/motion-graphics-skills --skill launch-video` |
| [seeconever/motion-studio](https://github.com/seeconever/motion-studio) | `motion-studio` | MIT | `npx skills add seeconever/motion-studio --skill motion-studio` |
| [xikhar/papercraft](https://github.com/xikhar/papercraft) | `papercraft` | MIT | `npx skills add xikhar/papercraft` |
| [JDhruv14/line-art-animation](https://github.com/JDhruv14/line-art-animation) | `line-art-animation` | MIT | clone + `claude plugin marketplace add "$PWD/line-art-animation"` |
| [JamesDimachkie/make-the-film](https://github.com/JamesDimachkie/make-the-film) | `make-the-film` | Apache-2.0 | clone e copie a pasta da skill para `~/.claude/skills/` |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | `cinetic`, `cinetic-studio` | MIT | clone e copie a pasta da skill para `~/.claude/skills/` |
| [sarpstar/cinecode](https://github.com/sarpstar/cinecode) | `cinecode` | MIT | clone e copie a pasta da skill para `~/.claude/skills/` |
| [Rudywizz/rudywizz-motion](https://github.com/Rudywizz/rudywizz-motion) | `rudywizz-motion` | MIT | clone e copie a pasta da skill para `~/.claude/skills/` |
| [michaelheina/threejs-cinematic-skill-for-agents](https://github.com/michaelheina/threejs-cinematic-skill-for-agents) | `threejs-cinematic-scenes` | MIT | clone e copie a pasta da skill para `~/.claude/skills/` |
| [dr-jun/3d-showdeck](https://github.com/dr-jun/3d-showdeck) | `3d-showdeck` | MIT | clone e copie a pasta da skill para `~/.claude/skills/` |
| [felixpy/vitrine](https://github.com/felixpy/vitrine) | 5 skills `vitrine-*` | MIT | clone e copie a pasta da skill para `~/.claude/skills/` |
| [artemnovitckii/claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills) | Plugin com 16 estilos de cena para Reel | MIT | `/plugin marketplace add artemnovitckii/claude-animation-skills` |
| [thomasmillercarr/match-cut-skill](https://github.com/thomasmillercarr/match-cut-skill) | `match-cut` | ⚠️ sem licença declarada | clone + copiar a pasta |
| [Gabriel Zim](https://gabrielzim.com.br/pack3D) | `dopamine` (Pack Skill 3D) | 💳 liberado por doação; não redistribua | página do autor |
| [pbakaus](https://github.com/pbakaus) (impeccable) · [alchaincyf](https://github.com/alchaincyf) (huashu-design) · [op7418](https://github.com/op7418) (logo-generator) · [nidhinjs](https://github.com/nidhinjs) (prompt-master) · [mvanhorn](https://github.com/mvanhorn) (last30days) · [Hardik Pandya](https://hvpandya.com) (stop-slop) | Design, prompt, research, texto | ver cada repo | via skills.sh |

> As licenças variam. Antes de usar comercialmente, cheque a licença no repositório de origem — em especial Remotion (não-MIT) e as integrações que exigem conta paga (fal, stripe, sentry).

---

## 📄 Sobre este catálogo
A **curadoria** (textos, organização, recomendações) é livre pra usar e compartilhar. As **skills** pertencem aos seus autores. Achou uma skill boa que não está aqui? Manda um PR.
