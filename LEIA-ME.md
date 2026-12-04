# 🐞 Caça-Bug — versão 2.1 (04/12)
- **🤖 IA agora é o AI Studio** (o Meu Chat, que não estava funcionando, saiu). Econômico, com as suas chaves (Claude, Gemini, Groq, OpenRouter, Monica no PC), Ollama, voz, ⚖️ regras e 📌 mini resumo.
- **Claude 5.5 (Haiku) não dá mais o erro 400 de "temperature":** se o modelo recusar, o AI Studio manda de novo sem ela, sozinho, e lembra.
- **📑 Índice do zip:** ao anexar um projeto .zip no AI Studio, aparece a lista dos arquivos com o tamanho de cada um. Você marca só o que a IA precisa ler (ou manda só o índice). Mais barato.
- Os 📎 do Caça-Bug (Diagnóstico, Plano, Relatório, Arquivo) põem o texto direto na caixa do AI Studio.

# 🐞 Caça-Bug — versão 2.0 (03/12)

**Novo na 2.0:**
- **🧰 Ferramentas: de 8 para 29**, separadas por assunto e com busca. Entraram os seus códigos que estavam perdidos:
  - 🐞 *Achar e consertar erros:* Scanner Pro, Analisador + Corretor, Corretor Automático, Cirurgião Jurídico, Dependências (npm, pnpm, yarn, pip).
  - 🔍 *Entender o projeto:* Mapeador, Dissecador, Raio-X de Projetos, Analisador de Projeto, Comparador de Versões, Catalogador de Códigos.
  - 📂 *Arquivos e zip:* Raio-X de ZIP, Raio-X de Pacotes (APK/.exe), Leitor Universal, Dividir e Juntar, Procurar e Substituir.
  - 🚀 *Preparar e publicar:* Preparador Universal, PWA Corrector, SK Oficina v4.
  - 🗄️ *Banco:* Caça Esquema SQL. · 💬 *IA e código:* Playground IA.
- **Uma conversa com a outra:** as ferramentas recebem o projeto em uso sozinhas. E quando uma ferramenta gera um **.zip** (ex.: o Preparador, o Corretor), o Caça-Bug pergunta se quer guardar como projeto — aí ele segue para a próxima ferramenta.
- **▶ Abrir o app** (em 📁 Projetos): roda o projeto aqui dentro, sem servidor — inclusive o **jurídico HTML**. Funciona na página publicada, no APK e no PC.
- **☁️ GitHub** (em 📁 Projetos): guarda o projeto num repositório seu, **privado**, como cópia de segurança. Cada envio vira uma versão. Nunca manda node_modules, .git, restos da Replit nem senhas (.env). O token fica só no aparelho.
- **Versão de PC:** motor novo (o mesmo do jurídico de PC): ponte das IAs (Monica e outras que o navegador bloqueia), terminal, faxina, e não "abre e fecha".

Ficaram de fora (já existe coisa melhor dentro): Cirurgião 2.0 e 3.0 (o 4.5 já está), Gerador APK (= Gerador EAS), e as cópias mais velhas do Raio-X, do Preparador e do Caça SQL.

# 🐞 Caça-Bug para PC (.exe) — 1.4 (16/11)

O Caça-Bug numa janela própria do Windows, **com o terminal do computador** ligando sozinho (aba 💻 Terminal).
Os projetos que você manda para o terminal ficam em **C:\Mini-SK\NOME**.

## Os quatro juntos
Mini SK = **7680** · Laboratório = **7690** · Laboratório 2 = **7700** · Caça-Bug = **7710**. Abrem ao mesmo tempo, cada um na sua janela.

## No 💻 Terminal
▶ Ligar tudo · 🚀 Rodar · ⏹ Parar · 🦙 Ollama · 🗣 Voz Francisco (no PC já liga sozinha) · 🧰 Verificar e instalar (winget, só o que falta) · 🩺 Terminal parado?
🔎 Análise (git log/diff, o que pesa, arquivos grandes, restos da Replit, pacotes sem uso, npm audit) · 🚀 Publicar na Vercel/Netlify · 🧼 Zip limpo · 👁 ver o projeto rodando aqui dentro.

## Como gerar o .exe
1. No Mini SK: abra este zip como projeto → 🐙 GitHub → repositório **privado** → enviar.
2. GitHub → **Actions** → "Programa .exe para Windows" → **Run workflow**.
3. Quando ficar verde: **Releases** → baixe **CacaBug-Instalar.exe**.
