# 📋 Plano do projeto: laboratorio-sk-pc (5)

_Gerado em 09/12/2026, 15:12:34 — sem IA, lendo os arquivos._

## 📊 Visão geral
| Item | Valor |
|---|---|
| Arquivos | 294 |
| Linhas | 51.049 |
| Telas/páginas | 38 |
| Rotas do backend | 5 |
| Chamadas do app | 10 |
| Tabelas do banco | 0 |
| Variáveis de ambiente | 14 |

**Linguagens:** JavaScript (160), HTML (38), Imagem (35), Python (12), Markdown (9), JSON (8), Outros (8), CSS (6), Imagem SVG (6), Batch (Windows) (5), Shell (3), YAML (2), Ícone (2)

## 💡 O que fazer (em ordem)
1. 🧹 Tirar a Replit de 42 arquivo(s) (🏗️ Preparar → Fazer tudo)
2. 🔌 O app chama 4 endereço(s) que o backend deste projeto NÃO tem — veja "O que falta no backend"
3. 🔐 Criar um .env.example com: AI_INTEGRATIONS_GEMINI_API_KEY, AI_INTEGRATIONS_GEMINI_BASE_URL, BASE_PATH, DADOS_EM, DATABASE_URL, DATAJUD_KEY, GITHUB_STEP_SUMMARY, LOCALAPPDATA, PONTE_BASE, PONTE_CODIGO, PONTE_PORTA, PORT… (os valores você coloca no servidor, nunca no código)
4. 🚫 Criar .gitignore (não mandar node_modules ao GitHub)

## 🚀 Por onde começa
- `app/ferramentas/ai-studio/index.html`
- `app/ferramentas/cacabug/index.html`
- `app/ferramentas/estudio-historias/index.html`
- `app/ferramentas/laboratorio-projetos/index.html`
- `app/ferramentas/navegador-sk/index.html`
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
| `app/ferramentas/ai-studio/ferramentas/dividir-juntar.html` | app/ferramentas/ai-studio/ferramentas/dividir-juntar.html |
| `app/ferramentas/ai-studio/ferramentas/gerenciador-chaves.html` | app/ferramentas/ai-studio/ferramentas/gerenciador-chaves.html |
| `app/ferramentas/ai-studio/ferramentas/imagem.html` | app/ferramentas/ai-studio/ferramentas/imagem.html |
| `app/ferramentas/ai-studio/ferramentas/leitor-backup.html` | app/ferramentas/ai-studio/ferramentas/leitor-backup.html |
| `app/ferramentas/ai-studio/ferramentas/markdown.html` | app/ferramentas/ai-studio/ferramentas/markdown.html |
| `app/ferramentas/ai-studio/index.html` | app/ferramentas/ai-studio/index.html |
| `app/ferramentas/banco-neon.html` | app/ferramentas/banco-neon.html |
| `app/ferramentas/cacabug/index.html` | app/ferramentas/cacabug/index.html |
| `app/ferramentas/colecionador.html` | app/ferramentas/colecionador.html |
| `app/ferramentas/comparador.html` | app/ferramentas/comparador.html |
| `app/ferramentas/desmontador-backup.html` | app/ferramentas/desmontador-backup.html |
| `app/ferramentas/desmontador-codigo.html` | app/ferramentas/desmontador-codigo.html |
| `app/ferramentas/estudio-historias/index.html` | app/ferramentas/estudio-historias/index.html |
| `app/ferramentas/faxina-projetos.html` | app/ferramentas/faxina-projetos.html |
| `app/ferramentas/laboratorio-projetos/ferramentas/arrumador.html` | app/ferramentas/laboratorio-projetos/ferramentas/arrumador.html |
| `app/ferramentas/laboratorio-projetos/ferramentas/colador.html` | app/ferramentas/laboratorio-projetos/ferramentas/colador.html |
| `app/ferramentas/laboratorio-projetos/ferramentas/dissecador.html` | app/ferramentas/laboratorio-projetos/ferramentas/dissecador.html |
| `app/ferramentas/laboratorio-projetos/ferramentas/dividir-juntar.html` | app/ferramentas/laboratorio-projetos/ferramentas/dividir-juntar.html |
| `app/ferramentas/laboratorio-projetos/ferramentas/faxina.html` | app/ferramentas/laboratorio-projetos/ferramentas/faxina.html |
| `app/ferramentas/laboratorio-projetos/ferramentas/iara-suite.html` | app/ferramentas/laboratorio-projetos/ferramentas/iara-suite.html |
| `app/ferramentas/laboratorio-projetos/ferramentas/juntador.html` | app/ferramentas/laboratorio-projetos/ferramentas/juntador.html |
| `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/index.html` | app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/index.html |
| `app/ferramentas/laboratorio-projetos/ferramentas/mapeador.html` | app/ferramentas/laboratorio-projetos/ferramentas/mapeador.html |
| `app/ferramentas/laboratorio-projetos/ferramentas/meu-projeto.html` | app/ferramentas/laboratorio-projetos/ferramentas/meu-projeto.html |
| `app/ferramentas/laboratorio-projetos/ferramentas/montador.html` | app/ferramentas/laboratorio-projetos/ferramentas/montador.html |
| `app/ferramentas/laboratorio-projetos/ferramentas/numerador.html` | app/ferramentas/laboratorio-projetos/ferramentas/numerador.html |
| `app/ferramentas/laboratorio-projetos/ferramentas/picotador.html` | app/ferramentas/laboratorio-projetos/ferramentas/picotador.html |
| `app/ferramentas/laboratorio-projetos/ferramentas/preparador.html` | app/ferramentas/laboratorio-projetos/ferramentas/preparador.html |
| `app/ferramentas/laboratorio-projetos/ferramentas/projeto-lab.html` | app/ferramentas/laboratorio-projetos/ferramentas/projeto-lab.html |
| `app/ferramentas/laboratorio-projetos/ferramentas/replicador.html` | app/ferramentas/laboratorio-projetos/ferramentas/replicador.html |
| `app/ferramentas/laboratorio-projetos/index.html` | app/ferramentas/laboratorio-projetos/index.html |
| `app/ferramentas/laboratorio.html` | app/ferramentas/laboratorio.html |
| `app/ferramentas/navegador-sk/index.html` | app/ferramentas/navegador-sk/index.html |
| `app/ferramentas/organizador-codigos.html` | app/ferramentas/organizador-codigos.html |
| `app/ferramentas/raio-x-zip.html` | app/ferramentas/raio-x-zip.html |
| `app/index.html` | app/index.html |
| `electron/navegador.html` | electron/navegador.html |
| `index.html` | index.html |

## 🖥️ Rotas do backend
| Método | Rota | Arquivo |
|---|---|---|
| GET | `/api/ementas` | app/ferramentas/cacabug/ferramentas/raiox-projetos.js |
| POST | `/api/ementas` | app/ferramentas/cacabug/ferramentas/raiox-projetos.js |
| POST | `/api/documentos` | app/ferramentas/cacabug/ferramentas/raiox-projetos.js |
| POST | `/api/importar` | app/ferramentas/cacabug/ferramentas/raiox-projetos.js |
| POST | `/api/ai/stream` | app/ferramentas/cacabug/ferramentas/raiox-projetos.js |

## 📡 O que o app pede ao servidor
| Método | Endereço | Onde |
|---|---|---|
| POST | `/models/${encodeURIComponent(c.modelo)}:generateContent` | app/ferramentas/cacabug/ferramentas/cirurgiao.js |
| POST | `/messages` | app/ferramentas/cacabug/ferramentas/cirurgiao.js |
| POST | `/chat/completions` | app/ferramentas/cacabug/ferramentas/cirurgiao.js |
| GET | `/api/data` | app/ferramentas/cacabug/ferramentas/corretor-auto.js |
| POST | `/api/documentos` | app/ferramentas/cacabug/ferramentas/raiox-projetos.js |
| GET | `/api/ementas/${id}` | app/ferramentas/cacabug/ferramentas/raiox-projetos.js |
| POST | `/api/export/docx` | app/ferramentas/cacabug/ferramentas/raiox-projetos.js |
| POST | `/api/ai/stream` | app/ferramentas/cacabug/ferramentas/raiox-projetos.js |
| GET | `/proxy/ia` | app/ferramentas/estudio-historias/js/10-ia.js |
| GET | `/api/` | electron/faxina.cjs |

## 🔌 O que falta no backend
O app chama estes endereços, mas **nenhuma rota deste projeto responde**. Ou o backend ficou na Replit, ou está em outro projeto. Para recriar, cada linha vira uma rota:

| Método | Endereço | Quem chama |
|---|---|---|
| GET | `/api/data` | app/ferramentas/cacabug/ferramentas/corretor-auto.js |
| GET | `/api/ementas/${id}` | app/ferramentas/cacabug/ferramentas/raiox-projetos.js |
| POST | `/api/export/docx` | app/ferramentas/cacabug/ferramentas/raiox-projetos.js |
| GET | `/api/` | electron/faxina.cjs |

## 💤 Rotas que o app não usa
- GET `/api/ementas` — app/ferramentas/cacabug/ferramentas/raiox-projetos.js
- POST `/api/ementas` — app/ferramentas/cacabug/ferramentas/raiox-projetos.js
- POST `/api/importar` — app/ferramentas/cacabug/ferramentas/raiox-projetos.js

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
- openrouter.ai
- api.groq.com
- generativelanguage.googleapis.com
- api.anthropic.com
- api.openai.com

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
- api.npmjs.org
- api.openai.com
- api.perplexity.ai
- api.x.ai
- cdn.jsdelivr.net
- cdn.tailwindcss.com
- cdnjs.cloudflare.com
- codeload.github.com
- cors-anywhere.herokuapp.com
- corsproxy.io
- data.jsdelivr.com
- esm.sh
- expo.dev
- fonts.googleapis.com
- fonts.gstatic.com
- generativelanguage.googleapis.com
- github.com
- html.duckduckgo.com
- image.pollinations.ai
- jsonp.afeld.me
- nodejs.org
- openapi.monica.im
- openrouter.ai
- pixabay.com
- portal.stf.jus.br
- portal.trt3.jus.br
- pt.wikipedia.org
- pypi.org
- r.jina.ai
- raw.github.com
- raw.githubusercontent.com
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
- www.pexels.com
- www.planalto.gov.br
- www.stf.jus.br
- www.stj.jus.br
- www.tjmg.jus.br

## 📦 Peças principais (dependências)
`msedge-tts` · `pg` · `ws`

## 🧹 Arquivos com coisa da Replit
- app/ferramentas/ai-studio/js/rodar-projeto.js
- app/ferramentas/ai-studio/js/sk-repo.js
- app/ferramentas/ai-studio/kits/organizar.py
- app/ferramentas/ai-studio/kits/servir.py
- app/ferramentas/cacabug/ferramentas/analisador-projeto.js
- app/ferramentas/cacabug/ferramentas/analisador-universal.js
- app/ferramentas/cacabug/ferramentas/catalogador.js
- app/ferramentas/cacabug/ferramentas/cirurgiao.js
- app/ferramentas/cacabug/ferramentas/comparador-versoes.js
- app/ferramentas/cacabug/ferramentas/corretor-auto.js
- app/ferramentas/cacabug/ferramentas/mapeador.js
- app/ferramentas/cacabug/ferramentas/montar.py
- app/ferramentas/cacabug/ferramentas/oficina-v4.js
- app/ferramentas/cacabug/ferramentas/preparador.js
- app/ferramentas/cacabug/ferramentas/procurar.js
- app/ferramentas/cacabug/ferramentas/projeto-lab.js
- app/ferramentas/cacabug/ferramentas/raiox-pacotes.js
- app/ferramentas/cacabug/ferramentas/raiox-projetos.js
- app/ferramentas/cacabug/ferramentas/raiox-zip.js
- app/ferramentas/cacabug/ferramentas/raiox.js
- app/ferramentas/cacabug/js/30-projeto.js
- app/ferramentas/cacabug/js/46-limpo.js
- app/ferramentas/cacabug/js/47-abrir-github.js
- app/ferramentas/cacabug/js/60-comparar.js
- app/ferramentas/cacabug/js/80-terminal.js
- app/ferramentas/cacabug/js/99-app.js
- app/ferramentas/cacabug/js/lib/expo-core.js
- app/ferramentas/cacabug/js/lib/plano-core.js
- app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/15a-tar.js
- app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/16-lab-ferramentas.js
- app/ferramentas/laboratorio-projetos/js/60-ferramentas.js
- app/ferramentas/laboratorio-projetos/js/95-fatiador.js
- app/ferramentas/laboratorio-projetos/js/96-recuperar.js
- app/ferramentas/laboratorio-projetos/js/96e-editar.js
- app/ferramentas/laboratorio-projetos/js/98x-raiox.js
- app/ferramentas/laboratorio-projetos/js/sk-repo.js
- app/ferramentas/laboratorio-projetos/kits/kit-replit.cjs
- app/ferramentas/laboratorio-projetos/kits/organizar.py
- app/ferramentas/laboratorio-projetos/kits/servir.py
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
│  ├─ 📁 ferramentas/
│  │  ├─ 📁 ai-studio/
│  │  │  ├─ 📁 ferramentas/
│  │  │  │  ├─ dividir-juntar.html
│  │  │  │  ├─ gerenciador-chaves.html
│  │  │  │  ├─ imagem.html
│  │  │  │  ├─ leitor-backup.html
│  │  │  │  └─ markdown.html
│  │  │  ├─ 📁 icons/
│  │  │  │  ├─ icon-192.png
│  │  │  │  └─ icon-512.png
│  │  │  ├─ 📁 js/
│  │  │  │  ├─ economico.js
│  │  │  │  ├─ editor-projeto.js
│  │  │  │  ├─ pacotes.js
│  │  │  │  ├─ pc-acoes.js
│  │  │  │  ├─ pc-extras.js
│  │  │  │  ├─ ponte-pai.js
│  │  │  │  ├─ repo-ais.js
│  │  │  │  ├─ rodar-projeto.js
│  │  │  │  ├─ saldo-comum.js
│  │  │  │  ├─ sk-repo.js
│  │  │  │  ├─ voz-ais.js
│  │  │  │  ├─ voz-conversa.js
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
│  │  ├─ 📁 cacabug/
│  │  │  ├─ 📁 css/
│  │  │  │  └─ app.css
│  │  │  ├─ 📁 ferramentas/
│  │  │  │  ├─ analisador-corretor.js
│  │  │  │  ├─ analisador-projeto.js
│  │  │  │  ├─ analisador-universal.js
│  │  │  │  ├─ caca-sql.js
│  │  │  │  ├─ catalogador.js
│  │  │  │  ├─ cirurgiao-juridico.js
│  │  │  │  ├─ cirurgiao.js
│  │  │  │  ├─ comparador-versoes.js
│  │  │  │  ├─ corretor-auto.js
│  │  │  │  ├─ dependencias.js
│  │  │  │  ├─ desembrulhar.js
│  │  │  │  ├─ dissecador.js
│  │  │  │  ├─ dividir-juntar.js
│  │  │  │  ├─ gerador-eas.js
│  │  │  │  ├─ leitor.js
│  │  │  │  ├─ mapeador.js
│  │  │  │  ├─ montar.py
│  │  │  │  ├─ oficina-v4.js
│  │  │  │  ├─ ordem.txt
│  │  │  │  ├─ playground.js
│  │  │  │  ├─ preparador.js
│  │  │  │  ├─ procurar.js
│  │  │  │  ├─ projeto-lab.js
│  │  │  │  ├─ pwa.js
│  │  │  │  ├─ raiox-pacotes.js
│  │  │  │  ├─ raiox-projetos.js
│  │  │  │  ├─ raiox-zip.js
│  │  │  │  ├─ raiox.js
│  │  │  │  ├─ scanner-pro.js
│  │  │  │  └─ triagem.js
│  │  │  ├─ 📁 icons/
│  │  │  │  ├─ icon-192.png
│  │  │  │  └─ icon-512.png
│  │  │  ├─ 📁 js/
│  │  │  │  ├─ 📁 lib/
│  │  │  │  │  ├─ expo-core.js
│  │  │  │  │  ├─ organizar-core.js
│  │  │  │  │  └─ plano-core.js
│  │  │  │  ├─ 00-core.js
│  │  │  │  ├─ 20-zip.js
│  │  │  │  ├─ 30-projeto.js
│  │  │  │  ├─ 40-ferramentas.js
│  │  │  │  ├─ 45-organizar.js
│  │  │  │  ├─ 46-limpo.js
│  │  │  │  ├─ 47-abrir-github.js
│  │  │  │  ├─ 50-relatorios.js
│  │  │  │  ├─ 60-comparar.js
│  │  │  │  ├─ 70-ia.js
│  │  │  │  ├─ 80-terminal.js
│  │  │  │  ├─ 99-app.js
│  │  │  │  ├─ janela-pc.js
│  │  │  │  └─ tema.js
│  │  │  ├─ 📁 lib/
│  │  │  │  ├─ acorn.min.js
│  │  │  │  ├─ diff-LICENSE.txt
│  │  │  │  ├─ diff.min.js
│  │  │  │  ├─ jszip-LICENSE.md
│  │  │  │  ├─ jszip.min.js
│  │  │  │  └─ pako.min.js
│  │  │  ├─ index.html
│  │  │  ├─ LEIA-ME.md
│  │  │  ├─ manifest.json
│  │  │  ├─ README.md
│  │  │  └─ sw.js
│  │  ├─ 📁 estudio-historias/
│  │  │  ├─ 📁 __pycache__/
│  │  │  │  └─ voz-clonada.cpython-313.pyc
│  │  │  ├─ 📁 css/
│  │  │  │  └─ estilo.css
│  │  │  ├─ 📁 icones/
│  │  │  │  └─ icone.svg
│  │  │  ├─ 📁 js/
│  │  │  │  ├─ 00-base.js
│  │  │  │  ├─ 10-ia.js
│  │  │  │  ├─ 20-caso.js
│  │  │  │  ├─ 30-roteiro.js
│  │  │  │  ├─ 40-voz.js
│  │  │  │  ├─ 42-som.js
│  │  │  │  ├─ 44-voz-ia.js
│  │  │  │  ├─ 46-musica.js
│  │  │  │  ├─ 47-voz-clonada.js
│  │  │  │  ├─ 50-imagens.js
│  │  │  │  ├─ 52-imagens-ia.js
│  │  │  │  ├─ 60-video.js
│  │  │  │  ├─ 70-config.js
│  │  │  │  ├─ 75-arrumar.js
│  │  │  │  └─ 90-inicio.js
│  │  │  ├─ 📁 kits/
│  │  │  │  ├─ arrumar-tudo-pc.bat
│  │  │  │  ├─ arrumar-tudo-termux.sh
│  │  │  │  ├─ faxina-pc.bat
│  │  │  │  └─ faxina-termux.sh
│  │  │  ├─ index.html
│  │  │  ├─ instalar-voz-clonada.bat
│  │  │  ├─ LEIA-ME.md
│  │  │  ├─ manifest.json
│  │  │  ├─ sw.js
│  │  │  ├─ voz-clonada.py
│  │  │  └─ voz-francisco.py
│  │  ├─ 📁 laboratorio-projetos/
│  │  │  ├─ 📁 css/
│  │  │  │  ├─ antigo.css
│  │  │  │  ├─ app.css
│  │  │  │  └─ extra.css
│  │  │  ├─ 📁 ferramentas/
│  │  │  │  ├─ 📁 laboratorio2/
│  │  │  │  │  ├─ 📁 js/
│  │  │  │  │  │  ├─ 00-casca.js
│  │  │  │  │  │  ├─ 02-importar.js
│  │  │  │  │  │  ├─ 03-dependencias.js
│  │  │  │  │  │  ├─ 04-analisar.js
│  │  │  │  │  │  ├─ 05-plano.js
│  │  │  │  │  │  ├─ 05a-markdown.js
│  │  │  │  │  │  ├─ 06-scripts.js
│  │  │  │  │  │  ├─ 06b-scripts-fim.js
│  │  │  │  │  │  ├─ 07-terminal.js
│  │  │  │  │  │  ├─ 07a-busca-npm.js
│  │  │  │  │  │  ├─ 08-exportar.js
│  │  │  │  │  │  ├─ 09-integracao.js
│  │  │  │  │  │  ├─ 10-celular.js
│  │  │  │  │  │  ├─ 11-lab-base.js
│  │  │  │  │  │  ├─ 12-lab-mapa.js
│  │  │  │  │  │  ├─ 13-lab-previa.js
│  │  │  │  │  │  ├─ 14-lab-pesquisa.js
│  │  │  │  │  │  ├─ 15-lab-comparar.js
│  │  │  │  │  │  ├─ 15a-tar.js
│  │  │  │  │  │  ├─ 16-lab-ferramentas.js
│  │  │  │  │  │  ├─ 17-lab-termux.js
│  │  │  │  │  │  └─ 18-lab-desmontar.js
│  │  │  │  │  ├─ 📁 lib/
│  │  │  │  │  │  ├─ acorn.min.js
│  │  │  │  │  │  ├─ jszip.min.js
│  │  │  │  │  │  └─ pako.min.js
│  │  │  │  │  ├─ index.html
│  │  │  │  │  └─ LEIA-ME.md
│  │  │  │  ├─ arrumador.html
│  │  │  │  ├─ colador.html
│  │  │  │  ├─ dissecador.html
│  │  │  │  ├─ dividir-juntar.html
│  │  │  │  ├─ faxina.html
│  │  │  │  ├─ iara-suite.html
│  │  │  │  ├─ juntador.html
│  │  │  │  ├─ mapeador.html
│  │  │  │  ├─ meu-projeto.html
│  │  │  │  ├─ montador.html
│  │  │  │  ├─ numerador.html
│  │  │  │  ├─ picotador.html
│  │  │  │  ├─ preparador.html
│  │  │  │  ├─ projeto-lab.html
│  │  │  │  └─ replicador.html
│  │  │  ├─ 📁 js/
│  │  │  │  ├─ 00-base.js
│  │  │  │  ├─ 10-banco.js
│  │  │  │  ├─ 20-importar.js
│  │  │  │  ├─ 30-analise.js
│  │  │  │  ├─ 40-plano.js
│  │  │  │  ├─ 50-comparar.js
│  │  │  │  ├─ 60-ferramentas.js
│  │  │  │  ├─ 70-ia.js
│  │  │  │  ├─ 75-memoria.js
│  │  │  │  ├─ 80-terminal.js
│  │  │  │  ├─ 90-lab-ponte.js
│  │  │  │  ├─ 91-lab-base.js
│  │  │  │  ├─ 92-lab-mapa.js
│  │  │  │  ├─ 93-lab-previa.js
│  │  │  │  ├─ 94-lab-desmontar.js
│  │  │  │  ├─ 95-fatiador.js
│  │  │  │  ├─ 96-recuperar.js
│  │  │  │  ├─ 96e-editar.js
│  │  │  │  ├─ 96f-ponte-studio.js
│  │  │  │  ├─ 96g-repo.js
│  │  │  │  ├─ 97-brincar.js
│  │  │  │  ├─ 98-combinar.js
│  │  │  │  ├─ 98w-desembrulhar.js
│  │  │  │  ├─ 98x-raiox.js
│  │  │  │  ├─ 98x2-raiox-mais.js
│  │  │  │  ├─ 98y-grupos.js
│  │  │  │  ├─ 98z-navegar.js
│  │  │  │  ├─ 99-app.js
│  │  │  │  ├─ sk-repo.js
│  │  │  │  └─ tema.js
│  │  │  ├─ 📁 kits/
│  │  │  │  ├─ 📁 receita-montar/
│  │  │  │  │  ├─ 📁 js/
│  │  │  │  │  │  └─ 40-ferramentas.js
│  │  │  │  │  ├─ montar.py
│  │  │  │  │  ├─ PEDIDO-PARA-A-IA.txt
│  │  │  │  │  ├─ RECEITA-MONTAR.md
│  │  │  │  │  └─ receita.json
│  │  │  │  ├─ faxina-painel.zip
│  │  │  │  ├─ faxina-rapida.zip
│  │  │  │  ├─ juntar.py
│  │  │  │  ├─ kit-replit.cjs
│  │  │  │  ├─ organizar.py
│  │  │  │  ├─ servir.py
│  │  │  │  └─ voz-francisco.py
│  │  │  ├─ 📁 lib/
│  │  │  │  ├─ acorn.min.js
│  │  │  │  └─ jszip.min.js
│  │  │  ├─ cb1.png
│  │  │  ├─ index.html
│  │  │  ├─ LEIA-ME.txt
│  │  │  └─ README.md
│  │  ├─ 📁 lib/
│  │  │  └─ jszip.min.js
│  │  ├─ 📁 navegador-sk/
│  │  │  ├─ 📁 css/
│  │  │  │  └─ estilo.css
│  │  │  ├─ 📁 icones/
│  │  │  │  └─ icone.svg
│  │  │  ├─ 📁 js/
│  │  │  │  ├─ 00-base.js
│  │  │  │  ├─ 10-busca.js
│  │  │  │  ├─ 20-traducao.js
│  │  │  │  ├─ 30-leitura.js
│  │  │  │  ├─ 40-pagina.js
│  │  │  │  ├─ 50-guardar.js
│  │  │  │  └─ 90-inicio.js
│  │  │  ├─ index.html
│  │  │  ├─ LEIA-ME.md
│  │  │  ├─ manifest.json
│  │  │  └─ sw.js
│  │  ├─ banco-neon.html
│  │  ├─ colecionador.html
│  │  ├─ comparador.html
│  │  ├─ desmontador-backup.html
│  │  ├─ desmontador-codigo.html
│  │  ├─ faxina-projetos.html
│  │  ├─ laboratorio.html
│  │  ├─ organizador-codigos.html
│  │  └─ raio-x-zip.html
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
│  ├─ favicon.ico
│  ├─ index.html
│  ├─ manifest.json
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
├─ ABRIR-LABORATORIO.bat
├─ apk.config.json
├─ favicon.ico
├─ index.html
├─ LEIA-ME.md
├─ manifest.json
├─ package.json
└─ service-worker.js
```
