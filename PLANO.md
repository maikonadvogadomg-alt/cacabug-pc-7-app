# 📋 Plano do projeto: cacabug-pc (7)

_Gerado em 04/12/2026, 11:38:15 — sem IA, lendo os arquivos._

## 📊 Visão geral
| Item | Valor |
|---|---|
| Arquivos | 156 |
| Linhas | 15.171 |
| Telas/páginas | 13 |
| Rotas do backend | 5 |
| Chamadas do app | 9 |
| Tabelas do banco | 0 |
| Variáveis de ambiente | 14 |

**Linguagens:** JavaScript (79), Imagem (32), HTML (13), JSON (5), Imagem SVG (5), Markdown (5), Python (5), Outros (4), YAML (2), CSS (2), Ícone (2), Batch (Windows) (1), Shell (1)

## 💡 O que fazer (em ordem)
1. 🧹 Tirar a Replit de 31 arquivo(s) (🏗️ Preparar → Fazer tudo)
2. 🔌 O app chama 4 endereço(s) que o backend deste projeto NÃO tem — veja "O que falta no backend"
3. 🔐 Criar um .env.example com: AI_INTEGRATIONS_GEMINI_API_KEY, AI_INTEGRATIONS_GEMINI_BASE_URL, BASE_PATH, DADOS_EM, DATABASE_URL, DATAJUD_KEY, GITHUB_STEP_SUMMARY, LOCALAPPDATA, PONTE_BASE, PONTE_CODIGO, PONTE_PORTA, PORT… (os valores você coloca no servidor, nunca no código)

## 🚀 Por onde começa
- `app/ferramentas/ai-studio/index.html`
- `app/index.html`
- `index.html`

## ⌨️ Comandos (package.json)
| Pasta | Comando | O que roda |
|---|---|---|
| . | `npm run programa` | `electron .` |
| . | `npm run exe` | `electron-builder --win nsis portable --x64 --publish never` |

## 📱 Telas e páginas
| Endereço | Arquivo |
|---|---|
| `app/ferramentas/ai-studio/ferramentas/banco-neon.html` | app/ferramentas/ai-studio/ferramentas/banco-neon.html |
| `app/ferramentas/ai-studio/ferramentas/chat-rapido.html` | app/ferramentas/ai-studio/ferramentas/chat-rapido.html |
| `app/ferramentas/ai-studio/ferramentas/desmontador-backup.html` | app/ferramentas/ai-studio/ferramentas/desmontador-backup.html |
| `app/ferramentas/ai-studio/ferramentas/dividir-juntar.html` | app/ferramentas/ai-studio/ferramentas/dividir-juntar.html |
| `app/ferramentas/ai-studio/ferramentas/gerenciador-chaves.html` | app/ferramentas/ai-studio/ferramentas/gerenciador-chaves.html |
| `app/ferramentas/ai-studio/ferramentas/imagem.html` | app/ferramentas/ai-studio/ferramentas/imagem.html |
| `app/ferramentas/ai-studio/ferramentas/leitor-backup.html` | app/ferramentas/ai-studio/ferramentas/leitor-backup.html |
| `app/ferramentas/ai-studio/ferramentas/markdown.html` | app/ferramentas/ai-studio/ferramentas/markdown.html |
| `app/ferramentas/ai-studio/ferramentas/navegador-sk/index.html` | app/ferramentas/ai-studio/ferramentas/navegador-sk/index.html |
| `app/ferramentas/ai-studio/index.html` | app/ferramentas/ai-studio/index.html |
| `app/index.html` | app/index.html |
| `electron/navegador.html` | electron/navegador.html |
| `index.html` | index.html |

## 🖥️ Rotas do backend
| Método | Rota | Arquivo |
|---|---|---|
| GET | `/api/ementas` | app/ferramentas/raiox-projetos.js |
| POST | `/api/ementas` | app/ferramentas/raiox-projetos.js |
| POST | `/api/documentos` | app/ferramentas/raiox-projetos.js |
| POST | `/api/importar` | app/ferramentas/raiox-projetos.js |
| POST | `/api/ai/stream` | app/ferramentas/raiox-projetos.js |

## 📡 O que o app pede ao servidor
| Método | Endereço | Onde |
|---|---|---|
| POST | `/models/${encodeURIComponent(c.modelo)}:generateContent` | app/ferramentas/cirurgiao.js |
| POST | `/messages` | app/ferramentas/cirurgiao.js |
| POST | `/chat/completions` | app/ferramentas/cirurgiao.js |
| GET | `/api/data` | app/ferramentas/corretor-auto.js |
| POST | `/api/documentos` | app/ferramentas/raiox-projetos.js |
| GET | `/api/ementas/${id}` | app/ferramentas/raiox-projetos.js |
| POST | `/api/export/docx` | app/ferramentas/raiox-projetos.js |
| POST | `/api/ai/stream` | app/ferramentas/raiox-projetos.js |
| GET | `/api/` | electron/faxina.cjs |

## 🔌 O que falta no backend
O app chama estes endereços, mas **nenhuma rota deste projeto responde**. Ou o backend ficou na Replit, ou está em outro projeto. Para recriar, cada linha vira uma rota:

| Método | Endereço | Quem chama |
|---|---|---|
| GET | `/api/data` | app/ferramentas/corretor-auto.js |
| GET | `/api/ementas/${id}` | app/ferramentas/raiox-projetos.js |
| POST | `/api/export/docx` | app/ferramentas/raiox-projetos.js |
| GET | `/api/` | electron/faxina.cjs |

## 💤 Rotas que o app não usa
- GET `/api/ementas` — app/ferramentas/raiox-projetos.js
- POST `/api/ementas` — app/ferramentas/raiox-projetos.js
- POST `/api/importar` — app/ferramentas/raiox-projetos.js

## 🗄️ Banco de dados
_Nenhuma tabela encontrada._

## 🔐 Variáveis de ambiente (configurar no servidor)
- `AI_INTEGRATIONS_GEMINI_API_KEY`
- `AI_INTEGRATIONS_GEMINI_BASE_URL`
- `BASE_PATH`
- `DADOS_EM`
- `DATABASE_URL`
- `DATAJUD_KEY`
- `GITHUB_STEP_SUMMARY`
- `LOCALAPPDATA`
- `PONTE_BASE`
- `PONTE_CODIGO`
- `PONTE_PORTA`
- `PORT`
- `REPL_ID`
- `TESTE_SAIR`

_Só os nomes. Os valores (chaves, senhas) nunca vão no código nem no GitHub._

## 🤖 IA usada
- api.openai.com
- api.groq.com
- openrouter.ai
- generativelanguage.googleapis.com
- api.anthropic.com

## 🌐 Serviços de fora que ele acessa
- api-publica.datajud.cnj.jus.br
- api.allorigins.win
- api.anthropic.com
- api.codetabs.com
- api.deepseek.com
- api.exemplo.com
- api.github.com
- api.groq.com
- api.mistral.ai
- api.openai.com
- api.perplexity.ai
- api.x.ai
- cdn.jsdelivr.net
- cdn.tailwindcss.com
- cdnjs.cloudflare.com
- codeload.github.com
- cors-anywhere.herokuapp.com
- corsproxy.io
- esm.sh
- expo.dev
- fonts.googleapis.com
- fonts.gstatic.com
- generativelanguage.googleapis.com
- github.com
- google.serper.dev
- html.duckduckgo.com
- jsonp.afeld.me
- openapi.monica.im
- openrouter.ai
- portal.stf.jus.br
- portal.trt3.jus.br
- pt.wikipedia.org
- pypi.org
- r.jina.ai
- raw.github.com
- registry.npmjs.org
- stuartk.com
- stuk.github.io
- thingproxy.freeboard.io
- translate.googleapis.com
- u.expo.dev
- unpkg.com
- www.calculojuridico.com.br
- www.gov.br
- www.jusbrasil.com.br
- www.npmjs.com
- www.planalto.gov.br
- www.stf.jus.br
- www.stj.jus.br
- www.tjmg.jus.br

## 📦 Peças principais (dependências)
`msedge-tts` · `pg` · `ws`

## 🧹 Arquivos com coisa da Replit
- app/ferramentas/ai-studio/js/lib/guia-maikon.js
- app/ferramentas/ai-studio/js/rodar-projeto.js
- app/ferramentas/ai-studio/kits/organizar.py
- app/ferramentas/ai-studio/kits/servir.py
- app/ferramentas/analisador-projeto.js
- app/ferramentas/analisador-universal.js
- app/ferramentas/catalogador.js
- app/ferramentas/cirurgiao.js
- app/ferramentas/comparador-versoes.js
- app/ferramentas/corretor-auto.js
- app/ferramentas/mapeador.js
- app/ferramentas/montar.py
- app/ferramentas/oficina-v4.js
- app/ferramentas/preparador.js
- app/ferramentas/procurar.js
- app/ferramentas/projeto-lab.js
- app/ferramentas/raiox-pacotes.js
- app/ferramentas/raiox-projetos.js
- app/ferramentas/raiox-zip.js
- app/ferramentas/raiox.js
- app/js/30-projeto.js
- app/js/46-limpo.js
- app/js/47-abrir-github.js
- app/js/60-comparar.js
- app/js/80-terminal.js
- app/js/99-app.js
- app/js/lib/expo-core.js
- app/js/lib/plano-core.js
- app/service-worker.js
- electron/main.cjs
- service-worker.js

## 🔁 Roteiro para recriar fora da Replit
1. Importar o projeto no Mini SK e tocar em 🏗️ Preparar → ✅ Fazer tudo (tira a Replit, cria os arquivos que faltam).
2. Backend: escolher onde ele vai ficar ligado (Render/Railway grátis) — ou pedir à IA para transformar as rotas em funções do Netlify/Vercel, usando a tabela "O que falta no backend".
3. Variáveis: cadastrar 14 variável(is) no servidor (lista acima).
4. Testar a prévia; se der erro, 🤖 Mandar os erros para a IA.
5. App: 📲 Instalável (PWA), 📦 APK ou 🖥️ Desktop (.exe) pelo 🏗️ Preparar.

## 🌳 Árvore de arquivos
```
├─ 📁 .github/
│  └─ 📁 workflows/
│     ├─ apk.yml
│     └─ programa-exe.yml
├─ 📁 app/
│  ├─ 📁 css/
│  │  └─ app.css
│  ├─ 📁 ferramentas/
│  │  ├─ 📁 ai-studio/
│  │  │  ├─ 📁 ferramentas/
│  │  │  │  ├─ 📁 navegador-sk/
│  │  │  │  │  ├─ 📁 css/
│  │  │  │  │  │  └─ estilo.css
│  │  │  │  │  ├─ 📁 icones/
│  │  │  │  │  │  └─ icone.svg
│  │  │  │  │  ├─ 📁 js/
│  │  │  │  │  │  ├─ 00-base.js
│  │  │  │  │  │  ├─ 10-busca.js
│  │  │  │  │  │  ├─ 20-traducao.js
│  │  │  │  │  │  ├─ 30-leitura.js
│  │  │  │  │  │  ├─ 40-pagina.js
│  │  │  │  │  │  ├─ 50-guardar.js
│  │  │  │  │  │  └─ 90-inicio.js
│  │  │  │  │  ├─ index.html
│  │  │  │  │  ├─ LEIA-ME.md
│  │  │  │  │  ├─ manifest.json
│  │  │  │  │  └─ sw.js
│  │  │  │  ├─ banco-neon.html
│  │  │  │  ├─ chat-rapido.html
│  │  │  │  ├─ desmontador-backup.html
│  │  │  │  ├─ dividir-juntar.html
│  │  │  │  ├─ gerenciador-chaves.html
│  │  │  │  ├─ imagem.html
│  │  │  │  ├─ leitor-backup.html
│  │  │  │  └─ markdown.html
│  │  │  ├─ 📁 icons/
│  │  │  │  ├─ icon-192.png
│  │  │  │  └─ icon-512.png
│  │  │  ├─ 📁 js/
│  │  │  │  ├─ 📁 lib/
│  │  │  │  │  └─ guia-maikon.js
│  │  │  │  ├─ editor-projeto.js
│  │  │  │  ├─ pc-acoes.js
│  │  │  │  ├─ pc-extras.js
│  │  │  │  ├─ ponte-pai.js
│  │  │  │  ├─ regras-resumo.js
│  │  │  │  ├─ rodar-projeto.js
│  │  │  │  └─ zip-indice.js
│  │  │  ├─ 📁 kits/
│  │  │  │  ├─ juntar.py
│  │  │  │  ├─ organizar.py
│  │  │  │  ├─ servir.py
│  │  │  │  ├─ verificar.bat
│  │  │  │  ├─ verificar.sh
│  │  │  │  └─ voz-francisco.py
│  │  │  ├─ 📁 lib/
│  │  │  │  ├─ jszip.min.js
│  │  │  │  └─ segredos.js
│  │  │  └─ index.html
│  │  ├─ ai-code-studio.js
│  │  ├─ analisador-corretor.js
│  │  ├─ analisador-projeto.js
│  │  ├─ analisador-universal.js
│  │  ├─ caca-sql.js
│  │  ├─ catalogador.js
│  │  ├─ cirurgiao-juridico.js
│  │  ├─ cirurgiao.js
│  │  ├─ comparador-versoes.js
│  │  ├─ corretor-auto.js
│  │  ├─ dependencias.js
│  │  ├─ desembrulhar.js
│  │  ├─ dissecador.js
│  │  ├─ dividir-juntar.js
│  │  ├─ gerador-eas.js
│  │  ├─ leitor.js
│  │  ├─ mapeador.js
│  │  ├─ montar.py
│  │  ├─ oficina-v4.js
│  │  ├─ ordem.txt
│  │  ├─ playground.js
│  │  ├─ preparador.js
│  │  ├─ procurar.js
│  │  ├─ projeto-lab.js
│  │  ├─ pwa.js
│  │  ├─ raiox-pacotes.js
│  │  ├─ raiox-projetos.js
│  │  ├─ raiox-zip.js
│  │  ├─ raiox.js
│  │  ├─ scanner-pro.js
│  │  └─ triagem.js
│  ├─ 📁 icons/
│  │  ├─ apple-touch-icon.png
│  │  ├─ icon-128.png
│  │  ├─ icon-144.png
│  │  ├─ icon-152.png
│  │  ├─ icon-16.png
│  │  ├─ icon-180.png
│  │  ├─ icon-192.png
│  │  ├─ icon-32.png
│  │  ├─ icon-384.png
│  │  ├─ icon-48.png
│  │  ├─ icon-512.png
│  │  ├─ icon-72.png
│  │  ├─ icon-96.png
│  │  ├─ icon.svg
│  │  ├─ maskable-192.png
│  │  ├─ maskable-512.png
│  │  └─ maskable.svg
│  ├─ 📁 js/
│  │  ├─ 📁 lib/
│  │  │  ├─ expo-core.js
│  │  │  ├─ organizar-core.js
│  │  │  └─ plano-core.js
│  │  ├─ 00-core.js
│  │  ├─ 20-zip.js
│  │  ├─ 30-projeto.js
│  │  ├─ 40-ferramentas.js
│  │  ├─ 45-organizar.js
│  │  ├─ 46-limpo.js
│  │  ├─ 47-abrir-github.js
│  │  ├─ 50-relatorios.js
│  │  ├─ 60-comparar.js
│  │  ├─ 70-ia.js
│  │  ├─ 80-terminal.js
│  │  ├─ 99-app.js
│  │  ├─ janela-pc.js
│  │  └─ tema.js
│  ├─ 📁 lib/
│  │  ├─ acorn.min.js
│  │  ├─ diff-LICENSE.txt
│  │  ├─ diff.min.js
│  │  ├─ jszip-LICENSE.md
│  │  ├─ jszip.min.js
│  │  └─ pako.min.js
│  ├─ favicon.ico
│  ├─ index.html
│  ├─ LEIA-ME.md
│  ├─ manifest.json
│  ├─ README.md
│  ├─ service-worker.js
│  └─ sw.js
├─ 📁 electron/
│  ├─ faxina.cjs
│  ├─ instalar.nsh
│  ├─ main.cjs
│  ├─ navegador.html
│  ├─ ponte.cjs
│  ├─ preload-nav.cjs
│  ├─ preload.cjs
│  ├─ saude.cjs
│  ├─ terminal.cjs
│  └─ voz.cjs
├─ 📁 icons/
│  ├─ apple-touch-icon.png
│  ├─ icon-128.png
│  ├─ icon-144.png
│  ├─ icon-152.png
│  ├─ icon-16.png
│  ├─ icon-180.png
│  ├─ icon-192.png
│  ├─ icon-32.png
│  ├─ icon-384.png
│  ├─ icon-48.png
│  ├─ icon-512.png
│  ├─ icon-72.png
│  ├─ icon-96.png
│  ├─ icon.svg
│  ├─ maskable-192.png
│  ├─ maskable-512.png
│  └─ maskable.svg
├─ .gitignore
├─ apk.config.json
├─ favicon.ico
├─ index.html
├─ LEIA-ME.md
├─ manifest.json
├─ package.json
└─ service-worker.js
```
