# 🧬 Receita para recriar: Navegador SK

_Gerada sem IA, lendo 157 arquivo(s). Serve para remontar este app como HTML modular — com qualquer IA, um arquivo por vez._

## 1. O que é

- **Nome:** Navegador SK
- **Partes de código:** 90 (13 tela, 74 logica, 1 servidor, 0 dados, 2 estilo)
- **Tem servidor (rotas /api):** sim — veja o passo do servidor
- **Peças de fora (bibliotecas):** @capacitor/cli, @neondatabase/serverless, @replit/vite-plugin-runtime-error-modal, @workspace/db, child_process, crypto, electron, express, fs, http, mammoth, msedge-tts, net, os, path, pg, react, vite, ws

## 2. Estrutura modular proposta

```
index.html            ← a página; chama os módulos NA ORDEM
css/app.css           ← o visual
js/00-core.js         ← a "locomotiva": cria window.APP (registrar, guardar, avisar)
js/10-ai-code-studio.js← Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite a (era app/ferramentas/ai-code-studio.js)
js/15-base.js         ← Navegador SK — 00-base.js: peças comuns (era app/ferramentas/ai-studio/ferramentas/navegador-sk/js/00-base.js)
js/20-busca.js        ← Navegador SK — 10-busca.js: busca o site. No APK: direto (o Android nã (era app/ferramentas/ai-studio/ferramentas/navegador-sk/js/10-busca.js)
js/25-traducao.js     ← Navegador SK — 20-traducao.js: traduz para o português, de graça (trad (era app/ferramentas/ai-studio/ferramentas/navegador-sk/js/20-traducao.js)
js/30-leitura.js      ← Navegador SK — 30-leitura.js: tira só o texto principal da página (mod (era app/ferramentas/ai-studio/ferramentas/navegador-sk/js/30-leitura.js)
js/35-pagina.js       ← Navegador SK — 40-pagina.js: mostra o site aqui dentro (🌐 Página) ou  (era app/ferramentas/ai-studio/ferramentas/navegador-sk/js/40-pagina.js)
js/40-guardar.js      ← Navegador SK — 50-guardar.js: favoritos, histórico, páginas guardadas  (era app/ferramentas/ai-studio/ferramentas/navegador-sk/js/50-guardar.js)
js/45-inicio.js       ← Navegador SK — 90-inicio.js: liga os botões e reabre a última página ( (era app/ferramentas/ai-studio/ferramentas/navegador-sk/js/90-inicio.js)
js/50-editor-projeto.js← 💻 Editor ↔ Projeto ↔ Terminal — AI Studio (04/12) O 💻 Editor agora t (era app/ferramentas/ai-studio/js/editor-projeto.js)
js/55-guia-maikon.js  ← 🧭 Guia das ferramentas do Maikon — o MESMO texto em todos os apps (Mi (era app/ferramentas/ai-studio/js/lib/guia-maikon.js)
js/60-pc-acoes.js     ← AI Studio — pc-acoes.js (01/12) ⚡ AÇÕES NO TERMINAL, num toque — o "te (era app/ferramentas/ai-studio/js/pc-acoes.js)
js/65-pc-extras.js    ← logica (era app/ferramentas/ai-studio/js/pc-extras.js)
js/70-ponte-pai.js    ← 🔗 Ponte com quem abriu o AI Studio (Caça-Bug, jurídico…) — 04/12 Fala (era app/ferramentas/ai-studio/js/ponte-pai.js)
js/75-regras-resumo.js← ⚖️ Regras + 📌 Mini resumo — AI Studio (02/12) - Escolhe as INSTRUÇÕES (era app/ferramentas/ai-studio/js/regras-resumo.js)
js/80-rodar-projeto.js← ▶ Rodar meu projeto · 🧩 Juntar num HTML — AI Studio (04/12) Um lugar  (era app/ferramentas/ai-studio/js/rodar-projeto.js)
js/85-zip-indice.js   ← 📑 Índice do zip — AI Studio (04/12) Antes de mandar um projeto .zip p (era app/ferramentas/ai-studio/js/zip-indice.js)
js/90-juntar.js       ← -*- coding: utf-8 -*- (era app/ferramentas/ai-studio/kits/juntar.py)
js/91-organizar.js    ← -*- coding: utf-8 -*- (era app/ferramentas/ai-studio/kits/organizar.py)
js/92-servir.js       ← -*- coding: utf-8 -*- (era app/ferramentas/ai-studio/kits/servir.py)
js/93-voz-francisco.js← !/usr/bin/env python3 -*- coding: utf-8 -*- (era app/ferramentas/ai-studio/kits/voz-francisco.py)
js/94-segredos.js     ← 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem par (era app/ferramentas/ai-studio/lib/segredos.js)
js/95-analisador-corretor.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/analisador-corretor.js)
js/96-analisador-projeto.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/analisador-projeto.js)
js/97-analisador-universal.js← Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite a (era app/ferramentas/analisador-universal.js)
js/98-caca-sql.js     ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/caca-sql.js)
js/98-catalogador.js  ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/catalogador.js)
js/98-cirurgiao-juridico.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cirurgiao-juridico.js)
js/98-cirurgiao.js    ← Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite a (era app/ferramentas/cirurgiao.js)
js/98-comparador-versoes.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/comparador-versoes.js)
js/98-corretor-auto.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/corretor-auto.js)
js/98-dependencias.js ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/dependencias.js)
js/98-desembrulhar.js ← Ferramenta do Caça-Bug — vinda do Laboratório (16/11) (era app/ferramentas/desembrulhar.js)
js/98-dissecador.js   ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/dissecador.js)
js/98-dividir-juntar.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/dividir-juntar.js)
js/98-gerador-eas.js  ← Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite a (era app/ferramentas/gerador-eas.js)
js/98-leitor.js       ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/leitor.js)
js/98-mapeador.js     ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/mapeador.js)
js/98-montar.js       ← Monta ferramentas/*.js do Caça-Bug a partir dos HTML originais (sem me (era app/ferramentas/montar.py)
js/98-oficina-v4.js   ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/oficina-v4.js)
js/98-playground.js   ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/playground.js)
js/98-preparador.js   ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/preparador.js)
js/98-procurar.js     ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/procurar.js)
js/98-projeto-lab.js  ← Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite a (era app/ferramentas/projeto-lab.js)
js/98-pwa.js          ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/pwa.js)
js/98-raiox-pacotes.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/raiox-pacotes.js)
js/98-raiox-zip.js    ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/raiox-zip.js)
js/98-raiox.js        ← Ferramenta do Caça-Bug — vinda do Laboratório (16/11) (era app/ferramentas/raiox.js)
js/98-scanner-pro.js  ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/scanner-pro.js)
js/98-triagem.js      ← Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite a (era app/ferramentas/triagem.js)
js/98-zip.js          ← Caça-Bug — 20-zip.js (o mesmo do Mini SK) Lê e cria arquivos .zip SEM  (era app/js/20-zip.js)
js/98-projeto.js      ← Caça-Bug — 30-projeto.js Projetos: importar (.zip, arquivos soltos ou  (era app/js/30-projeto.js)
js/98-ferramentas.js  ← Caça-Bug — 40-ferramentas.js Abre cada ferramenta (Cirurgião, Projeto  (era app/js/40-ferramentas.js)
js/98-organizar.js    ← Caça-Bug — 45-organizar.js Aba 🗂️ Organizar: pega o projeto em uso (a (era app/js/45-organizar.js)
js/98-limpo.js        ← Caça-Bug 1.4 — 46-limpo.js · 🧼 ZIP LIMPO (16/11) Projeto baixado da R (era app/js/46-limpo.js)
js/98-abrir-github.js ← Caça-Bug 2.0 — 47-abrir-github.js (03/12) ▶ ABRIR O APP: roda um proje (era app/js/47-abrir-github.js)
js/98-relatorios.js   ← Caça-Bug — 50-relatorios.js 📋 Relatórios guardados: cada análise fica (era app/js/50-relatorios.js)
js/98-comparar.js     ← Caça-Bug — 60-comparar.js ⚖️ Comparar versões: escolha 2 ou mais proje (era app/js/60-comparar.js)
js/98-ia.js           ← Caça-Bug — 70-ia.js · 🤖 IA O MEU CHAT aqui dentro: as suas chaves (Ge (era app/js/70-ia.js)
js/98-terminal.js     ← Caça-Bug 1.4 — 80-terminal.js · 💻 TERMINAL DE VERDADE (16/11) O mesmo (era app/js/80-terminal.js)
js/98-janela-pc.js    ← 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a ja (era app/js/janela-pc.js)
js/98-expo-core.js    ← expo-core.js — ☁️ Consertar um projeto EXPO para gerar APK pelo EAS Us (era app/js/lib/expo-core.js)
js/98-organizar-core.js← logica (era app/js/lib/organizar-core.js)
js/98-plano-core.js   ← logica (era app/js/lib/plano-core.js)
js/98-tema.js         ← 🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os  (era app/js/tema.js)
js/98-faxina.js       ← 🧹 Faxina do computador — SK Jurídico para PC (27/11-X) Tudo em Node,  (era electron/faxina.cjs)
js/98-ponte.js        ← Ponte de arquivos do Mini SK — no PC, o próprio programa liga (no celu (era electron/ponte.cjs)
js/98-terminal.js     ← Terminal do computador para o Mini SK — fala o mesmo "idioma" do ttyd  (era electron/terminal.cjs)
js/98-saude.js        ← 🩺 Saúde do computador — para o Mini SK para PC. Mostra, em português  (era electron/saude.cjs)
js/98-voz.js          ← 🗣 voz.cjs — a voz Francisco GRÁTIS, já DENTRO do programa do PC (não  (era electron/voz.cjs)
js/98-preload-nav.js  ← 🌐 o Navegador do Mini SK só pode pedir uma coisa ao programa: abrir a (era electron/preload-nav.cjs)
js/98-preload.js      ← Conta para o Mini SK que ele está no PC (terminal e ponte já ligados p (era electron/preload.cjs)
js/98-raiox-projetos.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/raiox-projetos.js)
js/98-banco-neon.js   ← Banco de Dados (Neon) — 🗄 Banco de Dados (Neon) v27/11 (era app/ferramentas/ai-studio/ferramentas/banco-neon.html)
js/98-chat-rapido.js  ← Chat IA Pro — Saulo — Chat IA Pro (era app/ferramentas/ai-studio/ferramentas/chat-rapido.html)
js/98-desmontador-backup.js← Restaurador Universal — ♻️ Restaurador Universal v21/11-A (era app/ferramentas/ai-studio/ferramentas/desmontador-backup.html)
js/98-dividir-juntar.js← Mesa: Divisor-22.html + Juntador-2.html (era app/ferramentas/ai-studio/ferramentas/dividir-juntar.html)
js/98-gerenciador-chaves.js← Gerenciador de Chaves — 🔑 Gerenciador de Chaves 27/11 (era app/ferramentas/ai-studio/ferramentas/gerenciador-chaves.html)
js/98-imagem.js       ← Mesa: Medidor-de-Imagem.html + Preparador-pprinfs.html + Conversor-1.h (era app/ferramentas/ai-studio/ferramentas/imagem.html)
js/98-leitor-backup.js← 📂 Leitor Universal de Arquivos — Leitor Universal de Arquivos (era app/ferramentas/ai-studio/ferramentas/leitor-backup.html)
js/98-markdown.js     ← Visualizador de Markdown — Visualizador de Markdown (era app/ferramentas/ai-studio/ferramentas/markdown.html)
js/98-navegador-sk.js ← Navegador SK (era app/ferramentas/ai-studio/ferramentas/navegador-sk/index.html)
js/98-ai-studio.js    ← AI Studio PC — Título (era app/ferramentas/ai-studio/index.html)
js/98-app.js          ← Caça-Bug (era app/index.html)
js/98-navegador.js    ← 🌐 Navegador — Mini SK (era electron/navegador.html)
js/98-inicio.js       ← cacabug-pc (7) — cacabug-pc (7) (era index.html)
js/99-app.js          ← o último: monta a tela com o que embarcou
```

## 3. As partes, uma por uma

| # | Era | Vira | Tipo | O que faz | Usa |
|---|---|---|---|---|---|
| 1 | `app/ferramentas/ai-code-studio.js` | `js/10-ai-code-studio.js` | logica | Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o origina | — |
| 2 | `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/00-base.js` | `js/15-base.js` | logica | Navegador SK — 00-base.js: peças comuns | — |
| 3 | `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/10-busca.js` | `js/20-busca.js` | logica | Navegador SK — 10-busca.js: busca o site. No APK: direto (o Android não tem o bloqueio do  | — |
| 4 | `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/20-traducao.js` | `js/25-traducao.js` | logica | Navegador SK — 20-traducao.js: traduz para o português, de graça (tradutor do Google), man | — |
| 5 | `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/30-leitura.js` | `js/30-leitura.js` | logica | Navegador SK — 30-leitura.js: tira só o texto principal da página (modo leitura) | — |
| 6 | `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/40-pagina.js` | `js/35-pagina.js` | logica | Navegador SK — 40-pagina.js: mostra o site aqui dentro (🌐 Página) ou só o texto (📖 Leitu | — |
| 7 | `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/50-guardar.js` | `js/40-guardar.js` | logica | Navegador SK — 50-guardar.js: favoritos, histórico, páginas guardadas e o menu ⋮ | — |
| 8 | `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/90-inicio.js` | `js/45-inicio.js` | logica | Navegador SK — 90-inicio.js: liga os botões e reabre a última página (sem sumir nada) | — |
| 9 | `app/ferramentas/ai-studio/js/editor-projeto.js` | `js/50-editor-projeto.js` | logica | 💻 Editor ↔ Projeto ↔ Terminal — AI Studio (04/12) O 💻 Editor agora trabalha com PROJETO, | — |
| 10 | `app/ferramentas/ai-studio/js/lib/guia-maikon.js` | `js/55-guia-maikon.js` | logica | 🧭 Guia das ferramentas do Maikon — o MESMO texto em todos os apps (Mini SK, Meu Chat…). A | — |
| 11 | `app/ferramentas/ai-studio/js/pc-acoes.js` | `js/60-pc-acoes.js` | logica | AI Studio — pc-acoes.js (01/12) ⚡ AÇÕES NO TERMINAL, num toque — o "terminal completo" do  | — |
| 12 | `app/ferramentas/ai-studio/js/pc-extras.js` | `js/65-pc-extras.js` | logica | $id, esc, lerPref, gravarPref | — |
| 13 | `app/ferramentas/ai-studio/js/ponte-pai.js` | `js/70-ponte-pai.js` | logica | 🔗 Ponte com quem abriu o AI Studio (Caça-Bug, jurídico…) — 04/12 Fala a mesma "língua" do | — |
| 14 | `app/ferramentas/ai-studio/js/regras-resumo.js` | `js/75-regras-resumo.js` | logica | ⚖️ Regras + 📌 Mini resumo — AI Studio (02/12) - Escolhe as INSTRUÇÕES: padrão do AI Studi | — |
| 15 | `app/ferramentas/ai-studio/js/rodar-projeto.js` | `js/80-rodar-projeto.js` | logica | ▶ Rodar meu projeto · 🧩 Juntar num HTML — AI Studio (04/12) Um lugar só para jogar o códi | — |
| 16 | `app/ferramentas/ai-studio/js/zip-indice.js` | `js/85-zip-indice.js` | logica | 📑 Índice do zip — AI Studio (04/12) Antes de mandar um projeto .zip para a IA, mostra a l | — |
| 17 | `app/ferramentas/ai-studio/kits/juntar.py` | `js/90-juntar.js` | logica | -*- coding: utf-8 -*- | x.css, x.js |
| 18 | `app/ferramentas/ai-studio/kits/organizar.py` | `js/91-organizar.js` | logica | -*- coding: utf-8 -*- | — |
| 19 | `app/ferramentas/ai-studio/kits/servir.py` | `js/92-servir.js` | logica | -*- coding: utf-8 -*- | — |
| 20 | `app/ferramentas/ai-studio/kits/voz-francisco.py` | `js/93-voz-francisco.js` | logica | !/usr/bin/env python3 -*- coding: utf-8 -*- | — |
| 21 | `app/ferramentas/ai-studio/lib/segredos.js` | `js/94-segredos.js` | logica | 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA ne | — |
| 22 | `app/ferramentas/analisador-corretor.js` | `js/95-analisador-corretor.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 1 (2).h | — |
| 23 | `app/ferramentas/analisador-projeto.js` | `js/96-analisador-projeto.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Analisa | — |
| 24 | `app/ferramentas/analisador-universal.js` | `js/97-analisador-universal.js` | logica | Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o origina | — |
| 25 | `app/ferramentas/caca-sql.js` | `js/98-caca-sql.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: caca-sq | — |
| 26 | `app/ferramentas/catalogador.js` | `js/98-catalogador.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Catalog | — |
| 27 | `app/ferramentas/cirurgiao-juridico.js` | `js/98-cirurgiao-juridico.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 8 (2).h | — |
| 28 | `app/ferramentas/cirurgiao.js` | `js/98-cirurgiao.js` | logica | Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o origina | — |
| 29 | `app/ferramentas/comparador-versoes.js` | `js/98-comparador-versoes.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 5.html | — |
| 30 | `app/ferramentas/corretor-auto.js` | `js/98-corretor-auto.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Correto | — |
| 31 | `app/ferramentas/dependencias.js` | `js/98-dependencias.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 3 (2).h | — |
| 32 | `app/ferramentas/desembrulhar.js` | `js/98-desembrulhar.js` | logica | Ferramenta do Caça-Bug — vinda do Laboratório (16/11) | — |
| 33 | `app/ferramentas/dissecador.js` | `js/98-dissecador.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: disseca | — |
| 34 | `app/ferramentas/dividir-juntar.js` | `js/98-dividir-juntar.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: dividir | — |
| 35 | `app/ferramentas/gerador-eas.js` | `js/98-gerador-eas.js` | logica | Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o origina | — |
| 36 | `app/ferramentas/leitor.js` | `js/98-leitor.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: leitor- | — |
| 37 | `app/ferramentas/mapeador.js` | `js/98-mapeador.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: mapeado | — |
| 38 | `app/ferramentas/montar.py` | `js/98-montar.js` | logica | Monta ferramentas/*.js do Caça-Bug a partir dos HTML originais (sem mexer neles). Uso: pyt | — |
| 39 | `app/ferramentas/oficina-v4.js` | `js/98-oficina-v4.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: SK v4.h | — |
| 40 | `app/ferramentas/playground.js` | `js/98-playground.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Playgro | — |
| 41 | `app/ferramentas/preparador.js` | `js/98-preparador.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: prepara | package.json |
| 42 | `app/ferramentas/procurar.js` | `js/98-procurar.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: procura | — |
| 43 | `app/ferramentas/projeto-lab.js` | `js/98-projeto-lab.js` | logica | Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o origina | — |
| 44 | `app/ferramentas/pwa.js` | `js/98-pwa.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Pwa 2 ( | — |
| 45 | `app/ferramentas/raiox-pacotes.js` | `js/98-raiox-pacotes.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 9.html | — |
| 46 | `app/ferramentas/raiox-zip.js` | `js/98-raiox-zip.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: raio-x- | — |
| 47 | `app/ferramentas/raiox.js` | `js/98-raiox.js` | logica | Ferramenta do Caça-Bug — vinda do Laboratório (16/11) | — |
| 48 | `app/ferramentas/scanner-pro.js` | `js/98-scanner-pro.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 7.html | — |
| 49 | `app/ferramentas/triagem.js` | `js/98-triagem.js` | logica | Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o origina | — |
| 50 | `app/js/00-core.js` | css/app.css | logica | Caça-Bug — 00-core.js (a mesma base do Mini SK, com banco próprio) Base de tudo: atalhos,  | — |
| 51 | `app/js/20-zip.js` | `js/98-zip.js` | logica | Caça-Bug — 20-zip.js (o mesmo do Mini SK) Lê e cria arquivos .zip SEM biblioteca externa ( | — |
| 52 | `app/js/30-projeto.js` | `js/98-projeto.js` | logica | Caça-Bug — 30-projeto.js Projetos: importar (.zip, arquivos soltos ou pasta), guardar no a | — |
| 53 | `app/js/40-ferramentas.js` | `js/98-ferramentas.js` | logica | Caça-Bug — 40-ferramentas.js Abre cada ferramenta (Cirurgião, Projeto Lab, Triagem, Perito | — |
| 54 | `app/js/45-organizar.js` | `js/98-organizar.js` | logica | Caça-Bug — 45-organizar.js Aba 🗂️ Organizar: pega o projeto em uso (aquela pasta "embolad | — |
| 55 | `app/js/46-limpo.js` | `js/98-limpo.js` | logica | Caça-Bug 1.4 — 46-limpo.js · 🧼 ZIP LIMPO (16/11) Projeto baixado da Replit vem com tudo:  | — |
| 56 | `app/js/47-abrir-github.js` | `js/98-abrir-github.js` | logica | Caça-Bug 2.0 — 47-abrir-github.js (03/12) ▶ ABRIR O APP: roda um projeto guardado (HTML, c | — |
| 57 | `app/js/50-relatorios.js` | `js/98-relatorios.js` | logica | Caça-Bug — 50-relatorios.js 📋 Relatórios guardados: cada análise fica salva no aparelho,  | — |
| 58 | `app/js/60-comparar.js` | `js/98-comparar.js` | logica | Caça-Bug — 60-comparar.js ⚖️ Comparar versões: escolha 2 ou mais projetos guardados e veja | — |
| 59 | `app/js/70-ia.js` | `js/98-ia.js` | logica | Caça-Bug — 70-ia.js · 🤖 IA O MEU CHAT aqui dentro: as suas chaves (Gemini, Groq, OpenRout | — |
| 60 | `app/js/80-terminal.js` | `js/98-terminal.js` | logica | Caça-Bug 1.4 — 80-terminal.js · 💻 TERMINAL DE VERDADE (16/11) O mesmo terminal do Laborat | — |
| 61 | `app/js/99-app.js` | css/app.css | logica | Caça-Bug — 99-app.js Liga tudo: abas de baixo, tela de Projetos e tela de Diagnóstico | — |
| 62 | `app/js/janela-pc.js` | `js/98-janela-pc.js` | logica | 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a janela ir de 📱 cara d | — |
| 63 | `app/js/lib/expo-core.js` | `js/98-expo-core.js` | logica | expo-core.js — ☁️ Consertar um projeto EXPO para gerar APK pelo EAS Usado pelo Caça-Bug (D | app.json |
| 64 | `app/js/lib/organizar-core.js` | `js/98-organizar-core.js` | logica | base, dir, ext, norm | — |
| 65 | `app/js/lib/plano-core.js` | `js/98-plano-core.js` | logica | ext, uniq, normRota, arvore | — |
| 66 | `app/js/tema.js` | `js/98-tema.js` | logica | 🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os apps do Maikon. Escu | — |
| 67 | `electron/faxina.cjs` | `js/98-faxina.js` | logica | 🧹 Faxina do computador — SK Jurídico para PC (27/11-X) Tudo em Node, dentro do programa ( | — |
| 68 | `electron/ponte.cjs` | `js/98-ponte.js` | logica | Ponte de arquivos do Mini SK — no PC, o próprio programa liga (no celular, roda no Termux) | — |
| 69 | `electron/terminal.cjs` | `js/98-terminal.js` | logica | Terminal do computador para o Mini SK — fala o mesmo "idioma" do ttyd (o do Termux), então | — |
| 70 | `electron/saude.cjs` | `js/98-saude.js` | logica | 🩺 Saúde do computador — para o Mini SK para PC. Mostra, em português simples: espaço nos  | — |
| 71 | `electron/voz.cjs` | `js/98-voz.js` | logica | 🗣 voz.cjs — a voz Francisco GRÁTIS, já DENTRO do programa do PC (não precisa de Python).  | — |
| 72 | `electron/main.cjs` | css/app.css | logica | Mini SK para PC — abre o Mini SK numa janela própria e liga, por dentro: - o 💻 Terminal d | ponte.cjs, terminal.cjs, faxina.cjs, saude.cjs |
| 73 | `electron/preload-nav.cjs` | `js/98-preload-nav.js` | logica | 🌐 o Navegador do Mini SK só pode pedir uma coisa ao programa: abrir a página no navegador | — |
| 74 | `electron/preload.cjs` | `js/98-preload.js` | logica | Conta para o Mini SK que ele está no PC (terminal e ponte já ligados pelo programa) | — |
| 75 | `app/ferramentas/raiox-projetos.js` | `js/98-raiox-projetos.js` | servidor | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Raio-X  | importar, toolbar, chat |
| 76 | `app/ferramentas/ai-studio/ferramentas/banco-neon.html` | `js/98-banco-neon.js` | tela | Banco de Dados (Neon) — 🗄 Banco de Dados (Neon) v27/11 | — |
| 77 | `app/ferramentas/ai-studio/ferramentas/chat-rapido.html` | `js/98-chat-rapido.js` | tela | Chat IA Pro — Saulo — Chat IA Pro | — |
| 78 | `app/ferramentas/ai-studio/ferramentas/desmontador-backup.html` | `js/98-desmontador-backup.js` | tela | Restaurador Universal — ♻️ Restaurador Universal v21/11-A | — |
| 79 | `app/ferramentas/ai-studio/ferramentas/dividir-juntar.html` | `js/98-dividir-juntar.js` | tela | Mesa: Divisor-22.html + Juntador-2.html | — |
| 80 | `app/ferramentas/ai-studio/ferramentas/gerenciador-chaves.html` | `js/98-gerenciador-chaves.js` | tela | Gerenciador de Chaves — 🔑 Gerenciador de Chaves 27/11 | — |
| 81 | `app/ferramentas/ai-studio/ferramentas/imagem.html` | `js/98-imagem.js` | tela | Mesa: Medidor-de-Imagem.html + Preparador-pprinfs.html + Conversor-1.html | — |
| 82 | `app/ferramentas/ai-studio/ferramentas/leitor-backup.html` | `js/98-leitor-backup.js` | tela | 📂 Leitor Universal de Arquivos — Leitor Universal de Arquivos | — |
| 83 | `app/ferramentas/ai-studio/ferramentas/markdown.html` | `js/98-markdown.js` | tela | Visualizador de Markdown — Visualizador de Markdown | — |
| 84 | `app/ferramentas/ai-studio/ferramentas/navegador-sk/css/estilo.css` | css/app.css | estilo | — | — |
| 85 | `app/ferramentas/ai-studio/ferramentas/navegador-sk/index.html` | `js/98-navegador-sk.js` | tela | Navegador SK | manifest.json, icone.svg, estilo.css, 00-base.js |
| 86 | `app/ferramentas/ai-studio/index.html` | `js/98-ai-studio.js` | tela | AI Studio PC — Título | guia-maikon.js, jszip.min.js, segredos.js, pc-extras.js |
| 87 | `app/css/app.css` | css/app.css | estilo | Caça-Bug — aparência. Cores do Mini SK (escuro), letras legíveis no celular | — |
| 88 | `app/index.html` | `js/98-app.js` | tela | Caça-Bug | app.css, manifest.json, favicon.ico, icon.svg |
| 89 | `electron/navegador.html` | `js/98-navegador.js` | tela | 🌐 Navegador — Mini SK | — |
| 90 | `index.html` | `js/98-inicio.js` | tela | cacabug-pc (7) — cacabug-pc (7) | manifest.json, favicon.ico, icon.svg, apple-touch-icon.png |

## 4. Montar passo a passo (cada bloco é um pedido pronto: 📋 Copiar → colar na IA)

### Passo 0 — combinar as regras com a IA

```text
Vamos recriar o app "Navegador SK" como HTML MODULAR, que abre pelo index.html, sem servidor e sem nada da Replit.
Regras: (1) index.html chama os arquivos js/ na ordem, antes do </body>; (2) js/00-core.js cria window.APP com APP.registrar(modulo), APP.guardar(chave, valor) em IndexedDB/localStorage e APP.avisar(texto); (3) cada arquivo js/NN-nome.js cuida de UM assunto, começa com (function (APP) { e termina com })(window.APP); (4) js/99-app.js vem por último e monta a tela com os módulos registrados; (5) textos em português do Brasil.
Vou pedir UM arquivo por vez. Responda só com o arquivo completo, sem cortar nada. Primeiro: crie index.html, css/app.css e js/00-core.js.
```

### Passo 1 — `js/10-ai-code-studio.js` (era `app/ferramentas/ai-code-studio.js`, 3 linhas)

```text
Crie js/10-ai-code-studio.js. Ele faz: Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o original e rode montar.py).
No app original ele tinha estas funções/partes: est, uid, isMobile, escapeHtml, copyText, activeConv, MODULE_Storage, save, saveSoon, load, normMemory, stamp, download, exportAll, importBackup, handleImport, MODULE_Provider, models.
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, https://api.anthropic.com/v1/models?limit=100, https://google.serper.dev/search. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 2 — `js/15-base.js` (era `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/00-base.js`, 39 linhas)

```text
Crie js/15-base.js. Ele faz: Navegador SK — 00-base.js: peças comuns.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 3 — `js/20-busca.js` (era `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/10-busca.js`, 69 linhas)

```text
Crie js/20-busca.js. Ele faz: Navegador SK — 10-busca.js: busca o site. No APK: direto (o Android não tem o bloqueio do navegador). No navegador: tenta direto e depois a CASCATA de proxies grátis (a mesma do extrator do Gemini, que funciona): AllOrigins → corsproxy.io → CodeTabs → AllOrigins (cru). Último recurso: leitor r.jina.ai (só o texto).
No app original ele tinha estas funções/partes: comTempo, pareceHtml, lerTexto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 4 — `js/25-traducao.js` (era `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/20-traducao.js`, 47 linhas)

```text
Crie js/25-traducao.js. Ele faz: Navegador SK — 20-traducao.js: traduz para o português, de graça (tradutor do Google), mantendo a página.
No app original ele tinha estas funções/partes: tradTexto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 5 — `js/30-leitura.js` (era `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/30-leitura.js`, 35 linhas)

```text
Crie js/30-leitura.js. Ele faz: Navegador SK — 30-leitura.js: tira só o texto principal da página (modo leitura).
No app original ele tinha estas funções/partes: limpa.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 6 — `js/35-pagina.js` (era `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/40-pagina.js`, 120 linhas)

```text
Crie js/35-pagina.js. Ele faz: Navegador SK — 40-pagina.js: mostra o site aqui dentro (🌐 Página) ou só o texto (📖 Leitura), com tradução.
No app original ele tinha estas funções/partes: modo, traduzir, linkReal, montarPagina, montarLeitura, mostrar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 7 — `js/40-guardar.js` (era `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/50-guardar.js`, 78 linhas)

```text
Crie js/40-guardar.js. Ele faz: Navegador SK — 50-guardar.js: favoritos, histórico, páginas guardadas e o menu ⋮.
No app original ele tinha estas funções/partes: favs, pintarFavs, textoAtual, titulo, precisa.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 8 — `js/45-inicio.js` (era `app/ferramentas/ai-studio/ferramentas/navegador-sk/js/90-inicio.js`, 22 linhas)

```text
Crie js/45-inicio.js. Ele faz: Navegador SK — 90-inicio.js: liga os botões e reabre a última página (sem sumir nada).
No app original ele tinha estas funções/partes: pintarModo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 9 — `js/50-editor-projeto.js` (era `app/ferramentas/ai-studio/js/editor-projeto.js`, 166 linhas)

```text
Crie js/50-editor-projeto.js. Ele faz: 💻 Editor ↔ Projeto ↔ Terminal — AI Studio (04/12) O 💻 Editor agora trabalha com PROJETO, não só com um arquivo: • 📦 Projeto: traz um zip, vários arquivos, uma pasta ou o projeto do Caça-Bug — CADA ARQUIVO VIRA UMA ABA com o caminho certo (css/estilo.css, js/app.js…), sem embolar. Projeto grande abre o 📑 índice para escolher.
No app original ele tinha estas funções/partes: toast, langDe, tirarPastaDeFora, lerArquivos, doCacaBug, carregarNoEditor, projetoDasAbas, rodar, baixarZip, noTerminal, trazerDoPC, indice, escolherFonte, temCB, lidar, montar.
Ele chamava estes endereços: http://127.0.0.1:. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 10 — `js/55-guia-maikon.js` (era `app/ferramentas/ai-studio/js/lib/guia-maikon.js`, 118 linhas)

```text
Crie js/55-guia-maikon.js. Ele faz: 🧭 Guia das ferramentas do Maikon — o MESMO texto em todos os apps (Mini SK, Meu Chat…). A IA de cada app lê isto sozinha: assim ela já sabe o que ele tem, para que serve cada coisa, e quando é melhor mandar para outra ferramenta ou "levar para o Claude". Para atualizar: troque este arquivo nos apps (o Claude manda a versão nova junto).
No app original ele tinha estas funções/partes: resumoParaClaude, esconder.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 11 — `js/60-pc-acoes.js` (era `app/ferramentas/ai-studio/js/pc-acoes.js`, 106 linhas)

```text
Crie js/60-pc-acoes.js. Ele faz: AI Studio — pc-acoes.js (01/12) ⚡ AÇÕES NO TERMINAL, num toque — o "terminal completo" do Laboratório, dentro do AI Studio: 📱 Celular (Termux): 🧰 Verificar e instalar · 🦙 Ligar Ollama · 🦙 Modelos · 🗣 Voz Francisco · 🧹 Faxina do celular · 📦 Kits 💻 PC: 🧰 Verificar e instalar · 🦙 Ligar Ollama · 🦙 Modelos · 🩺 Saúde do PC · 🧹 Limpar temporários / cache do npm · 📦 Kits.
No app original ele tinha estas funções/partes: $id, toast, pausa, ligado, mandar, escrever, b64, kit, escreverArquivo, precisaLigado, barra.
Ele chamava estes endereços: kits/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 12 — `js/65-pc-extras.js` (era `app/ferramentas/ai-studio/js/pc-extras.js`, 330 linhas)

```text
Crie js/65-pc-extras.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: $id, esc, lerPref, gravarPref, toast, decodificar, fotoEmTexto, carregarTesseract, ocr, registrar, tabelaDesempenho, vozNatural, limparTexto, pedacos, falarNatural, botaoCalar, vozBoaDoAparelho, ligarVoz.
Ele chamava estes endereços: http://127.0.0.1:7790/falar. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 13 — `js/70-ponte-pai.js` (era `app/ferramentas/ai-studio/js/ponte-pai.js`, 22 linhas)

```text
Crie js/70-ponte-pai.js. Ele faz: 🔗 Ponte com quem abriu o AI Studio (Caça-Bug, jurídico…) — 04/12 Fala a mesma "língua" do Meu Chat: avisa {labChatPronto:true} quando abre e recebe {labMsg:{texto, juntar}} para pôr o texto na caixa. Também recebe {aisTexto:'...'}.
No app original ele tinha estas funções/partes: colar, avisar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 14 — `js/75-regras-resumo.js` (era `app/ferramentas/ai-studio/js/regras-resumo.js`, 146 linhas)

```text
Crie js/75-regras-resumo.js. Ele faz: ⚖️ Regras + 📌 Mini resumo — AI Studio (02/12) - Escolhe as INSTRUÇÕES: padrão do AI Studio, as REGRAS DO JURÍDICO (as mesmas do ⚡ Processar, já com o que você mudou na aba 📜) ou uma regra sua. - 📌 MINI RESUMO: um texto curto que vai junto em toda mensagem (no lugar de carregar backup).
No app original ele tinha estas funções/partes: ler, guardar, aviso, motor, montarJur, instrucoes, ligar, painelHTML, pintar, abrir, fechar, gerarResumo, usarAcao, iniciar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 15 — `js/80-rodar-projeto.js` (era `app/ferramentas/ai-studio/js/rodar-projeto.js`, 181 linhas)

```text
Crie js/80-rodar-projeto.js. Ele faz: ▶ Rodar meu projeto · 🧩 Juntar num HTML — AI Studio (04/12) Um lugar só para jogar o código MODULAR (um .zip, vários arquivos ou uma pasta) e: • ▶ SERVIR (abrir rodando, como na Replit): - no PC: os arquivos vão para C:\Mini-SK\NOME e abrem pelo próprio programa (não precisa de Python);.
No app original ele tinha estas funções/partes: toast, pausa, termuxLigado, nomeProj, esc, b64u8, ler, cacaBug, doCacaBug, juntar, achar, dataUri, cssCom, servirPC, servirTermux, mandar, estado, abrirPainel.
Ele chamava estes endereços: kits/servir.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 16 — `js/85-zip-indice.js` (era `app/ferramentas/ai-studio/js/zip-indice.js`, 50 linhas)

```text
Crie js/85-zip-indice.js. Ele faz: 📑 Índice do zip — AI Studio (04/12) Antes de mandar um projeto .zip para a IA, mostra a lista dos arquivos com o tamanho (em tokens) e você marca só o que precisa. Mandar menos = gastar menos. Também dá para mandar só o índice (a árvore) e pedir os arquivos depois.
No app original ele tinha estas funções/partes: tok, visiveis, total, pintar, fim.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 17 — `js/90-juntar.js` (era `app/ferramentas/ai-studio/kits/juntar.py`, 67 linhas)

```text
Crie js/90-juntar.js. Ele faz: -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: juntar, ler, css, img.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 18 — `js/91-organizar.js` (era `app/ferramentas/ai-studio/kits/organizar.py`, 466 linhas)

```text
Crie js/91-organizar.js. Ele faz: -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: tipo_de, humano, onde, prioridade, ler_log, gravar_log, dentro, mover, resumo_hash, examinar, separar, arrumar_download, desfazer, revisar_info, apagar_copias, Pagina, log_message, responder.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 19 — `js/92-servir.js` (era `app/ferramentas/ai-studio/kits/servir.py`, 119 linhas)

```text
Crie js/92-servir.js. Ele faz: -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: achar_site, porta_da_pasta, abrir_janela, main, Pagina, __init__, send_head, end_headers, log_message.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 20 — `js/93-voz-francisco.js` (era `app/ferramentas/ai-studio/kits/voz-francisco.py`, 134 linhas)

```text
Crie js/93-voz-francisco.js. Ele faz: !/usr/bin/env python3 -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: _listar, _falar, Voz, _cabecalhos, do_OPTIONS, _json, _pedido, do_GET, do_POST, _tratar, log_message.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 21 — `js/94-segredos.js` (era `app/ferramentas/ai-studio/lib/segredos.js`, 47 linhas)

```text
Crie js/94-segredos.js. Ele faz: 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA nem na nuvem. Usado pelo Meu Chat e pelo SK Jurídico HTML. - ehSecreta(chave): true se for a chave "service_role", "sb_secret_…", token "sbp_…" etc. (A palavra "service_role" fica ESCONDIDA dentro da chave eyJ…: é preciso abrir a chave para ver.).
No app original ele tinha estas funções/partes: papelJwt, achar, tampar, ehSecreta.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 22 — `js/95-analisador-corretor.js` (era `app/ferramentas/analisador-corretor.js`, 3 linhas)

```text
Crie js/95-analisador-corretor.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 1 (2).html.
No app original ele tinha estas funções/partes: exemplo, inputs, escolhe.
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=${this.aiKey}, https://api.openai.com/v1/chat/completions, https://api.groq.com/openai/v1/chat/completions. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 23 — `js/96-analisador-projeto.js` (era `app/ferramentas/analisador-projeto.js`, 3 linhas)

```text
Crie js/96-analisador-projeto.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: AnalisadorProjeto-1.html.
No app original ele tinha estas funções/partes: analyze, runAnalysis, detectRoot, buildStats, buildTree, extBadge, printTree, buildPlano, buildCommands, buildFilesContent, detectTechs, describeStructure, getKeyFiles, guessFunction, getDeps, getScripts, getObservations, copyEl.
Ele chamava estes endereços: https://registry.npmjs.org/${pkg}/latest. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 24 — `js/97-analisador-universal.js` (era `app/ferramentas/analisador-universal.js`, 3 linhas)

```text
Crie js/97-analisador-universal.js. Ele faz: Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o original e rode montar.py).
No app original ele tinha estas funções/partes: handleFileInput, importZip, handleFolderInput, tryDecodeText, renderTree, buildTree, renderNode, countFiles, toggleFolder, expandAll, collapseAll, filterFiles, getFileIcon, formatSize, openFile, closeTab, renderTabs, renderEditor.
O original usava as bibliotecas @capacitor/cli: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 25 — `js/98-caca-sql.js` (era `app/ferramentas/caca-sql.js`, 3 linhas)

```text
Crie js/98-caca-sql.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: caca-sql.html.
No app original ele tinha estas funções/partes: processarZip, criarBloco, copiar, escapar, escaparHTML, mostrarStatus, inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 26 — `js/98-catalogador.js` (era `app/ferramentas/catalogador.js`, 3 linhas)

```text
Crie js/98-catalogador.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Catalogador-de-Codigos.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 27 — `js/98-cirurgiao-juridico.js` (era `app/ferramentas/cirurgiao-juridico.js`, 3 linhas)

```text
Crie js/98-cirurgiao-juridico.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 8 (2).html.
No app original ele tinha estas funções/partes: inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 28 — `js/98-cirurgiao.js` (era `app/ferramentas/cirurgiao.js`, 3 linhas)

```text
Crie js/98-cirurgiao.js. Ele faz: Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o original e rode montar.py).
No app original ele tinha estas funções/partes: esc, fmtB, fmtN, usd, agora, pausa, tokensDe, extDe, decode, pareceBinario, inflate, lerZip, CRC, crc32, escreverZip, baixar, copiar, status.
Ele chamava estes endereços: ${c.base}/models/${encodeURIComponent(c.modelo)}:generateContent, ${c.base}/messages, ${c.base}/chat/completions, https://registry.npmjs.org/, https://registry.npmjs.org/-/v1/search?size=20&text=, https://pypi.org/pypi/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 29 — `js/98-comparador-versoes.js` (era `app/ferramentas/comparador-versoes.js`, 3 linhas)

```text
Crie js/98-comparador-versoes.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 5.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 30 — `js/98-corretor-auto.js` (era `app/ferramentas/corretor-auto.js`, 3 linhas)

```text
Crie js/98-corretor-auto.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Corretor Autom#U00e1tico .html.
No app original ele tinha estas funções/partes: handleFile, generateFixes, generateJSFixes, getData, generateJSONFixes, generateHTMLFixes, displayResults, switchTab, toggleFix, updateSelectedCount, selectAllFixes, deselectAllFixes, selectAutoFixes, applySelectedFixes, displayApplyResults, downloadCorrectedFiles, downloadCorrectionReport, previewFile.
Ele chamava estes endereços: /api/data. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 31 — `js/98-dependencias.js` (era `app/ferramentas/dependencias.js`, 3 linhas)

```text
Crie js/98-dependencias.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 3 (2).html.
No app original ele tinha estas funções/partes: inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 32 — `js/98-desembrulhar.js` (era `app/ferramentas/desembrulhar.js`, 3 linhas)

```text
Crie js/98-desembrulhar.js. Ele faz: Ferramenta do Caça-Bug — vinda do Laboratório (16/11).
No app original ele tinha estas funções/partes: ehHTML, pareceB64, deB64, tituloDe, procurarNoJS, andar, procurar, rec, desembrulhar, add, tela, rodar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 33 — `js/98-dissecador.js` (era `app/ferramentas/dissecador.js`, 3 linhas)

```text
Crie js/98-dissecador.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: dissecador.html.
No app original ele tinha estas funções/partes: aviso, baixar, tamanho, tipoDe, quemConversa, topoJ, abrirArquivo, abrirZip, carregar, gerarIndice, palavra, rastrear, dissecar, analisar, pintar, irPara, cabecalho, copiar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 34 — `js/98-dividir-juntar.js` (era `app/ferramentas/dividir-juntar.js`, 3 linhas)

```text
Crie js/98-dividir-juntar.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: dividir-juntar.html.
No app original ele tinha estas funções/partes: baixar, log, ext, b64, norm, lerProjeto, juntar, achar, dataUri, cssDentro, dividir, num, inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 35 — `js/98-gerador-eas.js` (era `app/ferramentas/gerador-eas.js`, 3 linhas)

```text
Crie js/98-gerador-eas.js. Ele faz: Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o original e rode montar.py).
No app original ele tinha estas funções/partes: switchTab, autoId, atualizar, importarProjeto, preencherDados, gerarTudo, renderArquivos, copiar, exportarZip, fileIcon, esc, escHtml, loadJSZ.
O original usava as bibliotecas @capacitor/cli: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 36 — `js/98-leitor.js` (era `app/ferramentas/leitor.js`, 3 linhas)

```text
Crie js/98-leitor.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: leitor-universal.html.
No app original ele tinha estas funções/partes: processFile, detectFormat, renderAll, renderAIStudio, renderMsg, renderChatGPT, renderMessages, renderGenericJSON, renderText, renderRaw, showTab, toggleConv, resetApp, esc, escJS, fmtDate, formatBytes, infoBox.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 37 — `js/98-mapeador.js` (era `app/ferramentas/mapeador.js`, 3 linhas)

```text
Crie js/98-mapeador.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: mapeador.html.
No app original ele tinha estas funções/partes: redimensionar, norm, dorme, abrir, lerAliases, tem, importsDe, ehLocal, resolver, classe, icone, cor, selo, montar, arrumar, aplicarFiltro, listar, chipLista.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 38 — `js/98-montar.js` (era `app/ferramentas/montar.py`, 81 linhas)

```text
Crie js/98-montar.js. Ele faz: Monta ferramentas/*.js do Caça-Bug a partir dos HTML originais (sem mexer neles). Uso: python3 montar.py   (os originais ficam em /home/claude/cacabug-fontes e /home/claude).
No app original ele tinha estas funções/partes: fim_body, inserir_antes, libs_locais, importFiles.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 39 — `js/98-oficina-v4.js` (era `app/ferramentas/oficina-v4.js`, 3 linhas)

```text
Crie js/98-oficina-v4.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: SK v4.html.
No app original ele tinha estas funções/partes: showSection, showLoader, hideLoader, processZip, loadFromGitHub, renderFileList, checkSingleFileIsDirty, openFile, filterFiles, saveCurrentFileChanges, downloadModifiedZip, setExtractorUrl, fetchViaProxy, runWebExtractor, showExtSubTab, renderExtractorOverview, renderExtractorScripts, renderExtractorText.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 40 — `js/98-playground.js` (era `app/ferramentas/playground.js`, 3 linhas)

```text
Crie js/98-playground.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Playground 10.html.
No app original ele tinha estas funções/partes: App, updateLineNumbers, saveCurrentTab, loadEditorContent, switchTab, updateTabs, switchMode, startQuickEdit, applyQuickEdit, cancelQuickEdit, togglePreviewSize, buildDocument, run, updatePreview, toggleAuto, autoSave, getSnippets, setSnippets.
Ele chamava estes endereços: https://api.openai.com/v1/chat/completions. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 41 — `js/98-preparador.js` (era `app/ferramentas/preparador.js`, 3 linhas)

```text
Crie js/98-preparador.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: preparador.html.
O original usava as bibliotecas electron, path, fs, http: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 42 — `js/98-procurar.js` (era `app/ferramentas/procurar.js`, 3 linhas)

```text
Crie js/98-procurar.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: procurar-substituir.html.
No app original ele tinha estas funções/partes: trocarAba, preencherAtalho, contarOcorrencias, fazerSubstituicao, copiarResultado, copiarMulti, usarComoEntrada, limparTudo, adicionarPar, removerPar, fazerMultiplo, limparMultiplo, atualizarHistorico, limparHistorico, escapeRegex, inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 43 — `js/98-projeto-lab.js` (era `app/ferramentas/projeto-lab.js`, 3 linhas)

```text
Crie js/98-projeto-lab.js. Ele faz: Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o original e rode montar.py).
No app original ele tinha estas funções/partes: esc, tick, fmtSize, fmtDate, normPath, dirname, basename, extOf, joinPath, hex, inflate, mask, lineFinder, parseLenientJSON, langOf, sniff, zipEntries, parsePax.
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, https://api.anthropic.com/v1/models?limit=100. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 44 — `js/98-pwa.js` (era `app/ferramentas/pwa.js`, 3 linhas)

```text
Crie js/98-pwa.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Pwa 2 (1).html.
No app original ele tinha estas funções/partes: mostrarToast, mudarAba, mostrarHistorico, fecharModal, API, Auth, carregarTemplate, gerarCodigoCustom, exemplo, corrigirCodigo, refatorarCodigo, validarCodigo, formatarCodigo, analisarCodigo, salvarArquivo, salvarHistorico, carregarHistorico, renderizarHistorico.
O original usava as bibliotecas express: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 45 — `js/98-raiox-pacotes.js` (era `app/ferramentas/raiox-pacotes.js`, 3 linhas)

```text
Crie js/98-raiox-pacotes.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 9.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 46 — `js/98-raiox-zip.js` (era `app/ferramentas/raiox-zip.js`, 3 linhas)

```text
Crie js/98-raiox-zip.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: raio-x-zip-v25-11-A.html.
No app original ele tinha estas funções/partes: fmtB, u16, bytes, indice, nome, dadosDe, tampar, CRC, crc32, zipar, raioX, status, visitar, inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 47 — `js/98-raiox.js` (era `app/ferramentas/raiox.js`, 3 linhas)

```text
Crie js/98-raiox.js. Ele faz: Ferramenta do Caça-Bug — vinda do Laboratório (16/11).
No app original ele tinha estas funções/partes: mascara, examinar, tam, tem, inflar, textoAscii, examinarExe, busca, temTexto, tela, mostrar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 48 — `js/98-scanner-pro.js` (era `app/ferramentas/scanner-pro.js`, 3 linhas)

```text
Crie js/98-scanner-pro.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 7.html.
No app original ele tinha estas funções/partes: inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 49 — `js/98-triagem.js` (era `app/ferramentas/triagem.js`, 3 linhas)

```text
Crie js/98-triagem.js. Ele faz: Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o original e rode montar.py).
No app original ele tinha estas funções/partes: renderLista, abrirConversa, conversaAtiva, renderMensagens, enviarMensagem, formatarHora, salvar, extOf, normPath, findPaths, compatible, sniffType, looksWindows, extForType, fnNames, computeSig, jaccard, speakerOf.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 50 — `js/98-zip.js` (era `app/js/20-zip.js`, 120 linhas)

```text
Crie js/98-zip.js. Ele faz: Caça-Bug — 20-zip.js (o mesmo do Mini SK) Lê e cria arquivos .zip SEM biblioteca externa (funciona offline). Usa o descompactador que já vem no navegador (DecompressionStream).
No app original ele tinha estas funções/partes: CRC_TABLE, crc32, streamThrough, read, write.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 51 — `js/98-projeto.js` (era `app/js/30-projeto.js`, 215 linhas)

```text
Crie js/98-projeto.js. Ele faz: Caça-Bug — 30-projeto.js Projetos: importar (.zip, arquivos soltos ou pasta), guardar no aparelho, escolher o projeto ativo e fazer o DIAGNÓSTICO RÁPIDO: - que tipo de projeto é (Replit, Vite/React, Expo, Capacitor, servidor, PWA);.
No app original ele tinha estas funções/partes: listar, pegar, entradasDe, guardar, escolher, apagar, arquivoZip, semExt, importarArquivos, texto, raizComum, mascara, examinarIndex, diagnostico, tem, consertarCaminhos.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 52 — `js/98-ferramentas.js` (era `app/js/40-ferramentas.js`, 153 linhas)

```text
Crie js/98-ferramentas.js. Ele faz: Caça-Bug — 40-ferramentas.js Abre cada ferramenta (Cirurgião, Projeto Lab, Triagem, Perito…) DENTRO do app, sem mexer no jeito delas funcionarem: - entrega o projeto ativo automaticamente (não precisa importar de novo);.
No app original ele tinha estas funções/partes: REG, baixar, tenta, comKit, lista, porId, esperarHub, olha, criarFrame, noFrame, alimentar, abrir, abrirComparacao, guardarRelatorio, baixou, montarLista, cartao, pintar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 53 — `js/98-organizar.js` (era `app/js/45-organizar.js`, 54 linhas)

```text
Crie js/98-organizar.js. Ele faz: Caça-Bug — 45-organizar.js Aba 🗂️ Organizar: pega o projeto em uso (aquela pasta "embolada") e devolve tudo separado — usa js/lib/organizar-core.js.
No app original ele tinha estas funções/partes: montar, analisar, num, zipar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 54 — `js/98-limpo.js` (era `app/js/46-limpo.js`, 92 linhas)

```text
Crie js/98-limpo.js. Ele faz: Caça-Bug 1.4 — 46-limpo.js · 🧼 ZIP LIMPO (16/11) Projeto baixado da Replit vem com tudo: node_modules, .git, .cache, .local, .upm, restos da Replit, logs… e às vezes senhas (.env). Aqui você escolhe o que tirar e o Caça-Bug guarda uma CÓPIA limpa. O original NUNCA muda.
No app original ele tinha estas funções/partes: raizDe, medir, abrir, marcados, conta, gerar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 55 — `js/98-abrir-github.js` (era `app/js/47-abrir-github.js`, 180 linhas)

```text
Crie js/98-abrir-github.js. Ele faz: Caça-Bug 2.0 — 47-abrir-github.js (03/12) ▶ ABRIR O APP: roda um projeto guardado (HTML, como o jurídico) aqui dentro, sem servidor: os arquivos vão para um "disco de mentira" que o service worker entrega (vfs/<projeto>/...). Funciona no celular (página/APK) e no PC.
No app original ele tinha estas funções/partes: tipo, raizDe, escolherIndex, peso, swPronto, abrirApp, ler, mostrar, b64, slug, formGithub, fim, guardarGithub, passo, trabalhar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 56 — `js/98-relatorios.js` (era `app/js/50-relatorios.js`, 50 linhas)

```text
Crie js/98-relatorios.js. Ele faz: Caça-Bug — 50-relatorios.js 📋 Relatórios guardados: cada análise fica salva no aparelho, com data, ferramenta e projeto. Não some quando você sai da ferramenta. Abrir · copiar · baixar · mandar (Drive/WhatsApp) · apagar.
No app original ele tinha estas funções/partes: guardar, listar, nomeArq, cabecalho, montar, zipTodos.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 57 — `js/98-comparar.js` (era `app/js/60-comparar.js`, 244 linhas)

```text
Crie js/98-comparar.js. Ele faz: Caça-Bug — 60-comparar.js ⚖️ Comparar versões: escolha 2 ou mais projetos guardados e veja - a tabela de RECURSOS por versão (IA, voz, PDF, Word, DJEN…) ✓ / — - arquivos: só numa, só na outra, mudaram, iguais.
No app original ele tinha estas funções/partes: raizComum, indice, difLinhas, soEm, comparar, textoRelatorio, bloco, montar, html, det, ligar, verDiferenca, mostra.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 58 — `js/98-ia.js` (era `app/js/70-ia.js`, 81 linhas)

```text
Crie js/98-ia.js. Ele faz: Caça-Bug — 70-ia.js · 🤖 IA O MEU CHAT aqui dentro: as suas chaves (Gemini, Groq, OpenRouter…), o 🦙 Ollama sozinho quando estiver ligado (no PC ou no Termux), voz, internet e fotos. Os botões 📎 colocam na caixa do chat o DIAGNÓSTICO, o PLANO, um RELATÓRIO.
No app original ele tinha estas funções/partes: quadro, mandar, esconderChaves, colar, precisaProjeto, acao, escolher, pintar, montar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 59 — `js/98-terminal.js` (era `app/js/80-terminal.js`, 471 linhas)

```text
Crie js/98-terminal.js. Ele faz: Caça-Bug 1.4 — 80-terminal.js · 💻 TERMINAL DE VERDADE (16/11) O mesmo terminal do Laboratório (o que não cai): ▶ Ligar tudo · 🚀 Rodar · ⏹ Parar · 🦙 Ollama · 🗣 Voz Francisco · 🧰 Verificar e instalar · 🩺 Terminal parado? + 🔎 Análise (git log/diff, achar lixo, arquivos grandes, pacotes sem uso) e 🧼 Zip limpo.
No app original ele tinha estas funções/partes: espera, status, pst, carregarScript, carregarCss, prepararTela, escreverTela, enviar, tamanho, ligado, conectar, desconectar, copiar, nome, dentro, responder, corpo, andar.
O original usava as bibliotecas http, fs, path, os: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: ferramentas/ai-studio/kits/voz-francisco.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 60 — `js/98-janela-pc.js` (era `app/js/janela-pc.js`, 20 linhas)

```text
Crie js/98-janela-pc.js. Ele faz: 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a janela ir de 📱 cara de celular → 📟 média → 🖥 tela cheia, e voltar. Só aparece no programa .exe.
No app original ele tinha estas funções/partes: ler, por, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 61 — `js/98-expo-core.js` (era `app/js/lib/expo-core.js`, 192 linhas)

```text
Crie js/98-expo-core.js. Ele faz: expo-core.js — ☁️ Consertar um projeto EXPO para gerar APK pelo EAS Usado pelo Caça-Bug (Diagnóstico) e pelo Mini SK (painel ☁️ EAS). Junta o que os geradores antigos faziam separado (app.json, eas.json, autorizações, receita do GitHub) + limpeza da Replit, numa passada só.
No app original ele tinha estas funções/partes: json, raizDe, slugDe, ler, permissoes, tem, consertar, existe, tirarImg, limpa, base.
O original usava as bibliotecas fs: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 62 — `js/98-organizar-core.js` (era `app/js/lib/organizar-core.js`, 347 linhas)

```text
Crie js/98-organizar-core.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: base, dir, ext, norm, slug, chaveConteudo, hash, assuntoDe, incompleto, ehModuloES, sintaxe, conversaColada, tentarConsertar, resumo, cortar, add, analisar, relatorio.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 63 — `js/98-plano-core.js` (era `app/js/lib/plano-core.js`, 171 linhas)

```text
Crie js/98-plano-core.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: ext, uniq, normRota, arvore, andar, gerar, chave, dedup, temRota, tem, markdown, tab.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 64 — `js/98-tema.js` (era `app/js/tema.js`, 44 linhas)

```text
Crie js/98-tema.js. Ele faz: 🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os apps do Maikon. Escuro (o de sempre) · Claro · Alto contraste (letra bem branca no preto) · Papel (sépia, cansa menos a vista). Cada app diz quais são as cores dele (window.TEMA_APP) e onde fica o botão 🎨. Fica guardado neste aparelho. Não muda nada do projeto, só as cores da tela.
No app original ele tinha estas funções/partes: ler, aplicar, menu, fora, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 65 — `js/98-faxina.js` (era `electron/faxina.cjs`, 153 linhas)

```text
Crie js/98-faxina.js. Ele faz: 🧹 Faxina do computador — SK Jurídico para PC (27/11-X) Tudo em Node, dentro do programa (sem .bat e sem PowerShell). - analisar: espaço livre e o que mais ocupa nas pastas do usuário - repetidos: acha arquivos com o MESMO conteúdo (fica sempre 1 cópia, a mais antiga) e instaladores velhos.
No app original ele tinha estas funções/partes: PASTAS, log, livre, andar, hash, analisar, repetidos, lerIndice, mover, quarentena, devolver, esvaziar, temporarios, backup, fazer, ips, celular.
O original usava as bibliotecas http, fs, path, os, crypto: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: /api/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 66 — `js/98-ponte.js` (era `electron/ponte.cjs`, 81 linhas)

```text
Crie js/98-ponte.js. Ele faz: Ponte de arquivos do Mini SK — no PC, o próprio programa liga (no celular, roda no Termux). Leva o projeto da árvore para ~/minisk/NOME e traz de volta o que o terminal criou (dist, arquivos novos…). Só o próprio celular enxerga (127.0.0.1) e só quem tem o código entra.
No app original ele tinha estas funções/partes: nomeProj, dentro, responder, corpo, andar.
O original usava as bibliotecas http, fs, path, os: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 67 — `js/98-terminal.js` (era `electron/terminal.cjs`, 98 linhas)

```text
Crie js/98-terminal.js. Ele faz: Terminal do computador para o Mini SK — fala o mesmo "idioma" do ttyd (o do Termux), então o painel 📱/💻 do Mini SK funciona sem mudar nada. Cada linha que você digita roda como um comando (cmd no Windows). Ctrl+C para o comando que está rodando. "cd" muda de pasta.
No app original ele tinha estas funções/partes: matar, iniciarTerminal, mandar, curto, prompt, trocarLinha, parar, expandir, rodar, tecla.
O original usava as bibliotecas ws, child_process, path, fs, os: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 68 — `js/98-saude.js` (era `electron/saude.cjs`, 159 linhas)

```text
Crie js/98-saude.js. Ele faz: 🩺 Saúde do computador — para o Mini SK para PC. Mostra, em português simples: espaço nos discos, memória, o que está usando as portas, as peças instaladas (Node, npm, Git, Ollama), o tamanho das pastas do Mini SK e o que dá para limpar. Também faz cópia de segurança (backup) dos projetos para outra pasta / HD externo.
No app original ele tinha estas funções/partes: rodar, tamanho, discos, nomesDosProgramas, portas, versao, analisar, apagarConteudo, limpar, backup, fecharPrograma.
O original usava as bibliotecas child_process, os, fs, path: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 69 — `js/98-voz.js` (era `electron/voz.cjs`, 85 linhas)

```text
Crie js/98-voz.js. Ele faz: 🗣 voz.cjs — a voz Francisco GRÁTIS, já DENTRO do programa do PC (não precisa de Python). Liga sozinha junto com o programa, em http://127.0.0.1:7790 — o mesmo endereço do voz-francisco.py, então os apps (Meu Chat, Assistente Jurídico…) usam igualzinho: ⚙️ → Voz → 🗣 Francisco. Usa a voz do Microsoft Edge (pacote msedge-tts). Precisa de internet. Só aceita pedidos deste PC.
No app original ele tinha estas funções/partes: umAudio, falar, vozes, cabecalhos, json, ligar.
O original usava as bibliotecas http, msedge-tts: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 70 — `js/98-preload-nav.js` (era `electron/preload-nav.cjs`, 4 linhas)

```text
Crie js/98-preload-nav.js. Ele faz: 🌐 o Navegador do Mini SK só pode pedir uma coisa ao programa: abrir a página no navegador do Windows.
O original usava as bibliotecas electron: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 71 — `js/98-preload.js` (era `electron/preload.cjs`, 6 linhas)

```text
Crie js/98-preload.js. Ele faz: Conta para o Mini SK que ele está no PC (terminal e ponte já ligados pelo programa).
No app original ele tinha estas funções/partes: arg.
O original usava as bibliotecas electron: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 72 — `js/98-raiox-projetos.js` (era `app/ferramentas/raiox-projetos.js`, 3 linhas)

```text
Crie js/98-raiox-projetos.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Raio-X de Projetos (1).html.
No app original ele tinha estas funções/partes: extOf, isTextPath, stripRoot, newProject, addFile, countLines, projectFromZip, projectFromFolder, projectFromObject, isMap, isMinified, isBuildPath, scan, snippetAt, maskSecret, stripJsonComments, parseJsonLoose, dirOf.
O original usava as bibliotecas @neondatabase/serverless, express, @workspace/db, mammoth, react, vite, path, @replit/vite-plugin-runtime-error-modal: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas GET /api/ementas, POST /api/ementas, POST /api/documentos, POST /api/importar, POST /api/ai/stream. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Ele chamava estes endereços: /api/documentos, /api/ementas/${id}, /api/export/docx, /api/ai/stream. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 73 — `js/98-banco-neon.js` (era `app/ferramentas/ai-studio/ferramentas/banco-neon.html`, 579 linhas)

```text
Crie js/98-banco-neon.js. Ele faz: Banco de Dados (Neon) — 🗄 Banco de Dados (Neon) v27/11.
No app original ele tinha estas funções/partes: vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown, mostrarModelo, traduzir, listar, grade, cel, nomeSeguro, ver, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 74 — `js/98-chat-rapido.js` (era `app/ferramentas/ai-studio/ferramentas/chat-rapido.html`, 1104 linhas)

```text
Crie js/98-chat-rapido.js. Ele faz: Chat IA Pro — Saulo — Chat IA Pro.
No app original ele tinha estas funções/partes: detectProvider, getSysPrompt, applyPreset, saveSystemPrompt, initSysPanel, toggleFeedback, addFeedbackBar, saveFeedback, openDB, dbPut, dbGetAll, dbGet, dbDelete, boot, restoreUI, autoSave, scheduleSave, autoSaveDraft.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 75 — `js/98-desmontador-backup.js` (era `app/ferramentas/ai-studio/ferramentas/desmontador-backup.html`, 634 linhas)

```text
Crie js/98-desmontador-backup.js. Ele faz: Restaurador Universal — ♻️ Restaurador Universal v21/11-A.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 76 — `js/98-dividir-juntar.js` (era `app/ferramentas/ai-studio/ferramentas/dividir-juntar.html`, 1 linhas)

```text
Crie js/98-dividir-juntar.js. Ele faz: Mesa: Divisor-22.html + Juntador-2.html.
No app original ele tinha estas funções/partes: processarArquivo, processarZip, dividir, dividirEmSecoes, renderPartes, selecionarParte, mudarTab, atualizarVisual, baixarParte, baixarParteId, baixarTudo, baixarIndice, copiarParte, lerTexto, addLog, limparTudo, formatBytes, escapeHtml.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 77 — `js/98-gerenciador-chaves.js` (era `app/ferramentas/ai-studio/ferramentas/gerenciador-chaves.html`, 198 linhas)

```text
Crie js/98-gerenciador-chaves.js. Ele faz: Gerenciador de Chaves — 🔑 Gerenciador de Chaves 27/11.
No app original ele tinha estas funções/partes: aviso, b64, de64, chaveDe, ler, gravar, abrir, inicio, esconder, nomeTipo, pintar, limpar, buscar, testar, hoje, baixar.
Ele chamava estes endereços: http://127.0.0.1:, https://corsproxy.io/?. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 78 — `js/98-imagem.js` (era `app/ferramentas/ai-studio/ferramentas/imagem.html`, 1 linhas)

```text
Crie js/98-imagem.js. Ele faz: Mesa: Medidor-de-Imagem.html + Preparador-pprinfs.html + Conversor-1.html.
No app original ele tinha estas funções/partes: fmt, caber, gemini, claude, openai, abrirImagem, versao, linhas, pintar, trocarAba, adicionarImagens, soltarArquivos, atualizarGrade, removerImagem, limparImagens, gerarMosaico, baixarMosaico, copiarMosaicoBase64.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 79 — `js/98-leitor-backup.js` (era `app/ferramentas/ai-studio/ferramentas/leitor-backup.html`, 1262 linhas)

```text
Crie js/98-leitor-backup.js. Ele faz: 📂 Leitor Universal de Arquivos — Leitor Universal de Arquivos.
No app original ele tinha estas funções/partes: processFile, detectFormat, renderAll, renderAIStudio, renderMsg, renderChatGPT, renderMessages, renderGenericJSON, renderText, renderRaw, showTab, toggleConv, resetApp, esc, escJS, fmtDate, formatBytes, infoBox.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 80 — `js/98-markdown.js` (era `app/ferramentas/ai-studio/ferramentas/markdown.html`, 778 linhas)

```text
Crie js/98-markdown.js. Ele faz: Visualizador de Markdown — Visualizador de Markdown.
No app original ele tinha estas funções/partes: loadFile, readFile, render, buildTOC, bindCodeCopies, copySection, copySectionMD, extractText, extractMarkdownSection, exportHTML, toggleSearch, clearSearch, doSearch, walkAndHighlight, searchKey, toggleTOC, escapeHTML, escapeAttr.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 81 — `js/98-navegador-sk.js` (era `app/ferramentas/ai-studio/ferramentas/navegador-sk/index.html`, 70 linhas)

```text
Crie js/98-navegador-sk.js. Ele faz: Navegador SK.
Ele usa o que já foi criado em: js/15-base.js, js/20-busca.js, js/25-traducao.js, js/30-leitura.js, js/35-pagina.js, js/40-guardar.js, js/45-inicio.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 82 — `js/98-ai-studio.js` (era `app/ferramentas/ai-studio/index.html`, 1952 linhas)

```text
Crie js/98-ai-studio.js. Ele faz: AI Studio PC — Título.
No app original ele tinha estas funções/partes: est, uid, isMobile, escapeHtml, copyText, AMBIENTE, activeConv, MODULE_Storage, pacote, idb, salvarIdb, lerIdb, marcarSalvo, save, carregarIdb, saveSoon, load, aplicar.
Ele usa o que já foi criado em: js/55-guia-maikon.js, js/94-segredos.js, js/65-pc-extras.js, js/60-pc-acoes.js, js/75-regras-resumo.js, js/85-zip-indice.js, js/70-ponte-pai.js, js/80-rodar-projeto.js, js/50-editor-projeto.js (pelo APP).
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, http://127.0.0.1:, https://corsproxy.io/?, https://api.anthropic.com/v1/models?limit=100, https://google.serper.dev/search. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 83 — `js/98-app.js` (era `app/index.html`, 118 linhas)

```text
Crie js/98-app.js. Ele faz: Caça-Bug.
Ele usa o que já foi criado em: js/98-zip.js, js/98-projeto.js, js/98-cirurgiao.js, js/98-projeto-lab.js, js/97-analisador-universal.js, js/98-triagem.js, js/98-gerador-eas.js, js/10-ai-code-studio.js, js/98-raiox.js, js/98-desembrulhar.js, js/98-scanner-pro.js, js/95-analisador-corretor.js, js/98-corretor-auto.js, js/98-cirurgiao-juridico.js, js/98-dependencias.js, js/98-mapeador.js, js/98-dissecador.js, js/98-raiox-projetos.js, js/96-analisador-projeto.js, js/98-comparador-versoes.js, js/98-catalogador.js, js/98-raiox-zip.js, js/98-raiox-pacotes.js, js/98-leitor.js, js/98-dividir-juntar.js, js/98-procurar.js, js/98-preparador.js, js/98-pwa.js, js/98-oficina-v4.js, js/98-caca-sql.js, js/98-playground.js, js/98-ferramentas.js, js/98-relatorios.js, js/98-comparar.js, js/98-plano-core.js, js/98-expo-core.js, js/98-organizar-core.js, js/98-organizar.js, js/98-limpo.js, js/98-abrir-github.js, js/98-ia.js, js/98-terminal.js, js/98-tema.js, js/98-janela-pc.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 84 — `js/98-navegador.js` (era `electron/navegador.html`, 69 linhas)

```text
Crie js/98-navegador.js. Ele faz: 🌐 Navegador — Mini SK.
No app original ele tinha estas funções/partes: historico, guardar, arrumar, botoes.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 85 — `js/98-inicio.js` (era `index.html`, 81 linhas)

```text
Crie js/98-inicio.js. Ele faz: cacabug-pc (7) — cacabug-pc (7).
No app original ele tinha estas funções/partes: rec, esc, card, show.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 86 — `js/99-app.js` e conferir

```text
Crie js/99-app.js: ele olha APP.modulos e monta o menu/abas com um botão para cada módulo. Depois, me mande o index.html atualizado com todos os <script src="js/…"> na ordem certa: js/00-core.js, js/10-ai-code-studio.js, js/15-base.js, js/20-busca.js, js/25-traducao.js, js/30-leitura.js, js/35-pagina.js, js/40-guardar.js, js/45-inicio.js, js/50-editor-projeto.js, js/55-guia-maikon.js, js/60-pc-acoes.js, js/65-pc-extras.js, js/70-ponte-pai.js, js/75-regras-resumo.js, js/80-rodar-projeto.js, js/85-zip-indice.js, js/90-juntar.js, js/91-organizar.js, js/92-servir.js, js/93-voz-francisco.js, js/94-segredos.js, js/95-analisador-corretor.js, js/96-analisador-projeto.js, js/97-analisador-universal.js, js/98-caca-sql.js, js/98-catalogador.js, js/98-cirurgiao-juridico.js, js/98-cirurgiao.js, js/98-comparador-versoes.js, js/98-corretor-auto.js, js/98-dependencias.js, js/98-desembrulhar.js, js/98-dissecador.js, js/98-dividir-juntar.js, js/98-gerador-eas.js, js/98-leitor.js, js/98-mapeador.js, js/98-montar.js, js/98-oficina-v4.js, js/98-playground.js, js/98-preparador.js, js/98-procurar.js, js/98-projeto-lab.js, js/98-pwa.js, js/98-raiox-pacotes.js, js/98-raiox-zip.js, js/98-raiox.js, js/98-scanner-pro.js, js/98-triagem.js, js/98-zip.js, js/98-projeto.js, js/98-ferramentas.js, js/98-organizar.js, js/98-limpo.js, js/98-abrir-github.js, js/98-relatorios.js, js/98-comparar.js, js/98-ia.js, js/98-terminal.js, js/98-janela-pc.js, js/98-expo-core.js, js/98-organizar-core.js, js/98-plano-core.js, js/98-tema.js, js/98-faxina.js, js/98-ponte.js, js/98-terminal.js, js/98-saude.js, js/98-voz.js, js/98-preload-nav.js, js/98-preload.js, js/98-raiox-projetos.js, js/98-banco-neon.js, js/98-chat-rapido.js, js/98-desmontador-backup.js, js/98-dividir-juntar.js, js/98-gerenciador-chaves.js, js/98-imagem.js, js/98-leitor-backup.js, js/98-markdown.js, js/98-navegador-sk.js, js/98-ai-studio.js, js/98-app.js, js/98-navegador.js, js/98-inicio.js, js/99-app.js.
```

## 5. Conferir no final

- [ ] Abrir o index.html na prévia: aparece a tela sem erro (▤ console vazio)?
- [ ] Cada botão abre a sua parte?
- [ ] Fechar e abrir de novo: os dados continuam?
- [ ] Nada com "replit", "REPL_", "@workspace" no código (🏗️ Preparar confere).
- [ ] 📱 PWA → deixar instalável; 📦 APK ou 🖥️ .exe.
