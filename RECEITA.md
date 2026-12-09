# 🧬 Receita para recriar: AI Studio PC

_Gerada sem IA, lendo 295 arquivo(s). Serve para remontar este app como HTML modular — com qualquer IA, um arquivo por vez._

## 1. O que é

- **Nome:** AI Studio PC
- **Partes de código:** 199 (38 tela, 154 logica, 1 servidor, 0 dados, 6 estilo)
- **Tem servidor (rotas /api):** sim — veja o passo do servidor
- **Peças de fora (bibliotecas):** @capacitor/cli, @neondatabase/serverless, @replit/vite-plugin-runtime-error-modal, @workspace/db, child_process, crypto, electron, express, fs, http, mammoth, msedge-tts, net, os, path, pg, react, react-native, react-native-webview, readline, vite, ws, x, zlib

## 2. Estrutura modular proposta

```
index.html            ← a página; chama os módulos NA ORDEM
css/app.css           ← o visual
js/00-core.js         ← a "locomotiva": cria window.APP (registrar, guardar, avisar)
js/10-economico.js    ← 💰 Modo econômico — AI Studio (04/12) O que mais gastava crédito: mand (era app/ferramentas/ai-studio/js/economico.js)
js/15-editor-projeto.js← 💻 Editor ↔ Projeto ↔ Terminal — AI Studio (04/12) O 💻 Editor agora t (era app/ferramentas/ai-studio/js/editor-projeto.js)
js/20-pacotes.js      ← AI Studio — pacotes.js (05/12) 📚 PACOTES DE INSTRUÇÃO que você LIGA q (era app/ferramentas/ai-studio/js/pacotes.js)
js/25-pc-acoes.js     ← AI Studio — pc-acoes.js (01/12) ⚡ AÇÕES NO TERMINAL, num toque — o "te (era app/ferramentas/ai-studio/js/pc-acoes.js)
js/30-pc-extras.js    ← logica (era app/ferramentas/ai-studio/js/pc-extras.js)
js/35-ponte-pai.js    ← 🔗 Ponte com quem abriu o AI Studio (Caça-Bug, jurídico…) — 04/12 Fala (era app/ferramentas/ai-studio/js/ponte-pai.js)
js/40-repo-ais.js     ← AI Studio — repo-ais.js (05/12): ☁️ o repositório do GitHub como banco (era app/ferramentas/ai-studio/js/repo-ais.js)
js/45-rodar-projeto.js← ▶ Rodar meu projeto · 🧩 Juntar num HTML — AI Studio (04/12) Um lugar  (era app/ferramentas/ai-studio/js/rodar-projeto.js)
js/50-saldo-comum.js  ← 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você col (era app/ferramentas/ai-studio/js/saldo-comum.js)
js/55-sk-repo.js      ← ☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12) Igual ao da Replit: (era app/ferramentas/ai-studio/js/sk-repo.js)
js/60-voz-ais.js      ← AI Studio — voz-ais.js (05/12): liga o 🎙 Conversar por voz (SK_VOZ) n (era app/ferramentas/ai-studio/js/voz-ais.js)
js/65-voz-conversa.js ← 🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/1 (era app/ferramentas/ai-studio/js/voz-conversa.js)
js/70-zip-indice.js   ← 📑 Índice do zip — AI Studio (04/12) Antes de mandar um projeto .zip p (era app/ferramentas/ai-studio/js/zip-indice.js)
js/75-juntar.js       ← -*- coding: utf-8 -*- (era app/ferramentas/ai-studio/kits/juntar.py)
js/80-organizar.js    ← -*- coding: utf-8 -*- (era app/ferramentas/ai-studio/kits/organizar.py)
js/85-servir.js       ← -*- coding: utf-8 -*- (era app/ferramentas/ai-studio/kits/servir.py)
js/90-voz-francisco.js← !/usr/bin/env python3 -*- coding: utf-8 -*- (era app/ferramentas/ai-studio/kits/voz-francisco.py)
js/91-segredos.js     ← 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem par (era app/ferramentas/ai-studio/lib/segredos.js)
js/92-analisador-corretor.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cacabug/ferramentas/analisador-corretor.js)
js/93-analisador-projeto.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cacabug/ferramentas/analisador-projeto.js)
js/94-analisador-universal.js← Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite a (era app/ferramentas/cacabug/ferramentas/analisador-universal.js)
js/95-caca-sql.js     ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cacabug/ferramentas/caca-sql.js)
js/96-catalogador.js  ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cacabug/ferramentas/catalogador.js)
js/97-cirurgiao-juridico.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cacabug/ferramentas/cirurgiao-juridico.js)
js/98-cirurgiao.js    ← Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite a (era app/ferramentas/cacabug/ferramentas/cirurgiao.js)
js/98-comparador-versoes.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cacabug/ferramentas/comparador-versoes.js)
js/98-corretor-auto.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cacabug/ferramentas/corretor-auto.js)
js/98-dependencias.js ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cacabug/ferramentas/dependencias.js)
js/98-desembrulhar.js ← Ferramenta do Caça-Bug — vinda do Laboratório (16/11) (era app/ferramentas/cacabug/ferramentas/desembrulhar.js)
js/98-dissecador.js   ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cacabug/ferramentas/dissecador.js)
js/98-dividir-juntar.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cacabug/ferramentas/dividir-juntar.js)
js/98-gerador-eas.js  ← Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite a (era app/ferramentas/cacabug/ferramentas/gerador-eas.js)
js/98-leitor.js       ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cacabug/ferramentas/leitor.js)
js/98-mapeador.js     ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cacabug/ferramentas/mapeador.js)
js/98-montar.js       ← Monta ferramentas/*.js do Caça-Bug a partir dos HTML originais (sem me (era app/ferramentas/cacabug/ferramentas/montar.py)
js/98-oficina-v4.js   ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cacabug/ferramentas/oficina-v4.js)
js/98-playground.js   ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cacabug/ferramentas/playground.js)
js/98-preparador.js   ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cacabug/ferramentas/preparador.js)
js/98-procurar.js     ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cacabug/ferramentas/procurar.js)
js/98-projeto-lab.js  ← Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite a (era app/ferramentas/cacabug/ferramentas/projeto-lab.js)
js/98-pwa.js          ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cacabug/ferramentas/pwa.js)
js/98-raiox-pacotes.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cacabug/ferramentas/raiox-pacotes.js)
js/98-raiox-zip.js    ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cacabug/ferramentas/raiox-zip.js)
js/98-raiox.js        ← Ferramenta do Caça-Bug — vinda do Laboratório (16/11) (era app/ferramentas/cacabug/ferramentas/raiox.js)
js/98-scanner-pro.js  ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cacabug/ferramentas/scanner-pro.js)
js/98-triagem.js      ← Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite a (era app/ferramentas/cacabug/ferramentas/triagem.js)
js/98-zip.js          ← Caça-Bug — 20-zip.js (o mesmo do Mini SK) Lê e cria arquivos .zip SEM  (era app/ferramentas/cacabug/js/20-zip.js)
js/98-projeto.js      ← Caça-Bug — 30-projeto.js Projetos: importar (.zip, arquivos soltos ou  (era app/ferramentas/cacabug/js/30-projeto.js)
js/98-ferramentas.js  ← Caça-Bug — 40-ferramentas.js Abre cada ferramenta (Cirurgião, Projeto  (era app/ferramentas/cacabug/js/40-ferramentas.js)
js/98-organizar.js    ← Caça-Bug — 45-organizar.js Aba 🗂️ Organizar: pega o projeto em uso (a (era app/ferramentas/cacabug/js/45-organizar.js)
js/98-limpo.js        ← Caça-Bug 1.4 — 46-limpo.js · 🧼 ZIP LIMPO (16/11) Projeto baixado da R (era app/ferramentas/cacabug/js/46-limpo.js)
js/98-abrir-github.js ← Caça-Bug 2.0 — 47-abrir-github.js (03/12) ▶ ABRIR O APP: roda um proje (era app/ferramentas/cacabug/js/47-abrir-github.js)
js/98-relatorios.js   ← Caça-Bug — 50-relatorios.js 📋 Relatórios guardados: cada análise fica (era app/ferramentas/cacabug/js/50-relatorios.js)
js/98-comparar.js     ← Caça-Bug — 60-comparar.js ⚖️ Comparar versões: escolha 2 ou mais proje (era app/ferramentas/cacabug/js/60-comparar.js)
js/98-ia.js           ← Caça-Bug — 70-ia.js · 🤖 IA O MEU CHAT aqui dentro: as suas chaves (Ge (era app/ferramentas/cacabug/js/70-ia.js)
js/98-terminal.js     ← Caça-Bug 1.4 — 80-terminal.js · 💻 TERMINAL DE VERDADE (16/11) O mesmo (era app/ferramentas/cacabug/js/80-terminal.js)
js/98-janela-pc.js    ← 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a ja (era app/ferramentas/cacabug/js/janela-pc.js)
js/98-expo-core.js    ← expo-core.js — ☁️ Consertar um projeto EXPO para gerar APK pelo EAS Us (era app/ferramentas/cacabug/js/lib/expo-core.js)
js/98-organizar-core.js← logica (era app/ferramentas/cacabug/js/lib/organizar-core.js)
js/98-plano-core.js   ← logica (era app/ferramentas/cacabug/js/lib/plano-core.js)
js/98-tema.js         ← 🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os  (era app/ferramentas/cacabug/js/tema.js)
js/98-base.js         ← Estúdio de Histórias — 00-base.js: peças comuns (banco no aparelho, av (era app/ferramentas/estudio-historias/js/00-base.js)
js/98-ia.js           ← Estúdio de Histórias — 10-ia.js: chama a IA (Gemini, Groq, OpenRouter  (era app/ferramentas/estudio-historias/js/10-ia.js)
js/98-caso.js         ← Estúdio de Histórias — 20-caso.js: contar o caso (falando ou escrevend (era app/ferramentas/estudio-historias/js/20-caso.js)
js/98-roteiro.js      ← Estúdio de Histórias — 30-roteiro.js: ver e mudar as cenas do roteiro (era app/ferramentas/estudio-historias/js/30-roteiro.js)
js/98-voz.js          ← Estúdio de Histórias — 40-voz.js: quem narra cada cena. 🎙️ a sua voz  (era app/ferramentas/estudio-historias/js/40-voz.js)
js/98-som.js          ← Estúdio de Histórias — 42-som.js: deixar a voz gravada limpa e "de loc (era app/ferramentas/estudio-historias/js/42-som.js)
js/98-voz-ia.js       ← Estúdio de Histórias — 44-voz-ia.js: outras vozes para narrar. 🤖 Voz  (era app/ferramentas/estudio-historias/js/44-voz-ia.js)
js/98-musica.js       ← Estúdio de Histórias — 46-musica.js: música de fundo criada pelo própr (era app/ferramentas/estudio-historias/js/46-musica.js)
js/98-voz-clonada.js  ← Estúdio de Histórias — 47-voz-clonada.js: 🧬 a SUA voz falando qualque (era app/ferramentas/estudio-historias/js/47-voz-clonada.js)
js/98-imagens.js      ← Estúdio de Histórias — 50-imagens.js: uma imagem para cada cena (criad (era app/ferramentas/estudio-historias/js/50-imagens.js)
js/98-imagens-ia.js   ← Estúdio de Histórias — 52-imagens-ia.js: criar imagens com IA, adaptad (era app/ferramentas/estudio-historias/js/52-imagens-ia.js)
js/98-video.js        ← Estúdio de Histórias — 60-video.js: junta voz + imagens + legenda e gr (era app/ferramentas/estudio-historias/js/60-video.js)
js/98-config.js       ← Estúdio de Histórias — 70-config.js: chave da IA e projeto (era app/ferramentas/estudio-historias/js/70-config.js)
js/98-arrumar.js      ← Estúdio de Histórias — 75-arrumar.js: 🧰 Arrumar tudo / 🧹 Faxina. PC  (era app/ferramentas/estudio-historias/js/75-arrumar.js)
js/98-inicio.js       ← Estúdio de Histórias — 90-inicio.js: abre o último projeto e liga as a (era app/ferramentas/estudio-historias/js/90-inicio.js)
js/98-voz-clonada.js  ← -*- coding: utf-8 -*- (era app/ferramentas/estudio-historias/voz-clonada.py)
js/98-voz-francisco.js← !/usr/bin/env python3 -*- coding: utf-8 -*- (era app/ferramentas/estudio-historias/voz-francisco.py)
js/98-casca.js        ← js/00-casca.js (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/00-casca.js)
js/98-importar.js     ← js/02-importar.js (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/02-importar.js)
js/98-dependencias.js ← js/03-dependencias.js (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/03-dependencias.js)
js/98-analisar.js     ← js/04-analisar.js (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/04-analisar.js)
js/98-plano.js        ← js/05-plano.js (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/05-plano.js)
js/98-05a-markdown.js ← js/05a-markdown.js (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/05a-markdown.js)
js/98-scripts.js      ← js/06-scripts.js (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/06-scripts.js)
js/98-06b-scripts-fim.js← js/06b-scripts-fim.js (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/06b-scripts-fim.js)
js/98-terminal.js     ← js/07-terminal.js (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/07-terminal.js)
js/98-07a-busca-npm.js← js/07a-busca-npm.js (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/07a-busca-npm.js)
js/98-exportar.js     ← js/08-exportar.js (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/08-exportar.js)
js/98-integracao.js   ← js/09-integracao.js (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/09-integracao.js)
js/98-celular.js      ← js/10-celular.js (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/10-celular.js)
js/98-lab-base.js     ← js/11-lab-base.js (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/11-lab-base.js)
js/98-lab-mapa.js     ← js/12-lab-mapa.js (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/12-lab-mapa.js)
js/98-lab-previa.js   ← js/13-lab-previa.js (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/13-lab-previa.js)
js/98-lab-pesquisa.js ← js/14-lab-pesquisa.js (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/14-lab-pesquisa.js)
js/98-lab-comparar.js ← js/15-lab-comparar.js (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/15-lab-comparar.js)
js/98-15a-tar.js      ← js/15a-tar.js (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/15a-tar.js)
js/98-lab-ferramentas.js← js/16-lab-ferramentas.js (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/16-lab-ferramentas.js)
js/98-lab-termux.js   ← LABORATÓRIO 2 — 17-lab-termux.js · 💻 TERMINAL DE VERDADE (16/11) Troc (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/17-lab-termux.js)
js/98-lab-desmontar.js← js/18-lab-desmontar.js (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/18-lab-desmontar.js)
js/98-base.js         ← Laboratório — 00-base.js: peças comuns (LB) (era app/ferramentas/laboratorio-projetos/js/00-base.js)
js/98-banco.js        ← Laboratório — 10-banco.js: os projetos guardados no aparelho (IndexedD (era app/ferramentas/laboratorio-projetos/js/10-banco.js)
js/98-importar.js     ← Laboratório — 20-importar.js: traz um projeto (.zip, .tar.gz, pasta, u (era app/ferramentas/laboratorio-projetos/js/20-importar.js)
js/98-analise.js      ← Laboratório — 30-analise.js: lê o projeto INTEIRO (vários arquivos ou  (era app/ferramentas/laboratorio-projetos/js/30-analise.js)
js/98-plano.js        ← Laboratório — 40-plano.js: o PLANO MACRO do projeto, em .md (para ler  (era app/ferramentas/laboratorio-projetos/js/40-plano.js)
js/98-comparar.js     ← Laboratório — 50-comparar.js: ⚖️ A (o que funciona) × B (o que não fun (era app/ferramentas/laboratorio-projetos/js/50-comparar.js)
js/98-ferramentas.js  ← Laboratório — 60-ferramentas.js: 🧰 AS SUAS FERRAMENTAS NUM LUGAR SÓ.  (era app/ferramentas/laboratorio-projetos/js/60-ferramentas.js)
js/98-ia.js           ← Laboratório — 70-ia.js: 🤖 IA — o MEU CHAT aqui dentro (chat livre, do (era app/ferramentas/laboratorio-projetos/js/70-ia.js)
js/98-memoria.js      ← Laboratório — 75-memoria.js: 📒 MEMÓRIA — o caderno de cada projeto (e (era app/ferramentas/laboratorio-projetos/js/75-memoria.js)
js/98-terminal.js     ← Laboratório — 80-terminal.js: 💻 TERMINAL DE VERDADE — com a MESMA lóg (era app/ferramentas/laboratorio-projetos/js/80-terminal.js)
js/98-lab-ponte.js    ← Laboratório — 90-lab-ponte.js: a "tomada" que deixa as ferramentas do  (era app/ferramentas/laboratorio-projetos/js/90-lab-ponte.js)
js/98-lab-base.js     ← 91-lab-base.js (veio do Laboratório antigo) — o que ele entende como " (era app/ferramentas/laboratorio-projetos/js/91-lab-base.js)
js/98-lab-mapa.js     ← js/12-lab-mapa.js (era app/ferramentas/laboratorio-projetos/js/92-lab-mapa.js)
js/98-lab-previa.js   ← js/13-lab-previa.js (era app/ferramentas/laboratorio-projetos/js/93-lab-previa.js)
js/98-lab-desmontar.js← js/18-lab-desmontar.js (era app/ferramentas/laboratorio-projetos/js/94-lab-desmontar.js)
js/98-fatiador.js     ← Laboratório — 95-fatiador.js: ✂️ FATIADOR INTELIGENTE Pega um arquivo  (era app/ferramentas/laboratorio-projetos/js/95-fatiador.js)
js/98-recuperar.js    ← Laboratório — 96-recuperar.js: ♻️ RECUPERADOR DE BACKUP Abre os backup (era app/ferramentas/laboratorio-projetos/js/96-recuperar.js)
js/98-96e-editar.js   ← Laboratório — 96e-editar.js: ✏️ EDITAR (04/12) O que faltava para CONS (era app/ferramentas/laboratorio-projetos/js/96e-editar.js)
js/98-96f-ponte-studio.js← Laboratório — 96f-ponte-studio.js (04/12-C) Deixa o 💬 AI Studio (aba  (era app/ferramentas/laboratorio-projetos/js/96f-ponte-studio.js)
js/98-96g-repo.js     ← Laboratório — 96g-repo.js (05/12): ☁️ o repositório do GitHub como ban (era app/ferramentas/laboratorio-projetos/js/96g-repo.js)
js/98-brincar.js      ← Laboratório — 97-brincar.js: 🧸 BRINCAR (o laboratório de brinquedo, p (era app/ferramentas/laboratorio-projetos/js/97-brincar.js)
js/98-combinar.js     ← Laboratório — 98-combinar.js: 🧬 COMBINAR — pegar pedaços de códigos d (era app/ferramentas/laboratorio-projetos/js/98-combinar.js)
js/98-98w-desembrulhar.js← Laboratório — 98w-desembrulhar.js: 📦 DESEMBRULHAR — tira de volta os  (era app/ferramentas/laboratorio-projetos/js/98w-desembrulhar.js)
js/98-98x-raiox.js    ← Laboratório — 98x-raiox.js: 🔍 RAIO-X DE APK e de .EXE (e de zip de pr (era app/ferramentas/laboratorio-projetos/js/98x-raiox.js)
js/98-98x2-raiox-mais.js← Laboratório — 98x2-raiox-mais.js: 🔍 RAIO-X, parte 2 (17/11) — tirar i (era app/ferramentas/laboratorio-projetos/js/98x2-raiox-mais.js)
js/98-98y-grupos.js   ← Laboratório — 98y-grupos.js: 🧩 GRUPOS — seus códigos HTML trabalhando (era app/ferramentas/laboratorio-projetos/js/98y-grupos.js)
js/98-98z-navegar.js  ← Laboratório — 98z-navegar.js: barrinha NO TOPO (ao lado da versão) com (era app/ferramentas/laboratorio-projetos/js/98z-navegar.js)
js/98-sk-repo.js      ← ☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12) Igual ao da Replit: (era app/ferramentas/laboratorio-projetos/js/sk-repo.js)
js/98-tema.js         ← 🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os  (era app/ferramentas/laboratorio-projetos/js/tema.js)
js/98-juntar.js       ← -*- coding: utf-8 -*- (era app/ferramentas/laboratorio-projetos/kits/juntar.py)
js/98-kit-replit.js   ← !/usr/bin/env node (era app/ferramentas/laboratorio-projetos/kits/kit-replit.cjs)
js/98-organizar.js    ← -*- coding: utf-8 -*- (era app/ferramentas/laboratorio-projetos/kits/organizar.py)
js/98-ferramentas.js  ← Caça-Bug — 40-ferramentas.js Abre cada ferramenta (Cirurgião, Projeto  (era app/ferramentas/laboratorio-projetos/kits/receita-montar/js/40-ferramentas.js)
js/98-montar.js       ← -*- coding: utf-8 -*- (era app/ferramentas/laboratorio-projetos/kits/receita-montar/montar.py)
js/98-servir.js       ← -*- coding: utf-8 -*- (era app/ferramentas/laboratorio-projetos/kits/servir.py)
js/98-voz-francisco.js← !/usr/bin/env python3 -*- coding: utf-8 -*- (era app/ferramentas/laboratorio-projetos/kits/voz-francisco.py)
js/98-base.js         ← Navegador SK — 00-base.js: peças comuns (era app/ferramentas/navegador-sk/js/00-base.js)
js/98-busca.js        ← Navegador SK — 10-busca.js: busca o site. No APK: direto (o Android nã (era app/ferramentas/navegador-sk/js/10-busca.js)
js/98-traducao.js     ← Navegador SK — 20-traducao.js: traduz para o português, de graça (trad (era app/ferramentas/navegador-sk/js/20-traducao.js)
js/98-leitura.js      ← Navegador SK — 30-leitura.js: tira só o texto principal da página (mod (era app/ferramentas/navegador-sk/js/30-leitura.js)
js/98-pagina.js       ← Navegador SK — 40-pagina.js: mostra o site aqui dentro (🌐 Página) ou  (era app/ferramentas/navegador-sk/js/40-pagina.js)
js/98-guardar.js      ← Navegador SK — 50-guardar.js: favoritos, histórico, páginas guardadas  (era app/ferramentas/navegador-sk/js/50-guardar.js)
js/98-inicio.js       ← Navegador SK — 90-inicio.js: liga os botões e reabre a última página ( (era app/ferramentas/navegador-sk/js/90-inicio.js)
js/98-faxina.js       ← 🧹 Faxina do computador — SK Jurídico para PC (27/11-X) Tudo em Node,  (era electron/faxina.cjs)
js/98-ponte.js        ← Ponte de arquivos do Mini SK — no PC, o próprio programa liga (no celu (era electron/ponte.cjs)
js/98-terminal.js     ← Terminal do computador para o Mini SK — fala o mesmo "idioma" do ttyd  (era electron/terminal.cjs)
js/98-saude.js        ← 🩺 Saúde do computador — para o Mini SK para PC. Mostra, em português  (era electron/saude.cjs)
js/98-voz.js          ← 🗣 voz.cjs — a voz Francisco GRÁTIS, já DENTRO do programa do PC (não  (era electron/voz.cjs)
js/98-preload-nav.js  ← 🌐 o Navegador do Mini SK só pode pedir uma coisa ao programa: abrir a (era electron/preload-nav.cjs)
js/98-preload.js      ← Conta para o Mini SK que ele está no PC (terminal e ponte já ligados p (era electron/preload.cjs)
js/98-raiox-projetos.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cacabug/ferramentas/raiox-projetos.js)
js/98-dividir-juntar.js← Mesa: Divisor-22.html + Juntador-2.html (era app/ferramentas/ai-studio/ferramentas/dividir-juntar.html)
js/98-gerenciador-chaves.js← Gerenciador de Chaves — 🔑 Gerenciador de Chaves 27/11 (era app/ferramentas/ai-studio/ferramentas/gerenciador-chaves.html)
js/98-imagem.js       ← Mesa: Medidor-de-Imagem.html + Preparador-pprinfs.html + Conversor-1.h (era app/ferramentas/ai-studio/ferramentas/imagem.html)
js/98-leitor-backup.js← 📂 Leitor Universal de Arquivos — Leitor Universal de Arquivos (era app/ferramentas/ai-studio/ferramentas/leitor-backup.html)
js/98-markdown.js     ← Visualizador de Markdown — Visualizador de Markdown (era app/ferramentas/ai-studio/ferramentas/markdown.html)
js/98-ai-studio.js    ← AI Studio PC — Título (era app/ferramentas/ai-studio/index.html)
js/98-banco-neon.js   ← Banco de Dados (Neon) — 🗄 Banco de Dados (Neon) v27/11 (era app/ferramentas/banco-neon.html)
js/98-cacabug.js      ← Caça-Bug (era app/ferramentas/cacabug/index.html)
js/98-colecionador.js ← Colecionador de Comandos (era app/ferramentas/colecionador.html)
js/98-comparador.js   ← Comparador de Versões — ⚖️ Comparador de Versões (era app/ferramentas/comparador.html)
js/98-desmontador-backup.js← Restaurador Universal — ♻️ Restaurador Universal v21/11-A (era app/ferramentas/desmontador-backup.html)
js/98-desmontador-codigo.js← Laboratório: mudar e desmontar — 🧪 Laboratório: mudar e desmontar (era app/ferramentas/desmontador-codigo.html)
js/98-estudio-historias.js← Estúdio de Histórias (era app/ferramentas/estudio-historias/index.html)
js/98-faxina-projetos.js← Faxina de Projetos — 🧹 Faxina de Projetos (era app/ferramentas/faxina-projetos.html)
js/98-arrumador.js    ← Arrumador de Backups — 🗃 Arrumador de Backups (era app/ferramentas/laboratorio-projetos/ferramentas/arrumador.html)
js/98-colador.js      ← Colador de Links — 🔗 Colador de Links (era app/ferramentas/laboratorio-projetos/ferramentas/colador.html)
js/98-dissecador.js   ← 🔬 Dissecador de Código — 🔬 Dissecador de Código (era app/ferramentas/laboratorio-projetos/ferramentas/dissecador.html)
js/98-dividir-juntar.js← ✂️ Dividir e Juntar — ✂️ Dividir e 🧩 Juntar (era app/ferramentas/laboratorio-projetos/ferramentas/dividir-juntar.html)
js/98-faxina.js       ← 🧹 Faxina de Repetidos — 🧹 Faxina de Repetidos (era app/ferramentas/laboratorio-projetos/ferramentas/faxina.html)
js/98-iara-suite.js   ← Iara Suite — Code Editor · APK Builder · Site Extractor — Olá, Mundo! (era app/ferramentas/laboratorio-projetos/ferramentas/iara-suite.html)
js/98-juntador.js     ← Juntador de Arquivos — 🧩 Juntador de Arquivos (era app/ferramentas/laboratorio-projetos/ferramentas/juntador.html)
js/98-laboratorio2.js ← 🔬 Laboratório 2 — 🔬 Laboratório 2 (era app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/index.html)
js/98-mapeador.js     ← 🗺 Mapeador de Projeto (era app/ferramentas/laboratorio-projetos/ferramentas/mapeador.html)
js/98-meu-projeto.js  ← 🚀 Meu Projeto — 🚀 Meu Projeto (era app/ferramentas/laboratorio-projetos/ferramentas/meu-projeto.html)
js/98-montador.js     ← Montador Universal — 🧩 Montador Universal (era app/ferramentas/laboratorio-projetos/ferramentas/montador.html)
js/98-numerador.js    ← Numerador de Códigos — 🔢 Numerador de Códigos (era app/ferramentas/laboratorio-projetos/ferramentas/numerador.html)
js/98-picotador.js    ← Picotador de Memória e Backup — ✂️ Picotador de Memória e Backup (era app/ferramentas/laboratorio-projetos/ferramentas/picotador.html)
js/98-preparador.js   ← Preparador Universal — 🧰 Preparador Universal (era app/ferramentas/laboratorio-projetos/ferramentas/preparador.html)
js/98-projeto-lab.js  ← Projeto Lab (era app/ferramentas/laboratorio-projetos/ferramentas/projeto-lab.html)
js/98-replicador.js   ← Replicador de Projeto (era app/ferramentas/laboratorio-projetos/ferramentas/replicador.html)
js/98-laboratorio-projetos.js← Laboratório — 🔬 Laboratório (era app/ferramentas/laboratorio-projetos/index.html)
js/98-laboratorio.js  ← Laboratório HTML — Advocacia Previdenciária (era app/ferramentas/laboratorio.html)
js/98-navegador-sk.js ← Navegador SK (era app/ferramentas/navegador-sk/index.html)
js/98-organizador-codigos.js← Organizador de Códigos — 🗂 Organizador de Códigos (era app/ferramentas/organizador-codigos.html)
js/98-raio-x-zip.js   ← Raio-X de ZIP — 🩻 Raio-X de ZIP (era app/ferramentas/raio-x-zip.html)
js/98-app.js          ← Laboratório SK — 🔬 Laboratório SK (era app/index.html)
js/98-navegador.js    ← 🌐 Navegador — Mini SK (era electron/navegador.html)
js/98-inicio.js       ← laboratorio-sk-pc (5) — laboratorio-sk-pc (5) (era index.html)
js/99-app.js          ← o último: monta a tela com o que embarcou
```

## 3. As partes, uma por uma

| # | Era | Vira | Tipo | O que faz | Usa |
|---|---|---|---|---|---|
| 1 | `app/ferramentas/ai-studio/js/economico.js` | `js/10-economico.js` | logica | 💰 Modo econômico — AI Studio (04/12) O que mais gastava crédito: mandar até 32 mil tokens | — |
| 2 | `app/ferramentas/ai-studio/js/editor-projeto.js` | `js/15-editor-projeto.js` | logica | 💻 Editor ↔ Projeto ↔ Terminal — AI Studio (04/12) O 💻 Editor agora trabalha com PROJETO, | — |
| 3 | `app/ferramentas/ai-studio/js/pacotes.js` | `js/20-pacotes.js` | logica | AI Studio — pacotes.js (05/12) 📚 PACOTES DE INSTRUÇÃO que você LIGA quando quer (desligad | — |
| 4 | `app/ferramentas/ai-studio/js/pc-acoes.js` | `js/25-pc-acoes.js` | logica | AI Studio — pc-acoes.js (01/12) ⚡ AÇÕES NO TERMINAL, num toque — o "terminal completo" do  | — |
| 5 | `app/ferramentas/ai-studio/js/pc-extras.js` | `js/30-pc-extras.js` | logica | $id, esc, lerPref, gravarPref | — |
| 6 | `app/ferramentas/ai-studio/js/ponte-pai.js` | `js/35-ponte-pai.js` | logica | 🔗 Ponte com quem abriu o AI Studio (Caça-Bug, jurídico…) — 04/12 Fala a mesma "língua" do | — |
| 7 | `app/ferramentas/ai-studio/js/repo-ais.js` | `js/40-repo-ais.js` | logica | AI Studio — repo-ais.js (05/12): ☁️ o repositório do GitHub como banco (SK_REPO). ⬆ manda  | — |
| 8 | `app/ferramentas/ai-studio/js/rodar-projeto.js` | `js/45-rodar-projeto.js` | logica | ▶ Rodar meu projeto · 🧩 Juntar num HTML — AI Studio (04/12) Um lugar só para jogar o códi | — |
| 9 | `app/ferramentas/ai-studio/js/saldo-comum.js` | `js/50-saldo-comum.js` | logica | 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você coloca QUANTO DE CRÉDIT | — |
| 10 | `app/ferramentas/ai-studio/js/sk-repo.js` | `js/55-sk-repo.js` | logica | ☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12) Igual ao da Replit: você põe o token do | — |
| 11 | `app/ferramentas/ai-studio/js/voz-ais.js` | `js/60-voz-ais.js` | logica | AI Studio — voz-ais.js (05/12): liga o 🎙 Conversar por voz (SK_VOZ) neste chat. Usa a IA  | — |
| 12 | `app/ferramentas/ai-studio/js/voz-conversa.js` | `js/65-voz-conversa.js` | logica | 🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/12) Igual ao do juríd | — |
| 13 | `app/ferramentas/ai-studio/js/zip-indice.js` | `js/70-zip-indice.js` | logica | 📑 Índice do zip — AI Studio (04/12) Antes de mandar um projeto .zip para a IA, mostra a l | — |
| 14 | `app/ferramentas/ai-studio/kits/juntar.py` | `js/75-juntar.js` | logica | -*- coding: utf-8 -*- | x.css, x.js |
| 15 | `app/ferramentas/ai-studio/kits/organizar.py` | `js/80-organizar.js` | logica | -*- coding: utf-8 -*- | — |
| 16 | `app/ferramentas/ai-studio/kits/servir.py` | `js/85-servir.js` | logica | -*- coding: utf-8 -*- | — |
| 17 | `app/ferramentas/ai-studio/kits/voz-francisco.py` | `js/90-voz-francisco.js` | logica | !/usr/bin/env python3 -*- coding: utf-8 -*- | — |
| 18 | `app/ferramentas/ai-studio/lib/segredos.js` | `js/91-segredos.js` | logica | 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA ne | — |
| 19 | `app/ferramentas/cacabug/ferramentas/analisador-corretor.js` | `js/92-analisador-corretor.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 1 (2).h | — |
| 20 | `app/ferramentas/cacabug/ferramentas/analisador-projeto.js` | `js/93-analisador-projeto.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Analisa | — |
| 21 | `app/ferramentas/cacabug/ferramentas/analisador-universal.js` | `js/94-analisador-universal.js` | logica | Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o origina | — |
| 22 | `app/ferramentas/cacabug/ferramentas/caca-sql.js` | `js/95-caca-sql.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: caca-sq | — |
| 23 | `app/ferramentas/cacabug/ferramentas/catalogador.js` | `js/96-catalogador.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Catalog | — |
| 24 | `app/ferramentas/cacabug/ferramentas/cirurgiao-juridico.js` | `js/97-cirurgiao-juridico.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 8 (2).h | — |
| 25 | `app/ferramentas/cacabug/ferramentas/cirurgiao.js` | `js/98-cirurgiao.js` | logica | Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o origina | — |
| 26 | `app/ferramentas/cacabug/ferramentas/comparador-versoes.js` | `js/98-comparador-versoes.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 5.html | — |
| 27 | `app/ferramentas/cacabug/ferramentas/corretor-auto.js` | `js/98-corretor-auto.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Correto | — |
| 28 | `app/ferramentas/cacabug/ferramentas/dependencias.js` | `js/98-dependencias.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 3 (2).h | — |
| 29 | `app/ferramentas/cacabug/ferramentas/desembrulhar.js` | `js/98-desembrulhar.js` | logica | Ferramenta do Caça-Bug — vinda do Laboratório (16/11) | — |
| 30 | `app/ferramentas/cacabug/ferramentas/dissecador.js` | `js/98-dissecador.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: disseca | — |
| 31 | `app/ferramentas/cacabug/ferramentas/dividir-juntar.js` | `js/98-dividir-juntar.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: dividir | — |
| 32 | `app/ferramentas/cacabug/ferramentas/gerador-eas.js` | `js/98-gerador-eas.js` | logica | Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o origina | — |
| 33 | `app/ferramentas/cacabug/ferramentas/leitor.js` | `js/98-leitor.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: leitor- | — |
| 34 | `app/ferramentas/cacabug/ferramentas/mapeador.js` | `js/98-mapeador.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: mapeado | — |
| 35 | `app/ferramentas/cacabug/ferramentas/montar.py` | `js/98-montar.js` | logica | Monta ferramentas/*.js do Caça-Bug a partir dos HTML originais (sem mexer neles). Uso: pyt | — |
| 36 | `app/ferramentas/cacabug/ferramentas/oficina-v4.js` | `js/98-oficina-v4.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: SK v4.h | — |
| 37 | `app/ferramentas/cacabug/ferramentas/playground.js` | `js/98-playground.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Playgro | — |
| 38 | `app/ferramentas/cacabug/ferramentas/preparador.js` | `js/98-preparador.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: prepara | package.json |
| 39 | `app/ferramentas/cacabug/ferramentas/procurar.js` | `js/98-procurar.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: procura | — |
| 40 | `app/ferramentas/cacabug/ferramentas/projeto-lab.js` | `js/98-projeto-lab.js` | logica | Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o origina | — |
| 41 | `app/ferramentas/cacabug/ferramentas/pwa.js` | `js/98-pwa.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Pwa 2 ( | — |
| 42 | `app/ferramentas/cacabug/ferramentas/raiox-pacotes.js` | `js/98-raiox-pacotes.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 9.html | — |
| 43 | `app/ferramentas/cacabug/ferramentas/raiox-zip.js` | `js/98-raiox-zip.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: raio-x- | — |
| 44 | `app/ferramentas/cacabug/ferramentas/raiox.js` | `js/98-raiox.js` | logica | Ferramenta do Caça-Bug — vinda do Laboratório (16/11) | — |
| 45 | `app/ferramentas/cacabug/ferramentas/scanner-pro.js` | `js/98-scanner-pro.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 7.html | — |
| 46 | `app/ferramentas/cacabug/ferramentas/triagem.js` | `js/98-triagem.js` | logica | Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o origina | — |
| 47 | `app/ferramentas/cacabug/js/00-core.js` | css/app.css | logica | Caça-Bug — 00-core.js (a mesma base do Mini SK, com banco próprio) Base de tudo: atalhos,  | — |
| 48 | `app/ferramentas/cacabug/js/20-zip.js` | `js/98-zip.js` | logica | Caça-Bug — 20-zip.js (o mesmo do Mini SK) Lê e cria arquivos .zip SEM biblioteca externa ( | — |
| 49 | `app/ferramentas/cacabug/js/30-projeto.js` | `js/98-projeto.js` | logica | Caça-Bug — 30-projeto.js Projetos: importar (.zip, arquivos soltos ou pasta), guardar no a | — |
| 50 | `app/ferramentas/cacabug/js/40-ferramentas.js` | `js/98-ferramentas.js` | logica | Caça-Bug — 40-ferramentas.js Abre cada ferramenta (Cirurgião, Projeto Lab, Triagem, Perito | — |
| 51 | `app/ferramentas/cacabug/js/45-organizar.js` | `js/98-organizar.js` | logica | Caça-Bug — 45-organizar.js Aba 🗂️ Organizar: pega o projeto em uso (aquela pasta "embolad | — |
| 52 | `app/ferramentas/cacabug/js/46-limpo.js` | `js/98-limpo.js` | logica | Caça-Bug 1.4 — 46-limpo.js · 🧼 ZIP LIMPO (16/11) Projeto baixado da Replit vem com tudo:  | — |
| 53 | `app/ferramentas/cacabug/js/47-abrir-github.js` | `js/98-abrir-github.js` | logica | Caça-Bug 2.0 — 47-abrir-github.js (03/12) ▶ ABRIR O APP: roda um projeto guardado (HTML, c | — |
| 54 | `app/ferramentas/cacabug/js/50-relatorios.js` | `js/98-relatorios.js` | logica | Caça-Bug — 50-relatorios.js 📋 Relatórios guardados: cada análise fica salva no aparelho,  | — |
| 55 | `app/ferramentas/cacabug/js/60-comparar.js` | `js/98-comparar.js` | logica | Caça-Bug — 60-comparar.js ⚖️ Comparar versões: escolha 2 ou mais projetos guardados e veja | — |
| 56 | `app/ferramentas/cacabug/js/70-ia.js` | `js/98-ia.js` | logica | Caça-Bug — 70-ia.js · 🤖 IA O MEU CHAT aqui dentro: as suas chaves (Gemini, Groq, OpenRout | — |
| 57 | `app/ferramentas/cacabug/js/80-terminal.js` | `js/98-terminal.js` | logica | Caça-Bug 1.4 — 80-terminal.js · 💻 TERMINAL DE VERDADE (16/11) O mesmo terminal do Laborat | — |
| 58 | `app/ferramentas/cacabug/js/99-app.js` | css/app.css | logica | Caça-Bug — 99-app.js Liga tudo: abas de baixo, tela de Projetos e tela de Diagnóstico | — |
| 59 | `app/ferramentas/cacabug/js/janela-pc.js` | `js/98-janela-pc.js` | logica | 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a janela ir de 📱 cara d | — |
| 60 | `app/ferramentas/cacabug/js/lib/expo-core.js` | `js/98-expo-core.js` | logica | expo-core.js — ☁️ Consertar um projeto EXPO para gerar APK pelo EAS Usado pelo Caça-Bug (D | app.json |
| 61 | `app/ferramentas/cacabug/js/lib/organizar-core.js` | `js/98-organizar-core.js` | logica | base, dir, ext, norm | — |
| 62 | `app/ferramentas/cacabug/js/lib/plano-core.js` | `js/98-plano-core.js` | logica | ext, uniq, normRota, arvore | — |
| 63 | `app/ferramentas/cacabug/js/tema.js` | `js/98-tema.js` | logica | 🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os apps do Maikon. Escu | — |
| 64 | `app/ferramentas/estudio-historias/js/00-base.js` | `js/98-base.js` | logica | Estúdio de Histórias — 00-base.js: peças comuns (banco no aparelho, avisos, abas) | — |
| 65 | `app/ferramentas/estudio-historias/js/10-ia.js` | `js/98-ia.js` | logica | Estúdio de Histórias — 10-ia.js: chama a IA (Gemini, Groq, OpenRouter ou compatível) | — |
| 66 | `app/ferramentas/estudio-historias/js/20-caso.js` | `js/98-caso.js` | logica | Estúdio de Histórias — 20-caso.js: contar o caso (falando ou escrevendo) e pedir o roteiro | — |
| 67 | `app/ferramentas/estudio-historias/js/30-roteiro.js` | `js/98-roteiro.js` | logica | Estúdio de Histórias — 30-roteiro.js: ver e mudar as cenas do roteiro | — |
| 68 | `app/ferramentas/estudio-historias/js/40-voz.js` | `js/98-voz.js` | logica | Estúdio de Histórias — 40-voz.js: quem narra cada cena. 🎙️ a sua voz (gravada no teleprom | — |
| 69 | `app/ferramentas/estudio-historias/js/42-som.js` | `js/98-som.js` | logica | Estúdio de Histórias — 42-som.js: deixar a voz gravada limpa e "de locutor" (tudo no apare | — |
| 70 | `app/ferramentas/estudio-historias/js/44-voz-ia.js` | `js/98-voz-ia.js` | logica | Estúdio de Histórias — 44-voz-ia.js: outras vozes para narrar. 🤖 Voz da IA do Google (Gem | — |
| 71 | `app/ferramentas/estudio-historias/js/46-musica.js` | `js/98-musica.js` | logica | Estúdio de Histórias — 46-musica.js: música de fundo criada pelo próprio app, conforme o c | — |
| 72 | `app/ferramentas/estudio-historias/js/47-voz-clonada.js` | `js/98-voz-clonada.js` | logica | Estúdio de Histórias — 47-voz-clonada.js: 🧬 a SUA voz falando qualquer texto (no PC, com  | — |
| 73 | `app/ferramentas/estudio-historias/js/50-imagens.js` | `js/98-imagens.js` | logica | Estúdio de Histórias — 50-imagens.js: uma imagem para cada cena (criada com IA ou escolhid | — |
| 74 | `app/ferramentas/estudio-historias/js/52-imagens-ia.js` | `js/98-imagens-ia.js` | logica | Estúdio de Histórias — 52-imagens-ia.js: criar imagens com IA, adaptadas ao caso de cada c | — |
| 75 | `app/ferramentas/estudio-historias/js/60-video.js` | `js/98-video.js` | logica | Estúdio de Histórias — 60-video.js: junta voz + imagens + legenda e grava o vídeo (no próp | — |
| 76 | `app/ferramentas/estudio-historias/js/70-config.js` | `js/98-config.js` | logica | Estúdio de Histórias — 70-config.js: chave da IA e projeto | — |
| 77 | `app/ferramentas/estudio-historias/js/75-arrumar.js` | `js/98-arrumar.js` | logica | Estúdio de Histórias — 75-arrumar.js: 🧰 Arrumar tudo / 🧹 Faxina. PC (programa do Estúdio | — |
| 78 | `app/ferramentas/estudio-historias/js/90-inicio.js` | `js/98-inicio.js` | logica | Estúdio de Histórias — 90-inicio.js: abre o último projeto e liga as abas | — |
| 79 | `app/ferramentas/estudio-historias/voz-clonada.py` | `js/98-voz-clonada.js` | logica | -*- coding: utf-8 -*- | — |
| 80 | `app/ferramentas/estudio-historias/voz-francisco.py` | `js/98-voz-francisco.js` | logica | !/usr/bin/env python3 -*- coding: utf-8 -*- | — |
| 81 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/00-casca.js` | `js/98-casca.js` | logica | js/00-casca.js | — |
| 82 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/02-importar.js` | `js/98-importar.js` | logica | js/02-importar.js | — |
| 83 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/03-dependencias.js` | `js/98-dependencias.js` | logica | js/03-dependencias.js | ${url} |
| 84 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/04-analisar.js` | `js/98-analisar.js` | logica | js/04-analisar.js | — |
| 85 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/05-plano.js` | `js/98-plano.js` | logica | js/05-plano.js | — |
| 86 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/05a-markdown.js` | `js/98-05a-markdown.js` | logica | js/05a-markdown.js | — |
| 87 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/06-scripts.js` | `js/98-scripts.js` | logica | js/06-scripts.js | — |
| 88 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/06b-scripts-fim.js` | `js/98-06b-scripts-fim.js` | logica | js/06b-scripts-fim.js | — |
| 89 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/07-terminal.js` | `js/98-terminal.js` | logica | js/07-terminal.js | — |
| 90 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/07a-busca-npm.js` | `js/98-07a-busca-npm.js` | logica | js/07a-busca-npm.js | — |
| 91 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/08-exportar.js` | `js/98-exportar.js` | logica | js/08-exportar.js | — |
| 92 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/09-integracao.js` | `js/98-integracao.js` | logica | js/09-integracao.js | — |
| 93 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/10-celular.js` | `js/98-celular.js` | logica | js/10-celular.js | — |
| 94 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/11-lab-base.js` | `js/98-lab-base.js` | logica | js/11-lab-base.js | — |
| 95 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/12-lab-mapa.js` | `js/98-lab-mapa.js` | logica | js/12-lab-mapa.js | — |
| 96 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/13-lab-previa.js` | `js/98-lab-previa.js` | logica | js/13-lab-previa.js | — |
| 97 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/14-lab-pesquisa.js` | `js/98-lab-pesquisa.js` | logica | js/14-lab-pesquisa.js | — |
| 98 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/15-lab-comparar.js` | `js/98-lab-comparar.js` | logica | js/15-lab-comparar.js | — |
| 99 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/15a-tar.js` | `js/98-15a-tar.js` | logica | js/15a-tar.js | — |
| 100 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/16-lab-ferramentas.js` | `js/98-lab-ferramentas.js` | logica | js/16-lab-ferramentas.js | — |
| 101 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/17-lab-termux.js` | `js/98-lab-termux.js` | logica | LABORATÓRIO 2 — 17-lab-termux.js · 💻 TERMINAL DE VERDADE (16/11) Trocado pelo terminal AT | — |
| 102 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/18-lab-desmontar.js` | `js/98-lab-desmontar.js` | logica | js/18-lab-desmontar.js | — |
| 103 | `app/ferramentas/laboratorio-projetos/js/00-base.js` | `js/98-base.js` | logica | Laboratório — 00-base.js: peças comuns (LB) | — |
| 104 | `app/ferramentas/laboratorio-projetos/js/10-banco.js` | `js/98-banco.js` | logica | Laboratório — 10-banco.js: os projetos guardados no aparelho (IndexedDB), cada um SEPARADO | — |
| 105 | `app/ferramentas/laboratorio-projetos/js/20-importar.js` | `js/98-importar.js` | logica | Laboratório — 20-importar.js: traz um projeto (.zip, .tar.gz, pasta, um HTML só, vários ar | — |
| 106 | `app/ferramentas/laboratorio-projetos/js/30-analise.js` | `js/98-analise.js` | logica | Laboratório — 30-analise.js: lê o projeto INTEIRO (vários arquivos ou um HTML só) e descob | — |
| 107 | `app/ferramentas/laboratorio-projetos/js/40-plano.js` | `js/98-plano.js` | logica | Laboratório — 40-plano.js: o PLANO MACRO do projeto, em .md (para ler aqui e para levar pa | — |
| 108 | `app/ferramentas/laboratorio-projetos/js/50-comparar.js` | `js/98-comparar.js` | logica | Laboratório — 50-comparar.js: ⚖️ A (o que funciona) × B (o que não funciona), lado a lado. | — |
| 109 | `app/ferramentas/laboratorio-projetos/js/60-ferramentas.js` | `js/98-ferramentas.js` | logica | Laboratório — 60-ferramentas.js: 🧰 AS SUAS FERRAMENTAS NUM LUGAR SÓ. Cada ferramenta é um | — |
| 110 | `app/ferramentas/laboratorio-projetos/js/70-ia.js` | `js/98-ia.js` | logica | Laboratório — 70-ia.js: 🤖 IA — o MEU CHAT aqui dentro (chat livre, do jeito da última ver | — |
| 111 | `app/ferramentas/laboratorio-projetos/js/75-memoria.js` | `js/98-memoria.js` | logica | Laboratório — 75-memoria.js: 📒 MEMÓRIA — o caderno de cada projeto (e um caderno geral).  | — |
| 112 | `app/ferramentas/laboratorio-projetos/js/80-terminal.js` | `js/98-terminal.js` | logica | Laboratório — 80-terminal.js: 💻 TERMINAL DE VERDADE — com a MESMA lógica do Mini SK (a qu | — |
| 113 | `app/ferramentas/laboratorio-projetos/js/90-lab-ponte.js` | `js/98-lab-ponte.js` | logica | Laboratório — 90-lab-ponte.js: a "tomada" que deixa as ferramentas do Laboratório ANTIGO ( | — |
| 114 | `app/ferramentas/laboratorio-projetos/js/91-lab-base.js` | `js/98-lab-base.js` | logica | 91-lab-base.js (veio do Laboratório antigo) — o que ele entende como "um arquivo chama o o | — |
| 115 | `app/ferramentas/laboratorio-projetos/js/92-lab-mapa.js` | `js/98-lab-mapa.js` | logica | js/12-lab-mapa.js | — |
| 116 | `app/ferramentas/laboratorio-projetos/js/93-lab-previa.js` | `js/98-lab-previa.js` | logica | js/13-lab-previa.js | — |
| 117 | `app/ferramentas/laboratorio-projetos/js/94-lab-desmontar.js` | `js/98-lab-desmontar.js` | logica | js/18-lab-desmontar.js | — |
| 118 | `app/ferramentas/laboratorio-projetos/js/95-fatiador.js` | `js/98-fatiador.js` | logica | Laboratório — 95-fatiador.js: ✂️ FATIADOR INTELIGENTE Pega um arquivo grande (HTML, JS, TS | — |
| 119 | `app/ferramentas/laboratorio-projetos/js/96-recuperar.js` | `js/98-recuperar.js` | logica | Laboratório — 96-recuperar.js: ♻️ RECUPERADOR DE BACKUP Abre os backups .json dos seus app | — |
| 120 | `app/ferramentas/laboratorio-projetos/js/96e-editar.js` | `js/98-96e-editar.js` | logica | Laboratório — 96e-editar.js: ✏️ EDITAR (04/12) O que faltava para CONSERTAR sozinho: abrir | — |
| 121 | `app/ferramentas/laboratorio-projetos/js/96f-ponte-studio.js` | `js/98-96f-ponte-studio.js` | logica | Laboratório — 96f-ponte-studio.js (04/12-C) Deixa o 💬 AI Studio (aba 🤖 IA) pegar o PROJE | — |
| 122 | `app/ferramentas/laboratorio-projetos/js/96g-repo.js` | `js/98-96g-repo.js` | logica | Laboratório — 96g-repo.js (05/12): ☁️ o repositório do GitHub como banco (SK_REPO). ⬆ mand | — |
| 123 | `app/ferramentas/laboratorio-projetos/js/97-brincar.js` | `js/98-brincar.js` | logica | Laboratório — 97-brincar.js: 🧸 BRINCAR (o laboratório de brinquedo, para APRENDER) 📥 Cai | — |
| 124 | `app/ferramentas/laboratorio-projetos/js/98-combinar.js` | `js/98-combinar.js` | logica | Laboratório — 98-combinar.js: 🧬 COMBINAR — pegar pedaços de códigos diferentes e montar u | estilos.css, pecas.js |
| 125 | `app/ferramentas/laboratorio-projetos/js/98w-desembrulhar.js` | `js/98-98w-desembrulhar.js` | logica | Laboratório — 98w-desembrulhar.js: 📦 DESEMBRULHAR — tira de volta os códigos HTML que um  | — |
| 126 | `app/ferramentas/laboratorio-projetos/js/98x-raiox.js` | `js/98-98x-raiox.js` | logica | Laboratório — 98x-raiox.js: 🔍 RAIO-X DE APK e de .EXE (e de zip de projeto) Abre um .apk  | — |
| 127 | `app/ferramentas/laboratorio-projetos/js/98x2-raiox-mais.js` | `js/98-98x2-raiox-mais.js` | logica | Laboratório — 98x2-raiox-mais.js: 🔍 RAIO-X, parte 2 (17/11) — tirar informação de BUILD e | — |
| 128 | `app/ferramentas/laboratorio-projetos/js/98y-grupos.js` | `js/98-98y-grupos.js` | logica | Laboratório — 98y-grupos.js: 🧩 GRUPOS — seus códigos HTML trabalhando JUNTOS (a ideia do  | — |
| 129 | `app/ferramentas/laboratorio-projetos/js/98z-navegar.js` | `js/98-98z-navegar.js` | logica | Laboratório — 98z-navegar.js: barrinha NO TOPO (ao lado da versão) com ⬅ voltar · ➡ avança | — |
| 130 | `app/ferramentas/laboratorio-projetos/js/99-app.js` | css/app.css | logica | Laboratório — 99-app.js: liga as telas. O projeto escolhido lá em cima vale para TODAS as  | — |
| 131 | `app/ferramentas/laboratorio-projetos/js/sk-repo.js` | `js/98-sk-repo.js` | logica | ☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12) Igual ao da Replit: você põe o token do | — |
| 132 | `app/ferramentas/laboratorio-projetos/js/tema.js` | `js/98-tema.js` | logica | 🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os apps do Maikon. Escu | — |
| 133 | `app/ferramentas/laboratorio-projetos/kits/juntar.py` | `js/98-juntar.js` | logica | -*- coding: utf-8 -*- | x.css, x.js |
| 134 | `app/ferramentas/laboratorio-projetos/kits/kit-replit.cjs` | `js/98-kit-replit.js` | logica | !/usr/bin/env node | — |
| 135 | `app/ferramentas/laboratorio-projetos/kits/organizar.py` | `js/98-organizar.js` | logica | -*- coding: utf-8 -*- | — |
| 136 | `app/ferramentas/laboratorio-projetos/kits/receita-montar/js/40-ferramentas.js` | `js/98-ferramentas.js` | logica | Caça-Bug — 40-ferramentas.js Abre cada ferramenta (Cirurgião, Projeto Lab, Triagem, Perito | — |
| 137 | `app/ferramentas/laboratorio-projetos/kits/receita-montar/montar.py` | `js/98-montar.js` | logica | -*- coding: utf-8 -*- | — |
| 138 | `app/ferramentas/laboratorio-projetos/kits/servir.py` | `js/98-servir.js` | logica | -*- coding: utf-8 -*- | — |
| 139 | `app/ferramentas/laboratorio-projetos/kits/voz-francisco.py` | `js/98-voz-francisco.js` | logica | !/usr/bin/env python3 -*- coding: utf-8 -*- | — |
| 140 | `app/ferramentas/navegador-sk/js/00-base.js` | `js/98-base.js` | logica | Navegador SK — 00-base.js: peças comuns | — |
| 141 | `app/ferramentas/navegador-sk/js/10-busca.js` | `js/98-busca.js` | logica | Navegador SK — 10-busca.js: busca o site. No APK: direto (o Android não tem o bloqueio do  | — |
| 142 | `app/ferramentas/navegador-sk/js/20-traducao.js` | `js/98-traducao.js` | logica | Navegador SK — 20-traducao.js: traduz para o português, de graça (tradutor do Google), man | — |
| 143 | `app/ferramentas/navegador-sk/js/30-leitura.js` | `js/98-leitura.js` | logica | Navegador SK — 30-leitura.js: tira só o texto principal da página (modo leitura) | — |
| 144 | `app/ferramentas/navegador-sk/js/40-pagina.js` | `js/98-pagina.js` | logica | Navegador SK — 40-pagina.js: mostra o site aqui dentro (🌐 Página) ou só o texto (📖 Leitu | — |
| 145 | `app/ferramentas/navegador-sk/js/50-guardar.js` | `js/98-guardar.js` | logica | Navegador SK — 50-guardar.js: favoritos, histórico, páginas guardadas e o menu ⋮ | — |
| 146 | `app/ferramentas/navegador-sk/js/90-inicio.js` | `js/98-inicio.js` | logica | Navegador SK — 90-inicio.js: liga os botões e reabre a última página (sem sumir nada) | — |
| 147 | `electron/faxina.cjs` | `js/98-faxina.js` | logica | 🧹 Faxina do computador — SK Jurídico para PC (27/11-X) Tudo em Node, dentro do programa ( | — |
| 148 | `electron/ponte.cjs` | `js/98-ponte.js` | logica | Ponte de arquivos do Mini SK — no PC, o próprio programa liga (no celular, roda no Termux) | — |
| 149 | `electron/terminal.cjs` | `js/98-terminal.js` | logica | Terminal do computador para o Mini SK — fala o mesmo "idioma" do ttyd (o do Termux), então | — |
| 150 | `electron/saude.cjs` | `js/98-saude.js` | logica | 🩺 Saúde do computador — para o Mini SK para PC. Mostra, em português simples: espaço nos  | — |
| 151 | `electron/voz.cjs` | `js/98-voz.js` | logica | 🗣 voz.cjs — a voz Francisco GRÁTIS, já DENTRO do programa do PC (não precisa de Python).  | — |
| 152 | `electron/main.cjs` | css/app.css | logica | Mini SK para PC — abre o Mini SK numa janela própria e liga, por dentro: - o 💻 Terminal d | ponte.cjs, terminal.cjs, faxina.cjs, saude.cjs |
| 153 | `electron/preload-nav.cjs` | `js/98-preload-nav.js` | logica | 🌐 o Navegador do Mini SK só pode pedir uma coisa ao programa: abrir a página no navegador | — |
| 154 | `electron/preload.cjs` | `js/98-preload.js` | logica | Conta para o Mini SK que ele está no PC (terminal e ponte já ligados pelo programa) | — |
| 155 | `app/ferramentas/cacabug/ferramentas/raiox-projetos.js` | `js/98-raiox-projetos.js` | servidor | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Raio-X  | importar, toolbar, chat |
| 156 | `app/ferramentas/ai-studio/ferramentas/dividir-juntar.html` | `js/98-dividir-juntar.js` | tela | Mesa: Divisor-22.html + Juntador-2.html | — |
| 157 | `app/ferramentas/ai-studio/ferramentas/gerenciador-chaves.html` | `js/98-gerenciador-chaves.js` | tela | Gerenciador de Chaves — 🔑 Gerenciador de Chaves 27/11 | — |
| 158 | `app/ferramentas/ai-studio/ferramentas/imagem.html` | `js/98-imagem.js` | tela | Mesa: Medidor-de-Imagem.html + Preparador-pprinfs.html + Conversor-1.html | — |
| 159 | `app/ferramentas/ai-studio/ferramentas/leitor-backup.html` | `js/98-leitor-backup.js` | tela | 📂 Leitor Universal de Arquivos — Leitor Universal de Arquivos | — |
| 160 | `app/ferramentas/ai-studio/ferramentas/markdown.html` | `js/98-markdown.js` | tela | Visualizador de Markdown — Visualizador de Markdown | — |
| 161 | `app/ferramentas/ai-studio/index.html` | `js/98-ai-studio.js` | tela | AI Studio PC — Título | jszip.min.js, segredos.js, pc-extras.js, pc-acoes.js |
| 162 | `app/ferramentas/banco-neon.html` | `js/98-banco-neon.js` | tela | Banco de Dados (Neon) — 🗄 Banco de Dados (Neon) v27/11 | — |
| 163 | `app/ferramentas/cacabug/css/app.css` | css/app.css | estilo | Caça-Bug — aparência. Cores do Mini SK (escuro), letras legíveis no celular | — |
| 164 | `app/ferramentas/cacabug/index.html` | `js/98-cacabug.js` | tela | Caça-Bug | manifest.json, icon-192.png, app.css, 00-core.js |
| 165 | `app/ferramentas/colecionador.html` | `js/98-colecionador.js` | tela | Colecionador de Comandos | — |
| 166 | `app/ferramentas/comparador.html` | `js/98-comparador.js` | tela | Comparador de Versões — ⚖️ Comparador de Versões | — |
| 167 | `app/ferramentas/desmontador-backup.html` | `js/98-desmontador-backup.js` | tela | Restaurador Universal — ♻️ Restaurador Universal v21/11-A | — |
| 168 | `app/ferramentas/desmontador-codigo.html` | `js/98-desmontador-codigo.js` | tela | Laboratório: mudar e desmontar — 🧪 Laboratório: mudar e desmontar | ,  |
| 169 | `app/ferramentas/estudio-historias/css/estilo.css` | css/app.css | estilo | — | — |
| 170 | `app/ferramentas/estudio-historias/index.html` | `js/98-estudio-historias.js` | tela | Estúdio de Histórias | manifest.json, icone.svg, estilo.css, 00-base.js |
| 171 | `app/ferramentas/faxina-projetos.html` | `js/98-faxina-projetos.js` | tela | Faxina de Projetos — 🧹 Faxina de Projetos | — |
| 172 | `app/ferramentas/laboratorio-projetos/ferramentas/arrumador.html` | `js/98-arrumador.js` | tela | Arrumador de Backups — 🗃 Arrumador de Backups | — |
| 173 | `app/ferramentas/laboratorio-projetos/ferramentas/colador.html` | `js/98-colador.js` | tela | Colador de Links — 🔗 Colador de Links | manifest.json |
| 174 | `app/ferramentas/laboratorio-projetos/ferramentas/dissecador.html` | `js/98-dissecador.js` | tela | 🔬 Dissecador de Código — 🔬 Dissecador de Código | jszip.min.js |
| 175 | `app/ferramentas/laboratorio-projetos/ferramentas/dividir-juntar.html` | `js/98-dividir-juntar.js` | tela | ✂️ Dividir e Juntar — ✂️ Dividir e 🧩 Juntar | jszip.min.js |
| 176 | `app/ferramentas/laboratorio-projetos/ferramentas/faxina.html` | `js/98-faxina.js` | tela | 🧹 Faxina de Repetidos — 🧹 Faxina de Repetidos | — |
| 177 | `app/ferramentas/laboratorio-projetos/ferramentas/iara-suite.html` | `js/98-iara-suite.js` | tela | Iara Suite — Code Editor · APK Builder · Site Extractor — Olá, Mundo! | jszip.min.js |
| 178 | `app/ferramentas/laboratorio-projetos/ferramentas/juntador.html` | `js/98-juntador.js` | tela | Juntador de Arquivos — 🧩 Juntador de Arquivos | — |
| 179 | `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/index.html` | `js/98-laboratorio2.js` | tela | 🔬 Laboratório 2 — 🔬 Laboratório 2 | jszip.min.js, pako.min.js, acorn.min.js, 00-casca.js |
| 180 | `app/ferramentas/laboratorio-projetos/ferramentas/mapeador.html` | `js/98-mapeador.js` | tela | 🗺 Mapeador de Projeto | jszip.min.js |
| 181 | `app/ferramentas/laboratorio-projetos/ferramentas/meu-projeto.html` | `js/98-meu-projeto.js` | tela | 🚀 Meu Projeto — 🚀 Meu Projeto | jszip.min.js, estilo.css, app.js |
| 182 | `app/ferramentas/laboratorio-projetos/ferramentas/montador.html` | `js/98-montador.js` | tela | Montador Universal — 🧩 Montador Universal | — |
| 183 | `app/ferramentas/laboratorio-projetos/ferramentas/numerador.html` | `js/98-numerador.js` | tela | Numerador de Códigos — 🔢 Numerador de Códigos | — |
| 184 | `app/ferramentas/laboratorio-projetos/ferramentas/picotador.html` | `js/98-picotador.js` | tela | Picotador de Memória e Backup — ✂️ Picotador de Memória e Backup | — |
| 185 | `app/ferramentas/laboratorio-projetos/ferramentas/preparador.html` | `js/98-preparador.js` | tela | Preparador Universal — 🧰 Preparador Universal | package.json |
| 186 | `app/ferramentas/laboratorio-projetos/ferramentas/projeto-lab.html` | `js/98-projeto-lab.js` | tela | Projeto Lab | — |
| 187 | `app/ferramentas/laboratorio-projetos/ferramentas/replicador.html` | `js/98-replicador.js` | tela | Replicador de Projeto | jszip.min.js |
| 188 | `app/ferramentas/laboratorio-projetos/css/app.css` | css/app.css | estilo | — | — |
| 189 | `app/ferramentas/laboratorio-projetos/css/extra.css` | css/app.css | estilo | Laboratório 31/10 — abas novas: 🤖 IA, 📒 Memória, 💻 Terminal, 🧰 Ferramentas | — |
| 190 | `app/ferramentas/laboratorio-projetos/css/antigo.css` | css/app.css | estilo | Visual das ferramentas que vieram do Laboratório antigo (Desmontar, Mapa, Prévia), ligado  | — |
| 191 | `app/ferramentas/laboratorio-projetos/index.html` | `js/98-laboratorio-projetos.js` | tela | Laboratório — 🔬 Laboratório | app.css, extra.css, antigo.css, jszip.min.js |
| 192 | `app/ferramentas/laboratorio.html` | `js/98-laboratorio.js` | tela | Laboratório HTML — Advocacia Previdenciária | — |
| 193 | `app/ferramentas/navegador-sk/css/estilo.css` | css/app.css | estilo | — | — |
| 194 | `app/ferramentas/navegador-sk/index.html` | `js/98-navegador-sk.js` | tela | Navegador SK | manifest.json, icone.svg, estilo.css, 00-base.js |
| 195 | `app/ferramentas/organizador-codigos.html` | `js/98-organizador-codigos.js` | tela | Organizador de Códigos — 🗂 Organizador de Códigos | — |
| 196 | `app/ferramentas/raio-x-zip.html` | `js/98-raio-x-zip.js` | tela | Raio-X de ZIP — 🩻 Raio-X de ZIP | — |
| 197 | `app/index.html` | `js/98-app.js` | tela | Laboratório SK — 🔬 Laboratório SK | manifest.json, favicon.ico, icon.svg, apple-touch-icon.png |
| 198 | `electron/navegador.html` | `js/98-navegador.js` | tela | 🌐 Navegador — Mini SK | — |
| 199 | `index.html` | `js/98-inicio.js` | tela | laboratorio-sk-pc (5) — laboratorio-sk-pc (5) | manifest.json, favicon.ico, icon.svg, apple-touch-icon.png |

## 4. Montar passo a passo (cada bloco é um pedido pronto: 📋 Copiar → colar na IA)

### Passo 0 — combinar as regras com a IA

```text
Vamos recriar o app "AI Studio PC" como HTML MODULAR, que abre pelo index.html, sem servidor e sem nada da Replit.
Regras: (1) index.html chama os arquivos js/ na ordem, antes do </body>; (2) js/00-core.js cria window.APP com APP.registrar(modulo), APP.guardar(chave, valor) em IndexedDB/localStorage e APP.avisar(texto); (3) cada arquivo js/NN-nome.js cuida de UM assunto, começa com (function (APP) { e termina com })(window.APP); (4) js/99-app.js vem por último e monta a tela com os módulos registrados; (5) textos em português do Brasil.
Vou pedir UM arquivo por vez. Responda só com o arquivo completo, sem cortar nada. Primeiro: crie index.html, css/app.css e js/00-core.js.
```

### Passo 1 — `js/10-economico.js` (era `app/ferramentas/ai-studio/js/economico.js`, 76 linhas)

```text
Crie js/10-economico.js. Ele faz: 💰 Modo econômico — AI Studio (04/12) O que mais gastava crédito: mandar até 32 mil tokens de conversa antiga em CADA mensagem, 6 lembranças do cérebro e um resumo automático (que é mais uma chamada paga). Agora (uma vez só, sem mexer nas suas chaves): até 12 mil tokens por mensagem, 3 lembranças,.
No app original ele tinha estas funções/partes: limpo, aplicar, esc, tok, mostrar, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 2 — `js/15-editor-projeto.js` (era `app/ferramentas/ai-studio/js/editor-projeto.js`, 166 linhas)

```text
Crie js/15-editor-projeto.js. Ele faz: 💻 Editor ↔ Projeto ↔ Terminal — AI Studio (04/12) O 💻 Editor agora trabalha com PROJETO, não só com um arquivo: • 📦 Projeto: traz um zip, vários arquivos, uma pasta ou o projeto do Caça-Bug — CADA ARQUIVO VIRA UMA ABA com o caminho certo (css/estilo.css, js/app.js…), sem embolar. Projeto grande abre o 📑 índice para escolher.
No app original ele tinha estas funções/partes: toast, langDe, tirarPastaDeFora, lerArquivos, doCacaBug, carregarNoEditor, projetoDasAbas, rodar, baixarZip, noTerminal, trazerDoPC, indice, escolherFonte, temCB, lidar, montar.
Ele chamava estes endereços: http://127.0.0.1:. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 3 — `js/20-pacotes.js` (era `app/ferramentas/ai-studio/js/pacotes.js`, 110 linhas)

```text
Crie js/20-pacotes.js. Ele faz: AI Studio — pacotes.js (05/12) 📚 PACOTES DE INSTRUÇÃO que você LIGA quando quer (desligados = não vai nada, não gasta): 🖥 Terminal — a IA já sabe escrever os comandos do jeito que o app roda (Windows no PC, Termux no celular). 📦 Montar projeto — a IA separa o projeto em arquivos, cada um com o nome, pronto para 🧩 Juntar e ▶ Rodar.
No app original ele tinha estas funções/partes: ler, gravar, noPC, tok, toast, textoLigado, painel, pintar, chip, chipSaldo, pausa, garantirTerminal, rodar, salvar, botoes.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 4 — `js/25-pc-acoes.js` (era `app/ferramentas/ai-studio/js/pc-acoes.js`, 106 linhas)

```text
Crie js/25-pc-acoes.js. Ele faz: AI Studio — pc-acoes.js (01/12) ⚡ AÇÕES NO TERMINAL, num toque — o "terminal completo" do Laboratório, dentro do AI Studio: 📱 Celular (Termux): 🧰 Verificar e instalar · 🦙 Ligar Ollama · 🦙 Modelos · 🗣 Voz Francisco · 🧹 Faxina do celular · 📦 Kits 💻 PC: 🧰 Verificar e instalar · 🦙 Ligar Ollama · 🦙 Modelos · 🩺 Saúde do PC · 🧹 Limpar temporários / cache do npm · 📦 Kits.
No app original ele tinha estas funções/partes: $id, toast, pausa, ligado, mandar, escrever, b64, kit, escreverArquivo, precisaLigado, barra.
Ele chamava estes endereços: kits/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 5 — `js/30-pc-extras.js` (era `app/ferramentas/ai-studio/js/pc-extras.js`, 329 linhas)

```text
Crie js/30-pc-extras.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: $id, esc, lerPref, gravarPref, toast, decodificar, fotoEmTexto, carregarTesseract, ocr, registrar, tabelaDesempenho, vozNatural, limparTexto, pedacos, falarNatural, botaoCalar, vozBoaDoAparelho, ligarVoz.
Ele chamava estes endereços: http://127.0.0.1:7790/falar. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 6 — `js/35-ponte-pai.js` (era `app/ferramentas/ai-studio/js/ponte-pai.js`, 22 linhas)

```text
Crie js/35-ponte-pai.js. Ele faz: 🔗 Ponte com quem abriu o AI Studio (Caça-Bug, jurídico…) — 04/12 Fala a mesma "língua" do Meu Chat: avisa {labChatPronto:true} quando abre e recebe {labMsg:{texto, juntar}} para pôr o texto na caixa. Também recebe {aisTexto:'...'}.
No app original ele tinha estas funções/partes: colar, avisar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 7 — `js/40-repo-ais.js` (era `app/ferramentas/ai-studio/js/repo-ais.js`, 26 linhas)

```text
Crie js/40-repo-ais.js. Ele faz: AI Studio — repo-ais.js (05/12): ☁️ o repositório do GitHub como banco (SK_REPO). ⬆ manda o backup (conversas, memória, abas de código, ajustes — SEM as chaves); 📋 mostra só a lista; ⬇ traz o que você escolher e junta aqui.
No app original ele tinha estas funções/partes: dia.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 8 — `js/45-rodar-projeto.js` (era `app/ferramentas/ai-studio/js/rodar-projeto.js`, 181 linhas)

```text
Crie js/45-rodar-projeto.js. Ele faz: ▶ Rodar meu projeto · 🧩 Juntar num HTML — AI Studio (04/12) Um lugar só para jogar o código MODULAR (um .zip, vários arquivos ou uma pasta) e: • ▶ SERVIR (abrir rodando, como na Replit): - no PC: os arquivos vão para C:\Mini-SK\NOME e abrem pelo próprio programa (não precisa de Python);.
No app original ele tinha estas funções/partes: toast, pausa, termuxLigado, nomeProj, esc, b64u8, ler, cacaBug, doCacaBug, juntar, achar, dataUri, cssCom, servirPC, servirTermux, mandar, estado, abrirPainel.
Ele chamava estes endereços: kits/servir.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 9 — `js/50-saldo-comum.js` (era `app/ferramentas/ai-studio/js/saldo-comum.js`, 98 linhas)

```text
Crie js/50-saldo-comum.js. Ele faz: 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você coloca QUANTO DE CRÉDITO pôs em cada IA (ex.: US$ 5 no Claude). - A cada resposta: quanto custou (pelos tokens que a própria IA informa) e QUANTO AINDA RESTA. - 🔄 "Buscar preços de hoje": pega a tabela pública do OpenRouter (sem chave). Se não der, usa a tabela daqui.
No app original ele tinha estas funções/partes: ler, gravar, prov, norm, dolar, geminiPago, preco, registrar, fmt, reais, fmtR, restante, linha, atualizarPrecos, esc, painel, pintar.
Ele chamava estes endereços: https://openrouter.ai/api/v1/models. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 10 — `js/55-sk-repo.js` (era `app/ferramentas/ai-studio/js/sk-repo.js`, 90 linhas)

```text
Crie js/55-sk-repo.js. Ele faz: ☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12) Igual ao da Replit: você põe o token do GitHub UMA vez, e: • ⬆ Mandar: guarda uma cópia (backup ou projeto) num repositório PRIVADO seu (sk-dados), numa pasta por app; • 📋 A lista: aparece só o NOME, o tamanho — nada é baixado, nada fica guardado no aparelho;.
No app original ele tinha estas funções/partes: ler, gravar, esc, tam, repoPronto, b64, mandar, listar, trazer, apagar, instalar, painel, pintar, msg, lista.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 11 — `js/60-voz-ais.js` (era `app/ferramentas/ai-studio/js/voz-ais.js`, 21 linhas)

```text
Crie js/60-voz-ais.js. Ele faz: AI Studio — voz-ais.js (05/12): liga o 🎙 Conversar por voz (SK_VOZ) neste chat. Usa a IA escolhida aqui, o SEU System prompt, a voz do ⏱ (Francisco/Francisca) e mede o 💳 gasto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 12 — `js/65-voz-conversa.js` (era `app/ferramentas/ai-studio/js/voz-conversa.js`, 202 linhas)

```text
Crie js/65-voz-conversa.js. Ele faz: 🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/12) Igual ao do jurídico: botão grandão com as ondas; você fala, ela responde FALANDO (a voz natural do app: Francisco/Francisca ou a melhor do aparelho) e volta a escutar sozinha. Só para quando você diz "pode parar", "chega", "tchau" — ou toca em ⏹.
No app original ele tinha estas funções/partes: cfg, gravar, usarGravador, esc, ehCaca, PCx, ACOES, saldoTexto, transcrever, escutar, fim, nivel, mandar, instalar, sistema, mudar, bolha, mini.
Ele chamava estes endereços: https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 13 — `js/70-zip-indice.js` (era `app/ferramentas/ai-studio/js/zip-indice.js`, 50 linhas)

```text
Crie js/70-zip-indice.js. Ele faz: 📑 Índice do zip — AI Studio (04/12) Antes de mandar um projeto .zip para a IA, mostra a lista dos arquivos com o tamanho (em tokens) e você marca só o que precisa. Mandar menos = gastar menos. Também dá para mandar só o índice (a árvore) e pedir os arquivos depois.
No app original ele tinha estas funções/partes: tok, visiveis, total, pintar, fim.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 14 — `js/75-juntar.js` (era `app/ferramentas/ai-studio/kits/juntar.py`, 67 linhas)

```text
Crie js/75-juntar.js. Ele faz: -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: juntar, ler, css, img.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 15 — `js/80-organizar.js` (era `app/ferramentas/ai-studio/kits/organizar.py`, 466 linhas)

```text
Crie js/80-organizar.js. Ele faz: -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: tipo_de, humano, onde, prioridade, ler_log, gravar_log, dentro, mover, resumo_hash, examinar, separar, arrumar_download, desfazer, revisar_info, apagar_copias, Pagina, log_message, responder.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 16 — `js/85-servir.js` (era `app/ferramentas/ai-studio/kits/servir.py`, 119 linhas)

```text
Crie js/85-servir.js. Ele faz: -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: achar_site, porta_da_pasta, abrir_janela, main, Pagina, __init__, send_head, end_headers, log_message.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 17 — `js/90-voz-francisco.js` (era `app/ferramentas/ai-studio/kits/voz-francisco.py`, 134 linhas)

```text
Crie js/90-voz-francisco.js. Ele faz: !/usr/bin/env python3 -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: _listar, _falar, Voz, _cabecalhos, do_OPTIONS, _json, _pedido, do_GET, do_POST, _tratar, log_message.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 18 — `js/91-segredos.js` (era `app/ferramentas/ai-studio/lib/segredos.js`, 47 linhas)

```text
Crie js/91-segredos.js. Ele faz: 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA nem na nuvem. Usado pelo Meu Chat e pelo SK Jurídico HTML. - ehSecreta(chave): true se for a chave "service_role", "sb_secret_…", token "sbp_…" etc. (A palavra "service_role" fica ESCONDIDA dentro da chave eyJ…: é preciso abrir a chave para ver.).
No app original ele tinha estas funções/partes: papelJwt, achar, tampar, ehSecreta.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 19 — `js/92-analisador-corretor.js` (era `app/ferramentas/cacabug/ferramentas/analisador-corretor.js`, 3 linhas)

```text
Crie js/92-analisador-corretor.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 1 (2).html.
No app original ele tinha estas funções/partes: exemplo, inputs, escolhe.
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=${this.aiKey}, https://api.openai.com/v1/chat/completions, https://api.groq.com/openai/v1/chat/completions. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 20 — `js/93-analisador-projeto.js` (era `app/ferramentas/cacabug/ferramentas/analisador-projeto.js`, 3 linhas)

```text
Crie js/93-analisador-projeto.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: AnalisadorProjeto-1.html.
No app original ele tinha estas funções/partes: analyze, runAnalysis, detectRoot, buildStats, buildTree, extBadge, printTree, buildPlano, buildCommands, buildFilesContent, detectTechs, describeStructure, getKeyFiles, guessFunction, getDeps, getScripts, getObservations, copyEl.
Ele chamava estes endereços: https://registry.npmjs.org/${pkg}/latest. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 21 — `js/94-analisador-universal.js` (era `app/ferramentas/cacabug/ferramentas/analisador-universal.js`, 3 linhas)

```text
Crie js/94-analisador-universal.js. Ele faz: Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o original e rode montar.py).
No app original ele tinha estas funções/partes: handleFileInput, importZip, handleFolderInput, tryDecodeText, renderTree, buildTree, renderNode, countFiles, toggleFolder, expandAll, collapseAll, filterFiles, getFileIcon, formatSize, openFile, closeTab, renderTabs, renderEditor.
O original usava as bibliotecas @capacitor/cli: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 22 — `js/95-caca-sql.js` (era `app/ferramentas/cacabug/ferramentas/caca-sql.js`, 3 linhas)

```text
Crie js/95-caca-sql.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: caca-sql.html.
No app original ele tinha estas funções/partes: processarZip, criarBloco, copiar, escapar, escaparHTML, mostrarStatus, inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 23 — `js/96-catalogador.js` (era `app/ferramentas/cacabug/ferramentas/catalogador.js`, 3 linhas)

```text
Crie js/96-catalogador.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Catalogador-de-Codigos.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 24 — `js/97-cirurgiao-juridico.js` (era `app/ferramentas/cacabug/ferramentas/cirurgiao-juridico.js`, 3 linhas)

```text
Crie js/97-cirurgiao-juridico.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 8 (2).html.
No app original ele tinha estas funções/partes: inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 25 — `js/98-cirurgiao.js` (era `app/ferramentas/cacabug/ferramentas/cirurgiao.js`, 3 linhas)

```text
Crie js/98-cirurgiao.js. Ele faz: Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o original e rode montar.py).
No app original ele tinha estas funções/partes: esc, fmtB, fmtN, usd, agora, pausa, tokensDe, extDe, decode, pareceBinario, inflate, lerZip, CRC, crc32, escreverZip, baixar, copiar, status.
Ele chamava estes endereços: ${c.base}/models/${encodeURIComponent(c.modelo)}:generateContent, ${c.base}/messages, ${c.base}/chat/completions, https://registry.npmjs.org/, https://registry.npmjs.org/-/v1/search?size=20&text=, https://pypi.org/pypi/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 26 — `js/98-comparador-versoes.js` (era `app/ferramentas/cacabug/ferramentas/comparador-versoes.js`, 3 linhas)

```text
Crie js/98-comparador-versoes.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 5.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 27 — `js/98-corretor-auto.js` (era `app/ferramentas/cacabug/ferramentas/corretor-auto.js`, 3 linhas)

```text
Crie js/98-corretor-auto.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Corretor Autom#U00e1tico .html.
No app original ele tinha estas funções/partes: handleFile, generateFixes, generateJSFixes, getData, generateJSONFixes, generateHTMLFixes, displayResults, switchTab, toggleFix, updateSelectedCount, selectAllFixes, deselectAllFixes, selectAutoFixes, applySelectedFixes, displayApplyResults, downloadCorrectedFiles, downloadCorrectionReport, previewFile.
Ele chamava estes endereços: /api/data. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 28 — `js/98-dependencias.js` (era `app/ferramentas/cacabug/ferramentas/dependencias.js`, 3 linhas)

```text
Crie js/98-dependencias.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 3 (2).html.
No app original ele tinha estas funções/partes: inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 29 — `js/98-desembrulhar.js` (era `app/ferramentas/cacabug/ferramentas/desembrulhar.js`, 3 linhas)

```text
Crie js/98-desembrulhar.js. Ele faz: Ferramenta do Caça-Bug — vinda do Laboratório (16/11).
No app original ele tinha estas funções/partes: ehHTML, pareceB64, deB64, tituloDe, procurarNoJS, andar, procurar, rec, desembrulhar, add, tela, rodar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 30 — `js/98-dissecador.js` (era `app/ferramentas/cacabug/ferramentas/dissecador.js`, 3 linhas)

```text
Crie js/98-dissecador.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: dissecador.html.
No app original ele tinha estas funções/partes: aviso, baixar, tamanho, tipoDe, quemConversa, topoJ, abrirArquivo, abrirZip, carregar, gerarIndice, palavra, rastrear, dissecar, analisar, pintar, irPara, cabecalho, copiar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 31 — `js/98-dividir-juntar.js` (era `app/ferramentas/cacabug/ferramentas/dividir-juntar.js`, 3 linhas)

```text
Crie js/98-dividir-juntar.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: dividir-juntar.html.
No app original ele tinha estas funções/partes: baixar, log, ext, b64, norm, lerProjeto, juntar, achar, dataUri, cssDentro, dividir, num, inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 32 — `js/98-gerador-eas.js` (era `app/ferramentas/cacabug/ferramentas/gerador-eas.js`, 3 linhas)

```text
Crie js/98-gerador-eas.js. Ele faz: Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o original e rode montar.py).
No app original ele tinha estas funções/partes: switchTab, autoId, atualizar, importarProjeto, preencherDados, gerarTudo, renderArquivos, copiar, exportarZip, fileIcon, esc, escHtml, loadJSZ.
O original usava as bibliotecas @capacitor/cli: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 33 — `js/98-leitor.js` (era `app/ferramentas/cacabug/ferramentas/leitor.js`, 3 linhas)

```text
Crie js/98-leitor.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: leitor-universal.html.
No app original ele tinha estas funções/partes: processFile, detectFormat, renderAll, renderAIStudio, renderMsg, renderChatGPT, renderMessages, renderGenericJSON, renderText, renderRaw, showTab, toggleConv, resetApp, esc, escJS, fmtDate, formatBytes, infoBox.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 34 — `js/98-mapeador.js` (era `app/ferramentas/cacabug/ferramentas/mapeador.js`, 3 linhas)

```text
Crie js/98-mapeador.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: mapeador.html.
No app original ele tinha estas funções/partes: redimensionar, norm, dorme, abrir, lerAliases, tem, importsDe, ehLocal, resolver, classe, icone, cor, selo, montar, arrumar, aplicarFiltro, listar, chipLista.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 35 — `js/98-montar.js` (era `app/ferramentas/cacabug/ferramentas/montar.py`, 81 linhas)

```text
Crie js/98-montar.js. Ele faz: Monta ferramentas/*.js do Caça-Bug a partir dos HTML originais (sem mexer neles). Uso: python3 montar.py   (os originais ficam em /home/claude/cacabug-fontes e /home/claude).
No app original ele tinha estas funções/partes: fim_body, inserir_antes, libs_locais, importFiles.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 36 — `js/98-oficina-v4.js` (era `app/ferramentas/cacabug/ferramentas/oficina-v4.js`, 3 linhas)

```text
Crie js/98-oficina-v4.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: SK v4.html.
No app original ele tinha estas funções/partes: showSection, showLoader, hideLoader, processZip, loadFromGitHub, renderFileList, checkSingleFileIsDirty, openFile, filterFiles, saveCurrentFileChanges, downloadModifiedZip, setExtractorUrl, fetchViaProxy, runWebExtractor, showExtSubTab, renderExtractorOverview, renderExtractorScripts, renderExtractorText.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 37 — `js/98-playground.js` (era `app/ferramentas/cacabug/ferramentas/playground.js`, 3 linhas)

```text
Crie js/98-playground.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Playground 10.html.
No app original ele tinha estas funções/partes: App, updateLineNumbers, saveCurrentTab, loadEditorContent, switchTab, updateTabs, switchMode, startQuickEdit, applyQuickEdit, cancelQuickEdit, togglePreviewSize, buildDocument, run, updatePreview, toggleAuto, autoSave, getSnippets, setSnippets.
Ele chamava estes endereços: https://api.openai.com/v1/chat/completions. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 38 — `js/98-preparador.js` (era `app/ferramentas/cacabug/ferramentas/preparador.js`, 3 linhas)

```text
Crie js/98-preparador.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: preparador.html.
O original usava as bibliotecas electron, path, fs, http: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 39 — `js/98-procurar.js` (era `app/ferramentas/cacabug/ferramentas/procurar.js`, 3 linhas)

```text
Crie js/98-procurar.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: procurar-substituir.html.
No app original ele tinha estas funções/partes: trocarAba, preencherAtalho, contarOcorrencias, fazerSubstituicao, copiarResultado, copiarMulti, usarComoEntrada, limparTudo, adicionarPar, removerPar, fazerMultiplo, limparMultiplo, atualizarHistorico, limparHistorico, escapeRegex, inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 40 — `js/98-projeto-lab.js` (era `app/ferramentas/cacabug/ferramentas/projeto-lab.js`, 3 linhas)

```text
Crie js/98-projeto-lab.js. Ele faz: Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o original e rode montar.py).
No app original ele tinha estas funções/partes: esc, tick, fmtSize, fmtDate, normPath, dirname, basename, extOf, joinPath, hex, inflate, mask, lineFinder, parseLenientJSON, langOf, sniff, zipEntries, parsePax.
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, https://api.anthropic.com/v1/models?limit=100. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 41 — `js/98-pwa.js` (era `app/ferramentas/cacabug/ferramentas/pwa.js`, 3 linhas)

```text
Crie js/98-pwa.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Pwa 2 (1).html.
No app original ele tinha estas funções/partes: mostrarToast, mudarAba, mostrarHistorico, fecharModal, API, Auth, carregarTemplate, gerarCodigoCustom, exemplo, corrigirCodigo, refatorarCodigo, validarCodigo, formatarCodigo, analisarCodigo, salvarArquivo, salvarHistorico, carregarHistorico, renderizarHistorico.
O original usava as bibliotecas express: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 42 — `js/98-raiox-pacotes.js` (era `app/ferramentas/cacabug/ferramentas/raiox-pacotes.js`, 3 linhas)

```text
Crie js/98-raiox-pacotes.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 9.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 43 — `js/98-raiox-zip.js` (era `app/ferramentas/cacabug/ferramentas/raiox-zip.js`, 3 linhas)

```text
Crie js/98-raiox-zip.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: raio-x-zip-v25-11-A.html.
No app original ele tinha estas funções/partes: fmtB, u16, bytes, indice, nome, dadosDe, tampar, CRC, crc32, zipar, raioX, status, visitar, inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 44 — `js/98-raiox.js` (era `app/ferramentas/cacabug/ferramentas/raiox.js`, 3 linhas)

```text
Crie js/98-raiox.js. Ele faz: Ferramenta do Caça-Bug — vinda do Laboratório (16/11).
No app original ele tinha estas funções/partes: mascara, examinar, tam, tem, inflar, textoAscii, examinarExe, busca, temTexto, tela, mostrar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 45 — `js/98-scanner-pro.js` (era `app/ferramentas/cacabug/ferramentas/scanner-pro.js`, 3 linhas)

```text
Crie js/98-scanner-pro.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 7.html.
No app original ele tinha estas funções/partes: inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 46 — `js/98-triagem.js` (era `app/ferramentas/cacabug/ferramentas/triagem.js`, 3 linhas)

```text
Crie js/98-triagem.js. Ele faz: Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o original e rode montar.py).
No app original ele tinha estas funções/partes: renderLista, abrirConversa, conversaAtiva, renderMensagens, enviarMensagem, formatarHora, salvar, extOf, normPath, findPaths, compatible, sniffType, looksWindows, extForType, fnNames, computeSig, jaccard, speakerOf.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 47 — `js/98-zip.js` (era `app/ferramentas/cacabug/js/20-zip.js`, 120 linhas)

```text
Crie js/98-zip.js. Ele faz: Caça-Bug — 20-zip.js (o mesmo do Mini SK) Lê e cria arquivos .zip SEM biblioteca externa (funciona offline). Usa o descompactador que já vem no navegador (DecompressionStream).
No app original ele tinha estas funções/partes: CRC_TABLE, crc32, streamThrough, read, write.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 48 — `js/98-projeto.js` (era `app/ferramentas/cacabug/js/30-projeto.js`, 215 linhas)

```text
Crie js/98-projeto.js. Ele faz: Caça-Bug — 30-projeto.js Projetos: importar (.zip, arquivos soltos ou pasta), guardar no aparelho, escolher o projeto ativo e fazer o DIAGNÓSTICO RÁPIDO: - que tipo de projeto é (Replit, Vite/React, Expo, Capacitor, servidor, PWA);.
No app original ele tinha estas funções/partes: listar, pegar, entradasDe, guardar, escolher, apagar, arquivoZip, semExt, importarArquivos, texto, raizComum, mascara, examinarIndex, diagnostico, tem, consertarCaminhos.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 49 — `js/98-ferramentas.js` (era `app/ferramentas/cacabug/js/40-ferramentas.js`, 153 linhas)

```text
Crie js/98-ferramentas.js. Ele faz: Caça-Bug — 40-ferramentas.js Abre cada ferramenta (Cirurgião, Projeto Lab, Triagem, Perito…) DENTRO do app, sem mexer no jeito delas funcionarem: - entrega o projeto ativo automaticamente (não precisa importar de novo);.
No app original ele tinha estas funções/partes: REG, baixar, tenta, comKit, lista, porId, esperarHub, olha, criarFrame, noFrame, alimentar, abrir, abrirComparacao, guardarRelatorio, baixou, montarLista, cartao, pintar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 50 — `js/98-organizar.js` (era `app/ferramentas/cacabug/js/45-organizar.js`, 54 linhas)

```text
Crie js/98-organizar.js. Ele faz: Caça-Bug — 45-organizar.js Aba 🗂️ Organizar: pega o projeto em uso (aquela pasta "embolada") e devolve tudo separado — usa js/lib/organizar-core.js.
No app original ele tinha estas funções/partes: montar, analisar, num, zipar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 51 — `js/98-limpo.js` (era `app/ferramentas/cacabug/js/46-limpo.js`, 92 linhas)

```text
Crie js/98-limpo.js. Ele faz: Caça-Bug 1.4 — 46-limpo.js · 🧼 ZIP LIMPO (16/11) Projeto baixado da Replit vem com tudo: node_modules, .git, .cache, .local, .upm, restos da Replit, logs… e às vezes senhas (.env). Aqui você escolhe o que tirar e o Caça-Bug guarda uma CÓPIA limpa. O original NUNCA muda.
No app original ele tinha estas funções/partes: raizDe, medir, abrir, marcados, conta, gerar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 52 — `js/98-abrir-github.js` (era `app/ferramentas/cacabug/js/47-abrir-github.js`, 180 linhas)

```text
Crie js/98-abrir-github.js. Ele faz: Caça-Bug 2.0 — 47-abrir-github.js (03/12) ▶ ABRIR O APP: roda um projeto guardado (HTML, como o jurídico) aqui dentro, sem servidor: os arquivos vão para um "disco de mentira" que o service worker entrega (vfs/<projeto>/...). Funciona no celular (página/APK) e no PC.
No app original ele tinha estas funções/partes: tipo, raizDe, escolherIndex, peso, swPronto, abrirApp, ler, mostrar, b64, slug, formGithub, fim, guardarGithub, passo, trabalhar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 53 — `js/98-relatorios.js` (era `app/ferramentas/cacabug/js/50-relatorios.js`, 50 linhas)

```text
Crie js/98-relatorios.js. Ele faz: Caça-Bug — 50-relatorios.js 📋 Relatórios guardados: cada análise fica salva no aparelho, com data, ferramenta e projeto. Não some quando você sai da ferramenta. Abrir · copiar · baixar · mandar (Drive/WhatsApp) · apagar.
No app original ele tinha estas funções/partes: guardar, listar, nomeArq, cabecalho, montar, zipTodos.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 54 — `js/98-comparar.js` (era `app/ferramentas/cacabug/js/60-comparar.js`, 244 linhas)

```text
Crie js/98-comparar.js. Ele faz: Caça-Bug — 60-comparar.js ⚖️ Comparar versões: escolha 2 ou mais projetos guardados e veja - a tabela de RECURSOS por versão (IA, voz, PDF, Word, DJEN…) ✓ / — - arquivos: só numa, só na outra, mudaram, iguais.
No app original ele tinha estas funções/partes: raizComum, indice, difLinhas, soEm, comparar, textoRelatorio, bloco, montar, html, det, ligar, verDiferenca, mostra.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 55 — `js/98-ia.js` (era `app/ferramentas/cacabug/js/70-ia.js`, 94 linhas)

```text
Crie js/98-ia.js. Ele faz: Caça-Bug — 70-ia.js · 🤖 IA O MEU CHAT aqui dentro: as suas chaves (Gemini, Groq, OpenRouter…), o 🦙 Ollama sozinho quando estiver ligado (no PC ou no Termux), voz, internet e fotos. Os botões 📎 colocam na caixa do chat o DIAGNÓSTICO, o PLANO, um RELATÓRIO.
No app original ele tinha estas funções/partes: quadro, mandar, esconderChaves, colar, precisaProjeto, acao, escolher, pintar, ajustarAltura, montar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 56 — `js/98-terminal.js` (era `app/ferramentas/cacabug/js/80-terminal.js`, 471 linhas)

```text
Crie js/98-terminal.js. Ele faz: Caça-Bug 1.4 — 80-terminal.js · 💻 TERMINAL DE VERDADE (16/11) O mesmo terminal do Laboratório (o que não cai): ▶ Ligar tudo · 🚀 Rodar · ⏹ Parar · 🦙 Ollama · 🗣 Voz Francisco · 🧰 Verificar e instalar · 🩺 Terminal parado? + 🔎 Análise (git log/diff, achar lixo, arquivos grandes, pacotes sem uso) e 🧼 Zip limpo.
No app original ele tinha estas funções/partes: espera, status, pst, carregarScript, carregarCss, prepararTela, escreverTela, enviar, tamanho, ligado, conectar, desconectar, copiar, nome, dentro, responder, corpo, andar.
O original usava as bibliotecas http, fs, path, os: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: ../ai-studio/kits/voz-francisco.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 57 — `js/98-janela-pc.js` (era `app/ferramentas/cacabug/js/janela-pc.js`, 20 linhas)

```text
Crie js/98-janela-pc.js. Ele faz: 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a janela ir de 📱 cara de celular → 📟 média → 🖥 tela cheia, e voltar. Só aparece no programa .exe.
No app original ele tinha estas funções/partes: ler, por, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 58 — `js/98-expo-core.js` (era `app/ferramentas/cacabug/js/lib/expo-core.js`, 192 linhas)

```text
Crie js/98-expo-core.js. Ele faz: expo-core.js — ☁️ Consertar um projeto EXPO para gerar APK pelo EAS Usado pelo Caça-Bug (Diagnóstico) e pelo Mini SK (painel ☁️ EAS). Junta o que os geradores antigos faziam separado (app.json, eas.json, autorizações, receita do GitHub) + limpeza da Replit, numa passada só.
No app original ele tinha estas funções/partes: json, raizDe, slugDe, ler, permissoes, tem, consertar, existe, tirarImg, limpa, base.
O original usava as bibliotecas fs: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 59 — `js/98-organizar-core.js` (era `app/ferramentas/cacabug/js/lib/organizar-core.js`, 347 linhas)

```text
Crie js/98-organizar-core.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: base, dir, ext, norm, slug, chaveConteudo, hash, assuntoDe, incompleto, ehModuloES, sintaxe, conversaColada, tentarConsertar, resumo, cortar, add, analisar, relatorio.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 60 — `js/98-plano-core.js` (era `app/ferramentas/cacabug/js/lib/plano-core.js`, 171 linhas)

```text
Crie js/98-plano-core.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: ext, uniq, normRota, arvore, andar, gerar, chave, dedup, temRota, tem, markdown, tab.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 61 — `js/98-tema.js` (era `app/ferramentas/cacabug/js/tema.js`, 44 linhas)

```text
Crie js/98-tema.js. Ele faz: 🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os apps do Maikon. Escuro (o de sempre) · Claro · Alto contraste (letra bem branca no preto) · Papel (sépia, cansa menos a vista). Cada app diz quais são as cores dele (window.TEMA_APP) e onde fica o botão 🎨. Fica guardado neste aparelho. Não muda nada do projeto, só as cores da tela.
No app original ele tinha estas funções/partes: ler, aplicar, menu, fora, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 62 — `js/98-base.js` (era `app/ferramentas/estudio-historias/js/00-base.js`, 95 linhas)

```text
Crie js/98-base.js. Ele faz: Estúdio de Histórias — 00-base.js: peças comuns (banco no aparelho, avisos, abas).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 63 — `js/98-ia.js` (era `app/ferramentas/estudio-historias/js/10-ia.js`, 73 linhas)

```text
Crie js/98-ia.js. Ele faz: Estúdio de Histórias — 10-ia.js: chama a IA (Gemini, Groq, OpenRouter ou compatível).
No app original ele tinha estas funções/partes: buscar.
Ele chamava estes endereços: /proxy/ia, https://corsproxy.io/?, https://generativelanguage.googleapis.com/v1beta/models/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 64 — `js/98-caso.js` (era `app/ferramentas/estudio-historias/js/20-caso.js`, 181 linhas)

```text
Crie js/98-caso.js. Ele faz: Estúdio de Histórias — 20-caso.js: contar o caso (falando ou escrevendo) e pedir o roteiro à IA.
No app original ele tinha estas funções/partes: parar, sistema, roteiroModelo, passo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 65 — `js/98-roteiro.js` (era `app/ferramentas/estudio-historias/js/30-roteiro.js`, 57 linhas)

```text
Crie js/98-roteiro.js. Ele faz: Estúdio de Histórias — 30-roteiro.js: ver e mudar as cenas do roteiro.
No app original ele tinha estas funções/partes: pintar, textoRoteiro.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 66 — `js/98-voz.js` (era `app/ferramentas/estudio-historias/js/40-voz.js`, 386 linhas)

```text
Crie js/98-voz.js. Ele faz: Estúdio de Histórias — 40-voz.js: quem narra cada cena. 🎙️ a sua voz (gravada no teleprompter e melhorada sozinha) · 🤖 voz da IA (Gemini) · 💻 vozes da Microsoft · 📂 áudio pronto.
No app original ele tinha estas funções/partes: limparUrls, modo, receita, autoMelhorar, porAudio, melhorarCena, voltarOriginal, painel, statusFrancisco, pintar, pararFluxo, tipoAudio, gravar, escolherArquivos, vozBoa, previa, lerGemini, gerarCena.
Ele chamava estes endereços: voz-francisco.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 67 — `js/98-som.js` (era `app/ferramentas/estudio-historias/js/42-som.js`, 146 linhas)

```text
Crie js/98-som.js. Ele faz: Estúdio de Histórias — 42-som.js: deixar a voz gravada limpa e "de locutor" (tudo no aparelho, sem internet). Passos: tira o ruído de fundo (aprende o chiado nos trechos mais baixos), corta os silêncios das pontas, equaliza (corpo, tira o "abafado", dá presença e brilho), comprime, iguala o volume e, se quiser, põe uma sala leve.
No app original ele tinha estas funções/partes: fft, tirarRuido, aparar, salaImpulso.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 68 — `js/98-voz-ia.js` (era `app/ferramentas/estudio-historias/js/44-voz-ia.js`, 203 linhas)

```text
Crie js/98-voz-ia.js. Ele faz: Estúdio de Histórias — 44-voz-ia.js: outras vozes para narrar. 🤖 Voz da IA do Google (Gemini TTS, direto no app, com a sua chave do Gemini) 💻 Vozes da Microsoft (Antonio, Francisca, Thalita) por um programinha no PC ou no Termux (edge-tts, grátis).
No app original ele tinha estas funções/partes: cfg, gerar, Ponte, cabecalhos, do_OPTIONS, do_GET, do_POST, log_message, pasta_saida, main.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 69 — `js/98-musica.js` (era `app/ferramentas/estudio-historias/js/46-musica.js`, 96 linhas)

```text
Crie js/98-musica.js. Ele faz: Estúdio de Histórias — 46-musica.js: música de fundo criada pelo próprio app, conforme o clima da história. É gerada na hora (sintetizador): não tem direitos autorais, pode usar no YouTube sem problema.
No app original ele tinha estas funções/partes: nota, sala, tom, piano.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 70 — `js/98-voz-clonada.js` (era `app/ferramentas/estudio-historias/js/47-voz-clonada.js`, 102 linhas)

```text
Crie js/98-voz-clonada.js. Ele faz: Estúdio de Histórias — 47-voz-clonada.js: 🧬 a SUA voz falando qualquer texto (no PC, com o voz-clonada.py). 1) grava uma amostra de ~40 s lendo o texto da tela; 2) o app limpa o ruído; 3) manda para o programa do PC; 4) qualquer cena sai com a sua voz, em português.
No app original ele tinha estas funções/partes: status.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 71 — `js/98-imagens.js` (era `app/ferramentas/estudio-historias/js/50-imagens.js`, 104 linhas)

```text
Crie js/98-imagens.js. Ele faz: Estúdio de Histórias — 50-imagens.js: uma imagem para cada cena (criada com IA ou escolhida por você).
No app original ele tinha estas funções/partes: painel, pintar, reduzir, porImagem.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 72 — `js/98-imagens-ia.js` (era `app/ferramentas/estudio-historias/js/52-imagens-ia.js`, 64 linhas)

```text
Crie js/98-imagens-ia.js. Ele faz: Estúdio de Histórias — 52-imagens-ia.js: criar imagens com IA, adaptadas ao caso de cada cena. 🎨 Pollinations (grátis, sem chave) ou 🍌 Gemini (com a sua chave do Gemini).
No app original ele tinha estas funções/partes: cfg, promptDaCena.
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 73 — `js/98-video.js` (era `app/ferramentas/estudio-historias/js/60-video.js`, 255 linhas)

```text
Crie js/98-video.js. Ele faz: Estúdio de Histórias — 60-video.js: junta voz + imagens + legenda e grava o vídeo (no próprio aparelho).
No app original ele tinha estas funções/partes: palavras, durSemVoz, resumo, opcoesMusica, climaEscolhido, pedacosLegenda, tokensEnfase, desenharLegenda, desenharImagem, escurecerBaixo, desenharTitulo, tipoVideo, aviso, quadro.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 74 — `js/98-config.js` (era `app/ferramentas/estudio-historias/js/70-config.js`, 92 linhas)

```text
Crie js/98-config.js. Ele faz: Estúdio de Histórias — 70-config.js: chave da IA e projeto.
No app original ele tinha estas funções/partes: mostrar, baseOllama, mostrarOllama, gravar, pinta, add, ping.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 75 — `js/98-arrumar.js` (era `app/ferramentas/estudio-historias/js/75-arrumar.js`, 45 linhas)

```text
Crie js/98-arrumar.js. Ele faz: Estúdio de Histórias — 75-arrumar.js: 🧰 Arrumar tudo / 🧹 Faxina. PC (programa do Estúdio): abre uma janela preta que roda tudo. Celular: manda o programinha para o Termux (ttyd, porta 7681) e mostra a saída aqui.
No app original ele tinha estas funções/partes: msg, rodar, ensina, manda, espera.
Ele chamava estes endereços: kits/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 76 — `js/98-inicio.js` (era `app/ferramentas/estudio-historias/js/90-inicio.js`, 37 linhas)

```text
Crie js/98-inicio.js. Ele faz: Estúdio de Histórias — 90-inicio.js: abre o último projeto e liga as abas.
No app original ele tinha estas funções/partes: lista, abrir, novo, iniciar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 77 — `js/98-voz-clonada.js` (era `app/ferramentas/estudio-historias/voz-clonada.py`, 140 linhas)

```text
Crie js/98-voz-clonada.js. Ele faz: -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: carregar, partes, falar, Voz, cab, json, do_OPTIONS, do_GET, do_POST, log_message.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 78 — `js/98-voz-francisco.js` (era `app/ferramentas/estudio-historias/voz-francisco.py`, 134 linhas)

```text
Crie js/98-voz-francisco.js. Ele faz: !/usr/bin/env python3 -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: _listar, _falar, Voz, _cabecalhos, do_OPTIONS, _json, _pedido, do_GET, do_POST, _tratar, log_message.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 79 — `js/98-casca.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/00-casca.js`, 328 linhas)

```text
Crie js/98-casca.js. Ele faz: js/00-casca.js.
No app original ele tinha estas funções/partes: Shell, triggerAutoSave, restoreSession, navigate, openTab, activateTab, closeTab, renderTabs, toast, openModal, closeModal, updateStatusBar, updateBadges, updateSidebarInfo, startClock, tick, checkPreviousSession, setState.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 80 — `js/98-importar.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/02-importar.js`, 746 linhas)

```text
Crie js/98-importar.js. Ele faz: js/02-importar.js.
No app original ele tinha estas funções/partes: loadLibs, Importer, getIcon, isTextFile, formatSize, showProgress, logProgress, hideProgress, initDropZone, openFolderPicker, openFilePicker, processFolderFiles, processFiles, processZip, processTar, parseTar, readTarString, processGz.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 81 — `js/98-dependencias.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/03-dependencias.js`, 733 linhas)

```text
Crie js/98-dependencias.js. Ele faz: js/03-dependencias.js.
No app original ele tinha estas funções/partes: DepsAnalyzer, translateDesc, classifyDep, getCDNTag, hasCDN, analyze, addDep, renderSummary, setText, renderPkgTabs, setPkg, setFilter, filterDeps, renderDeps, renderDepCard, labelRelevance, showToolbar, showMonorepoBanner.
Ele chamava estes endereços: https://registry.npmjs.org/${dep.name}/latest, https://registry.npmjs.org/${name}/latest. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 82 — `js/98-analisar.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/04-analisar.js`, 816 linhas)

```text
Crie js/98-analisar.js. Ele faz: js/04-analisar.js.
No app original ele tinha estas funções/partes: CodeAnalyzer, analyze, detectFrameworks, detectBugs, detectConsoleLogs, detectRoutes, buildStructureMap, renderSummary, setText, renderFrameworks, renderBugs, labelBugType, setBugFilter, renderConsoleLogs, renderRoutes, renderRoutesPanel, routeCardHTML, setRouteFilter.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 83 — `js/98-plano.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/05-plano.js`, 717 linhas)

```text
Crie js/98-plano.js. Ele faz: js/05-plano.js.
No app original ele tinha estas funções/partes: Planner, setPlanType, toggleSection, setProgress, hideProgress, tick, generate, genOverview, genTech, genStructure, genDeps, row, genRoutes, genBugs, genModules, renderModulesMD, genSteps, genSetupScripts.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 84 — `js/98-05a-markdown.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/05a-markdown.js`, 70 linhas)

```text
Crie js/98-05a-markdown.js. Ele faz: js/05a-markdown.js.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 85 — `js/98-scripts.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/06-scripts.js`, 752 linhas)

```text
Crie js/98-scripts.js. Ele faz: js/06-scripts.js.
No app original ele tinha estas funções/partes: ScriptGen, toggleOpt, setTab, generate, collectDirs, collectKeyFiles, genBAT, genSH, genPS1, genMakefile, dirs_for_make, buildPackageJSON, buildGitignore, buildEnvExample, renderScript, highlightScript.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 86 — `js/98-06b-scripts-fim.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/06b-scripts-fim.js`, 188 linhas)

```text
Crie js/98-06b-scripts-fim.js. Ele faz: js/06b-scripts-fim.js.
No app original ele tinha estas funções/partes: patchScriptGen, highlightScript, copyScript, downloadBAT, downloadSH, downloadPS1, downloadMakefile, downloadAll, _dl.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 87 — `js/98-terminal.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/07-terminal.js`, 784 linhas)

```text
Crie js/98-terminal.js. Ele faz: js/07-terminal.js.
No app original ele tinha estas funções/partes: Terminal, initEnv, handleKey, runInput, runCmd, cmdHelp, cmdClear, cmdLs, cmdPwd, cmdCd, cmdCat, cmdEcho, cmdNode, cmdNpm, cmdNpx, cmdGit, cmdEnv, cmdWhoami.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 88 — `js/98-07a-busca-npm.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/07a-busca-npm.js`, 168 linhas)

```text
Crie js/98-07a-busca-npm.js. Ele faz: js/07a-busca-npm.js.
No app original ele tinha estas funções/partes: NpmSearch, search, renderResults, translateDesc, install, setupLiveSearch.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 89 — `js/98-exportar.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/08-exportar.js`, 774 linhas)

```text
Crie js/98-exportar.js. Ele faz: js/08-exportar.js.
No app original ele tinha estas funções/partes: Exporter, updateSummary, setProgress, hideProgress, tick, addHistory, renderHistory, exportPlan, copyPlan, exportBugs, copyBugs, exportDeps, exportDepsJSON, copyDeps, exportRoutes, exportRoutesJSON, copyRoutes, exportStructure.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 90 — `js/98-integracao.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/09-integracao.js`, 653 linhas)

```text
Crie js/98-integracao.js. Ele faz: js/09-integracao.js.
No app original ele tinha estas funções/partes: Integration, init, updateClock, updateStatusBar, setupKeyboardShortcuts, setupGlobalDrop, showDropOverlay, hideDropOverlay, setupStateWatcher, onStateChange, markFlowDone, updateWelcomeFlow, updateBugBadge, patchShellToast, showToast, closeToast, patchShellBadges, patchShellNavigate.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 91 — `js/98-celular.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/10-celular.js`, 20 linhas)

```text
Crie js/98-celular.js. Ele faz: js/10-celular.js.
No app original ele tinha estas funções/partes: celular, alternar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 92 — `js/98-lab-base.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/11-lab-base.js`, 149 linhas)

```text
Crie js/98-lab-base.js. Ele faz: js/11-lab-base.js.
No app original ele tinha estas funções/partes: ehBinario, arquivos, binarios, lista, tipo, pasta, normalizar, raizComum, resolver, raizDoArquivo, resolverApelido, achar, tem, nomePacote, referencias, add, refsJS, mapa.
O original usava as bibliotecas x: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 93 — `js/98-lab-mapa.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/12-lab-mapa.js`, 148 linhas)

```text
Crie js/98-lab-mapa.js. Ele faz: js/12-lab-mapa.js.
No app original ele tinha estas funções/partes: tela, listar, detalhe, link, arvore, extrair, mermaid, relatorio, verCodigo, desmontar, previa, pesquisar, ver.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 94 — `js/98-lab-previa.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/13-lab-previa.js`, 288 linhas)

```text
Crie js/98-lab-previa.js. Ele faz: js/13-lab-previa.js.
No app original ele tinha estas funções/partes: pegarConversor, temJSX, urlPacote, blobURL, urlBinario, urlDe, prepararJS, reescreverImports, ehTailwindCSS, prepararCSS, montarPagina, candidatos, tela, listarExtras, mostrarLog, mostrarConsole, rodar, rodarColado.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 95 — `js/98-lab-pesquisa.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/14-lab-pesquisa.js`, 160 linhas)

```text
Crie js/98-lab-pesquisa.js. Ele faz: js/14-lab-pesquisa.js.
No app original ele tinha estas funções/partes: mil, json, enc, semInternet, dados, pesquisar, info, cdn, comparar, col, linha, alternativas, substitutos, ajuda.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 96 — `js/98-lab-comparar.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/15-lab-comparar.js`, 208 linhas)

```text
Crie js/98-lab-comparar.js. Ele faz: js/15-lab-comparar.js.
No app original ele tinha estas funções/partes: diff, norm, trechos, htmlDiff, mdDiff, tela, opcoes, entrada, mostrar, arquivos, colados, semTopo, projetos, textoMD, baixarMD, copiarMD.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 97 — `js/98-15a-tar.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/15a-tar.js`, 45 linhas)

```text
Crie js/98-15a-tar.js. Ele faz: js/15a-tar.js.
No app original ele tinha estas funções/partes: ehTar, descompactar, texto, octal, abrir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 98 — `js/98-lab-ferramentas.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/16-lab-ferramentas.js`, 82 linhas)

```text
Crie js/98-lab-ferramentas.js. Ele faz: js/16-lab-ferramentas.js.
No app original ele tinha estas funções/partes: bytes, tela, cartao, achar, abrirAqui, telaPropria, kit.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 99 — `js/98-lab-termux.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/17-lab-termux.js`, 379 linhas)

```text
Crie js/98-lab-termux.js. Ele faz: LABORATÓRIO 2 — 17-lab-termux.js · 💻 TERMINAL DE VERDADE (16/11) Trocado pelo terminal ATUAL do Laboratório (o que não cai): ▶ Ligar tudo · 🚀 Rodar · ⏹ Parar · 🦙 Ollama · 🗣 Voz Francisco · 🧰 Verificar e instalar · 🩺 Terminal parado? - No celular: Termux (ttyd ws://127.0.0.1:7681/ws + ponte de arquivos 7683).
No app original ele tinha estas funções/partes: espera, status, pst, carregarScript, carregarCss, prepararTela, escreverTela, enviar, tamanho, ligado, conectar, desconectar, copiar, nome, dentro, responder, corpo, andar.
O original usava as bibliotecas http, fs, path, os: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: ../../../ai-studio/kits/voz-francisco.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 100 — `js/98-lab-desmontar.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/18-lab-desmontar.js`, 462 linhas)

```text
Crie js/98-lab-desmontar.js. Ele faz: js/18-lab-desmontar.js.
No app original ele tinha estas funções/partes: comPonte, explicar, lerJS, ehBiblioteca, nomesDoTopo, analisar, linhaDe, slug, picar, pad, nomeDoPedaco, dividirScript, secaoDe, pedaco, agrupar, rodarEm, ouvir, plano.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 101 — `js/98-base.js` (era `app/ferramentas/laboratorio-projetos/js/00-base.js`, 28 linhas)

```text
Crie js/98-base.js. Ele faz: Laboratório — 00-base.js: peças comuns (LB).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 102 — `js/98-banco.js` (era `app/ferramentas/laboratorio-projetos/js/10-banco.js`, 25 linhas)

```text
Crie js/98-banco.js. Ele faz: Laboratório — 10-banco.js: os projetos guardados no aparelho (IndexedDB), cada um SEPARADO e com nome. Projeto = { id, nome, criado, origem, arquivos: { caminho: { t: texto } | { b: tamanho-binário } } }.
No app original ele tinha estas funções/partes: abrir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 103 — `js/98-importar.js` (era `app/ferramentas/laboratorio-projetos/js/20-importar.js`, 65 linhas)

```text
Crie js/98-importar.js. Ele faz: Laboratório — 20-importar.js: traz um projeto (.zip, .tar.gz, pasta, um HTML só, vários arquivos, código colado).
No app original ele tinha estas funções/partes: decodificar, registro, semTopo, lerTar, str, deCompactado, guardar, nomeSem.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 104 — `js/98-analise.js` (era `app/ferramentas/laboratorio-projetos/js/30-analise.js`, 178 linhas)

```text
Crie js/98-analise.js. Ele faz: Laboratório — 30-analise.js: lê o projeto INTEIRO (vários arquivos ou um HTML só) e descobre: os arquivos, como cada página carrega, as funções (o que fazem, quem chama quem), as ligações entre arquivos, dependências, rotas, e os problemas. O "motor" das funções é o do 🔪 Desmontar.
No app original ele tinha estas funções/partes: explicar, tipoArq, ehBiblioteca, linhaDe, lerJS, analisarCodigo, importsPorTexto, resolver, tenta, prob, tem.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 105 — `js/98-plano.js` (era `app/ferramentas/laboratorio-projetos/js/40-plano.js`, 93 linhas)

```text
Crie js/98-plano.js. Ele faz: Laboratório — 40-plano.js: o PLANO MACRO do projeto, em .md (para ler aqui e para levar para a IA).
No app original ele tinha estas funções/partes: arvore, andar, inl, cel.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 106 — `js/98-comparar.js` (era `app/ferramentas/laboratorio-projetos/js/50-comparar.js`, 119 linhas)

```text
Crie js/98-comparar.js. Ele faz: Laboratório — 50-comparar.js: ⚖️ A (o que funciona) × B (o que não funciona), lado a lado. Mostra arquivos novos/sumidos/mudados, as funções que mudaram e os problemas que só existem em B.
No app original ele tinha estas funções/partes: diff, norm, ladoAlado, lin, chave, linhaF.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 107 — `js/98-ferramentas.js` (era `app/ferramentas/laboratorio-projetos/js/60-ferramentas.js`, 176 linhas)

```text
Crie js/98-ferramentas.js. Ele faz: Laboratório — 60-ferramentas.js: 🧰 AS SUAS FERRAMENTAS NUM LUGAR SÓ. Cada ferramenta é um HTML que funciona sozinho (pasta ferramentas/). Abre aqui dentro e continua guardando os próprios dados. "↗ Tela própria" abre numa aba só dela.
No app original ele tinha estas funções/partes: achar, cartao, tela, abrir, podeMandar, zipDoProjeto, soltos, tipo, mandar, encaixar, PCx, botaoRodar, rodar, kit.
Ele chamava estes endereços: kits/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 108 — `js/98-ia.js` (era `app/ferramentas/laboratorio-projetos/js/70-ia.js`, 63 linhas)

```text
Crie js/98-ia.js. Ele faz: Laboratório — 70-ia.js: 🤖 IA — o MEU CHAT aqui dentro (chat livre, do jeito da última versão): as suas chaves (Gemini, Groq, OpenRouter…), o 🦙 Ollama sozinho quando estiver ligado, voz natural, memória, internet e fotos. Os botões 📎 colocam na caixa do chat o PLANO do projeto, a MEMÓRIA dele, a COMPARAÇÃO A × B.
No app original ele tinha estas funções/partes: quadro, mandar, esconderChaves, colar, tela, pintarNome, acao, pintar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 109 — `js/98-memoria.js` (era `app/ferramentas/laboratorio-projetos/js/75-memoria.js`, 56 linhas)

```text
Crie js/98-memoria.js. Ele faz: Laboratório — 75-memoria.js: 📒 MEMÓRIA — o caderno de cada projeto (e um caderno geral). O que é o projeto, o que já funciona, o que falta, as decisões e os erros já resolvidos. Salva sozinho enquanto você escreve (fica guardado neste aparelho, neste navegador). 📎 manda para a 🤖 IA junto com a pergunta, para ela não se perder.
No app original ele tinha estas funções/partes: chave, ler, gravar, idAtual, tela.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 110 — `js/98-terminal.js` (era `app/ferramentas/laboratorio-projetos/js/80-terminal.js`, 376 linhas)

```text
Crie js/98-terminal.js. Ele faz: Laboratório — 80-terminal.js: 💻 TERMINAL DE VERDADE — com a MESMA lógica do Mini SK (a que não cai): 📱 TERMUX (celular): conecta no ttyd (ws://127.0.0.1:7681/ws), religa sozinho se cair, e liga a ponte de arquivos em PEDACINHOS (antes ia numa linha gigante e o Termux derrubava a conexão); se a ponte cair, religa sozinha. Instala o Node sozinho na 1ª vez.
No app original ele tinha estas funções/partes: espera, status, pst, carregarScript, carregarCss, prepararTela, escreverTela, enviar, tamanho, ligado, conectar, desconectar, copiar, nome, dentro, responder, corpo, andar.
O original usava as bibliotecas http, fs, path, os: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: ../ai-studio/kits/voz-francisco.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 111 — `js/98-lab-ponte.js` (era `app/ferramentas/laboratorio-projetos/js/90-lab-ponte.js`, 49 linhas)

```text
Crie js/98-lab-ponte.js. Ele faz: Laboratório — 90-lab-ponte.js: a "tomada" que deixa as ferramentas do Laboratório ANTIGO (19/10) — 🔪 Desmontar, 🗺️ Mapa e 🧪 Prévia de vários arquivos — funcionarem aqui dentro, sem mexer nelas. Elas pediam um "Shell" (o miolo do app antigo). Aqui o Shell é de mentirinha e conversa com o LB.
No app original ele tinha estas funções/partes: arquivosDoAtual, criarProjeto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 112 — `js/98-lab-base.js` (era `app/ferramentas/laboratorio-projetos/js/91-lab-base.js`, 146 linhas)

```text
Crie js/98-lab-base.js. Ele faz: 91-lab-base.js (veio do Laboratório antigo) — o que ele entende como "um arquivo chama o outro": - HTML:  <script src>, <link href>, <img src>, <iframe src>, <a href="x.html"> - JS/TS: import … from 'x', import('x'), require('x'), export … from 'x' - CSS:   @import 'x', url(x).
No app original ele tinha estas funções/partes: ehBinario, arquivos, binarios, lista, tipo, pasta, normalizar, raizComum, resolver, raizDoArquivo, resolverApelido, achar, tem, nomePacote, referencias, add, refsJS, mapa.
O original usava as bibliotecas x: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 113 — `js/98-lab-mapa.js` (era `app/ferramentas/laboratorio-projetos/js/92-lab-mapa.js`, 149 linhas)

```text
Crie js/98-lab-mapa.js. Ele faz: js/12-lab-mapa.js.
No app original ele tinha estas funções/partes: tela, listar, detalhe, link, arvore, extrair, mermaid, relatorio, verCodigo, desmontar, previa, pesquisar, ver.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 114 — `js/98-lab-previa.js` (era `app/ferramentas/laboratorio-projetos/js/93-lab-previa.js`, 289 linhas)

```text
Crie js/98-lab-previa.js. Ele faz: js/13-lab-previa.js.
No app original ele tinha estas funções/partes: pegarConversor, temJSX, urlPacote, blobURL, urlBinario, urlDe, prepararJS, reescreverImports, ehTailwindCSS, prepararCSS, montarPagina, candidatos, tela, listarExtras, mostrarLog, mostrarConsole, rodar, rodarColado.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 115 — `js/98-lab-desmontar.js` (era `app/ferramentas/laboratorio-projetos/js/94-lab-desmontar.js`, 463 linhas)

```text
Crie js/98-lab-desmontar.js. Ele faz: js/18-lab-desmontar.js.
No app original ele tinha estas funções/partes: comPonte, explicar, lerJS, ehBiblioteca, nomesDoTopo, analisar, linhaDe, slug, picar, pad, nomeDoPedaco, dividirScript, secaoDe, pedaco, agrupar, rodarEm, ouvir, plano.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 116 — `js/98-fatiador.js` (era `app/ferramentas/laboratorio-projetos/js/95-fatiador.js`, 598 linhas)

```text
Crie js/98-fatiador.js. Ele faz: Laboratório — 95-fatiador.js: ✂️ FATIADOR INTELIGENTE Pega um arquivo grande (HTML, JS, TS, TSX, JSX, CSS, Python, MD) e corta em FATIAS do tamanho que você escolher (50 a 500 linhas), SEM cortar no meio de uma função: ele só corta entre um bloco e outro (a leitura dos blocos é a mesma do Fatiador do Mini SK, que sabe pular textos, comentários e regex).
No app original ele tinha estas funções/partes: lineStates, nameOfJs, splitByStarts, pullComments, splitJs, tryBase, short, splitCss, splitPy, splitMd, splitPlain, splitHtml, push, langOf, slice, rejoin, cerca, porDentro.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 117 — `js/98-recuperar.js` (era `app/ferramentas/laboratorio-projetos/js/96-recuperar.js`, 178 linhas)

```text
Crie js/98-recuperar.js. Ele faz: Laboratório — 96-recuperar.js: ♻️ RECUPERADOR DE BACKUP Abre os backups .json dos seus apps antigos (Exportar Backup, LocalStorage, playground, Iara, SK Editor, AI Code Studio…) e o snippets.csv da Replit, ACHA os códigos, páginas e conversas guardados lá dentro e transforma em ARQUIVOS de verdade: vira projeto do Laboratório, .zip ou .md.
No app original ele tinha estas funções/partes: tirarSegredos, pareceCodigo, tipoDe, limpo, ehB64, deB64, talvezJSON, add, conversaMD, nomeDe, textoDe, linhaSecreta, andar, lerCSV, recuperar, tela, mostrar, pintar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 118 — `js/98-96e-editar.js` (era `app/ferramentas/laboratorio-projetos/js/96e-editar.js`, 89 linhas)

```text
Crie js/98-96e-editar.js. Ele faz: Laboratório — 96e-editar.js: ✏️ EDITAR (04/12) O que faltava para CONSERTAR sozinho: abrir qualquer arquivo do projeto, mudar, salvar, procurar e trocar em TODOS os arquivos, criar/renomear/apagar arquivo, ver na 🧪 Prévia e BAIXAR O PROJETO CONSERTADO (.zip).
No app original ele tinha estas funções/partes: proj, textos, salvarProjeto, tela, pintarLista, abrir, achar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 119 — `js/98-96f-ponte-studio.js` (era `app/ferramentas/laboratorio-projetos/js/96f-ponte-studio.js`, 21 linhas)

```text
Crie js/98-96f-ponte-studio.js. Ele faz: Laboratório — 96f-ponte-studio.js (04/12-C) Deixa o 💬 AI Studio (aba 🤖 IA) pegar o PROJETO ESCOLHIDO aqui em cima, do mesmo jeito que pega o do Caça-Bug: no código, 📦 Projeto → "📁 O projeto em uso". Só texto vai (o Laboratório não guarda imagens, só o tamanho delas).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 120 — `js/98-96g-repo.js` (era `app/ferramentas/laboratorio-projetos/js/96g-repo.js`, 19 linhas)

```text
Crie js/98-96g-repo.js. Ele faz: Laboratório — 96g-repo.js (05/12): ☁️ o repositório do GitHub como banco (SK_REPO). ⬆ manda o PROJETO ESCOLHIDO (.zip dos arquivos de texto); 📋 só a lista; ⬇ traz o que escolher e vira projeto aqui.
No app original ele tinha estas funções/partes: dia.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 121 — `js/98-brincar.js` (era `app/ferramentas/laboratorio-projetos/js/97-brincar.js`, 249 linhas)

```text
Crie js/98-brincar.js. Ele faz: Laboratório — 97-brincar.js: 🧸 BRINCAR (o laboratório de brinquedo, para APRENDER) 📥 Caixa: joga todos os seus códigos (arquivos, .zip, backups .json/.csv, o projeto escolhido) num lugar só. 🔁 Repetidos: acha os iguais e os QUASE iguais (versão 1, versão 2…) e marca ⭐ a mais completa. "Ficar só com a ⭐" manda as outras para a pasta lixeira/ da caixa — nada é apagado.
No app original ele tinha estas funções/partes: caixa, brinquedos, nomeCurto, limpo, ICONE, normal, guardar, familias, raiz, tri, simCurto, sim, ext, comoPagina, esc, tomada, injetar, memoriaDe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 122 — `js/98-combinar.js` (era `app/ferramentas/laboratorio-projetos/js/98-combinar.js`, 218 linhas)

```text
Crie js/98-combinar.js. Ele faz: Laboratório — 98-combinar.js: 🧬 COMBINAR — pegar pedaços de códigos diferentes e montar um código novo. 1) Ele lê TODOS os seus projetos do Laboratório (inclusive o que o 🔪 Desmontar e o ✂️ Fatiador separaram) e lista cada pedaço: funções, variáveis, classes — com o que cada um faz, o que ele USA e de quais elementos da tela (ids) ele precisa.
No app original ele tinha estas funções/partes: parse, nomesDoPadrao, usos, andar, explicar, idsUsados, scriptsDe, lerTudo, NAVEGADOR, resolver, fichaMD, linha, htmlDosProjetos, montar, tela, ler, pintar, pintarCesta.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 123 — `js/98-98w-desembrulhar.js` (era `app/ferramentas/laboratorio-projetos/js/98w-desembrulhar.js`, 127 linhas)

```text
Crie js/98-98w-desembrulhar.js. Ele faz: Laboratório — 98w-desembrulhar.js: 📦 DESEMBRULHAR — tira de volta os códigos HTML que um "montador" guardou DENTRO de um HTML só (cada um virava uma aba). Serve para recuperar ferramentas que você só tem nesse formato juntado (o original separado se perdeu). Procura em todo lugar onde um montador costuma esconder:.
No app original ele tinha estas funções/partes: ehHTML, pareceB64, deB64, tituloDe, procurarNoJS, andar, procurar, rec, desembrulhar, add, tela, rodar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 124 — `js/98-98x-raiox.js` (era `app/ferramentas/laboratorio-projetos/js/98x-raiox.js`, 236 linhas)

```text
Crie js/98-98x-raiox.js. Ele faz: Laboratório — 98x-raiox.js: 🔍 RAIO-X DE APK e de .EXE (e de zip de projeto) Abre um .apk (ou .zip/.aab) SEM instalar, olha por dentro e faz um RELATÓRIO em português: - que tipo de app é (Capacitor, Cordova, React Native, Flutter, site embrulhado…); - se ele só abre um SITE da internet (server.url) — aí "funciona sem servidor" porque usa o servidor de lá;.
No app original ele tinha estas funções/partes: mascara, examinar, tam, tem, inflar, textoAscii, examinarExe, busca, temTexto, tela, mostrar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 125 — `js/98-98x2-raiox-mais.js` (era `app/ferramentas/laboratorio-projetos/js/98x2-raiox-mais.js`, 190 linhas)

```text
Crie js/98-98x2-raiox-mais.js. Ele faz: Laboratório — 98x2-raiox-mais.js: 🔍 RAIO-X, parte 2 (17/11) — tirar informação de BUILD e de APK O build (a pasta dist, ou a tela dentro do APK) vem "embolado": tudo espremido numa linha só, às vezes num arquivo, às vezes em 50. Mesmo assim dá para tirar muita coisa: 📖 Frases em português — os textos da tela, as mensagens de erro e de aviso (ficam legíveis no build).
No app original ele tinha estas funções/partes: literais, pareceClasse, frasesDe, promptsDe, limparCaminho, originaisDe, desembolar, ind, quebrou, analisar, andar, conjunto, dif, comparar, bloco.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 126 — `js/98-98y-grupos.js` (era `app/ferramentas/laboratorio-projetos/js/98y-grupos.js`, 154 linhas)

```text
Crie js/98-98y-grupos.js. Ele faz: Laboratório — 98y-grupos.js: 🧩 GRUPOS — seus códigos HTML trabalhando JUNTOS (a ideia do Caça-Bug, sem montar.py). - Crie um grupo (ex.: 🧹 Limpeza, 💾 Backup, ⚖️ Comparação) e ponha nele os seus códigos .html. - Cada grupo tem uma 🧺 MESA: os arquivos que circulam entre os códigos. - 📤 ENTREGAR: pega um arquivo da mesa e coloca DENTRO do código, como se você tivesse tocado em.
No app original ele tinha estas funções/partes: grupos, grupo, ferramentas, mesa, nomeLimpo, ehTexto, salvar, cap, pega, comTomada, arquivoDaMesa, quadro, entregar, colarTexto, relatorio, tela, clique, pintar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 127 — `js/98-98z-navegar.js` (era `app/ferramentas/laboratorio-projetos/js/98z-navegar.js`, 31 linhas)

```text
Crie js/98-98z-navegar.js. Ele faz: Laboratório — 98z-navegar.js: barrinha NO TOPO (ao lado da versão) com ⬅ voltar · ➡ avançar (entre as abas que você abriu) e 🔍− 🔍+ (diminuir/aumentar a tela inteira). O tamanho escolhido fica guardado neste aparelho.
No app original ele tinha estas funções/partes: aplicar, pintar, montar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 128 — `js/98-sk-repo.js` (era `app/ferramentas/laboratorio-projetos/js/sk-repo.js`, 90 linhas)

```text
Crie js/98-sk-repo.js. Ele faz: ☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12) Igual ao da Replit: você põe o token do GitHub UMA vez, e: • ⬆ Mandar: guarda uma cópia (backup ou projeto) num repositório PRIVADO seu (sk-dados), numa pasta por app; • 📋 A lista: aparece só o NOME, o tamanho — nada é baixado, nada fica guardado no aparelho;.
No app original ele tinha estas funções/partes: ler, gravar, esc, tam, repoPronto, b64, mandar, listar, trazer, apagar, instalar, painel, pintar, msg, lista.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 129 — `js/98-tema.js` (era `app/ferramentas/laboratorio-projetos/js/tema.js`, 44 linhas)

```text
Crie js/98-tema.js. Ele faz: 🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os apps do Maikon. Escuro (o de sempre) · Claro · Alto contraste (letra bem branca no preto) · Papel (sépia, cansa menos a vista). Cada app diz quais são as cores dele (window.TEMA_APP) e onde fica o botão 🎨. Fica guardado neste aparelho. Não muda nada do projeto, só as cores da tela.
No app original ele tinha estas funções/partes: ler, aplicar, menu, fora, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 130 — `js/98-juntar.js` (era `app/ferramentas/laboratorio-projetos/kits/juntar.py`, 67 linhas)

```text
Crie js/98-juntar.js. Ele faz: -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: juntar, ler, css, img.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 131 — `js/98-kit-replit.js` (era `app/ferramentas/laboratorio-projetos/kits/kit-replit.cjs`, 168 linhas)

```text
Crie js/98-kit-replit.js. Ele faz: !/usr/bin/env node.
No app original ele tinha estas funções/partes: data, humano, rel, listar, lerJSON, examinar, TAB, crc32, criarZip, escreve, relatorio, pacoteLimpo, pacoteMontados, montarUm, pergunta.
O original usava as bibliotecas fs, path, zlib, readline, child_process: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 132 — `js/98-organizar.js` (era `app/ferramentas/laboratorio-projetos/kits/organizar.py`, 466 linhas)

```text
Crie js/98-organizar.js. Ele faz: -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: tipo_de, humano, onde, prioridade, ler_log, gravar_log, dentro, mover, resumo_hash, examinar, separar, arrumar_download, desfazer, revisar_info, apagar_copias, Pagina, log_message, responder.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 133 — `js/98-ferramentas.js` (era `app/ferramentas/laboratorio-projetos/kits/receita-montar/js/40-ferramentas.js`, 136 linhas)

```text
Crie js/98-ferramentas.js. Ele faz: Caça-Bug — 40-ferramentas.js Abre cada ferramenta (Cirurgião, Projeto Lab, Triagem, Perito…) DENTRO do app, sem mexer no jeito delas funcionarem: - entrega o projeto ativo automaticamente (não precisa importar de novo);.
No app original ele tinha estas funções/partes: REG, baixar, tenta, comKit, lista, porId, esperarHub, olha, criarFrame, noFrame, alimentar, abrir, abrirComparacao, guardarRelatorio, montarLista.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 134 — `js/98-montar.js` (era `app/ferramentas/laboratorio-projetos/kits/receita-montar/montar.py`, 93 linhas)

```text
Crie js/98-montar.js. Ele faz: -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: ler, no_fim_do_body, main.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 135 — `js/98-servir.js` (era `app/ferramentas/laboratorio-projetos/kits/servir.py`, 119 linhas)

```text
Crie js/98-servir.js. Ele faz: -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: achar_site, porta_da_pasta, abrir_janela, main, Pagina, __init__, send_head, end_headers, log_message.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 136 — `js/98-voz-francisco.js` (era `app/ferramentas/laboratorio-projetos/kits/voz-francisco.py`, 134 linhas)

```text
Crie js/98-voz-francisco.js. Ele faz: !/usr/bin/env python3 -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: _listar, _falar, Voz, _cabecalhos, do_OPTIONS, _json, _pedido, do_GET, do_POST, _tratar, log_message.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 137 — `js/98-base.js` (era `app/ferramentas/navegador-sk/js/00-base.js`, 39 linhas)

```text
Crie js/98-base.js. Ele faz: Navegador SK — 00-base.js: peças comuns.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 138 — `js/98-busca.js` (era `app/ferramentas/navegador-sk/js/10-busca.js`, 69 linhas)

```text
Crie js/98-busca.js. Ele faz: Navegador SK — 10-busca.js: busca o site. No APK: direto (o Android não tem o bloqueio do navegador). No navegador: tenta direto e depois a CASCATA de proxies grátis (a mesma do extrator do Gemini, que funciona): AllOrigins → corsproxy.io → CodeTabs → AllOrigins (cru). Último recurso: leitor r.jina.ai (só o texto).
No app original ele tinha estas funções/partes: comTempo, pareceHtml, lerTexto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 139 — `js/98-traducao.js` (era `app/ferramentas/navegador-sk/js/20-traducao.js`, 47 linhas)

```text
Crie js/98-traducao.js. Ele faz: Navegador SK — 20-traducao.js: traduz para o português, de graça (tradutor do Google), mantendo a página.
No app original ele tinha estas funções/partes: tradTexto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 140 — `js/98-leitura.js` (era `app/ferramentas/navegador-sk/js/30-leitura.js`, 35 linhas)

```text
Crie js/98-leitura.js. Ele faz: Navegador SK — 30-leitura.js: tira só o texto principal da página (modo leitura).
No app original ele tinha estas funções/partes: limpa.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 141 — `js/98-pagina.js` (era `app/ferramentas/navegador-sk/js/40-pagina.js`, 120 linhas)

```text
Crie js/98-pagina.js. Ele faz: Navegador SK — 40-pagina.js: mostra o site aqui dentro (🌐 Página) ou só o texto (📖 Leitura), com tradução.
No app original ele tinha estas funções/partes: modo, traduzir, linkReal, montarPagina, montarLeitura, mostrar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 142 — `js/98-guardar.js` (era `app/ferramentas/navegador-sk/js/50-guardar.js`, 78 linhas)

```text
Crie js/98-guardar.js. Ele faz: Navegador SK — 50-guardar.js: favoritos, histórico, páginas guardadas e o menu ⋮.
No app original ele tinha estas funções/partes: favs, pintarFavs, textoAtual, titulo, precisa.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 143 — `js/98-inicio.js` (era `app/ferramentas/navegador-sk/js/90-inicio.js`, 22 linhas)

```text
Crie js/98-inicio.js. Ele faz: Navegador SK — 90-inicio.js: liga os botões e reabre a última página (sem sumir nada).
No app original ele tinha estas funções/partes: pintarModo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 144 — `js/98-faxina.js` (era `electron/faxina.cjs`, 153 linhas)

```text
Crie js/98-faxina.js. Ele faz: 🧹 Faxina do computador — SK Jurídico para PC (27/11-X) Tudo em Node, dentro do programa (sem .bat e sem PowerShell). - analisar: espaço livre e o que mais ocupa nas pastas do usuário - repetidos: acha arquivos com o MESMO conteúdo (fica sempre 1 cópia, a mais antiga) e instaladores velhos.
No app original ele tinha estas funções/partes: PASTAS, log, livre, andar, hash, analisar, repetidos, lerIndice, mover, quarentena, devolver, esvaziar, temporarios, backup, fazer, ips, celular.
O original usava as bibliotecas http, fs, path, os, crypto: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: /api/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 145 — `js/98-ponte.js` (era `electron/ponte.cjs`, 81 linhas)

```text
Crie js/98-ponte.js. Ele faz: Ponte de arquivos do Mini SK — no PC, o próprio programa liga (no celular, roda no Termux). Leva o projeto da árvore para ~/minisk/NOME e traz de volta o que o terminal criou (dist, arquivos novos…). Só o próprio celular enxerga (127.0.0.1) e só quem tem o código entra.
No app original ele tinha estas funções/partes: nomeProj, dentro, responder, corpo, andar.
O original usava as bibliotecas http, fs, path, os: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 146 — `js/98-terminal.js` (era `electron/terminal.cjs`, 98 linhas)

```text
Crie js/98-terminal.js. Ele faz: Terminal do computador para o Mini SK — fala o mesmo "idioma" do ttyd (o do Termux), então o painel 📱/💻 do Mini SK funciona sem mudar nada. Cada linha que você digita roda como um comando (cmd no Windows). Ctrl+C para o comando que está rodando. "cd" muda de pasta.
No app original ele tinha estas funções/partes: matar, iniciarTerminal, mandar, curto, prompt, trocarLinha, parar, expandir, rodar, tecla.
O original usava as bibliotecas ws, child_process, path, fs, os: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 147 — `js/98-saude.js` (era `electron/saude.cjs`, 159 linhas)

```text
Crie js/98-saude.js. Ele faz: 🩺 Saúde do computador — para o Mini SK para PC. Mostra, em português simples: espaço nos discos, memória, o que está usando as portas, as peças instaladas (Node, npm, Git, Ollama), o tamanho das pastas do Mini SK e o que dá para limpar. Também faz cópia de segurança (backup) dos projetos para outra pasta / HD externo.
No app original ele tinha estas funções/partes: rodar, tamanho, discos, nomesDosProgramas, portas, versao, analisar, apagarConteudo, limpar, backup, fecharPrograma.
O original usava as bibliotecas child_process, os, fs, path: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 148 — `js/98-voz.js` (era `electron/voz.cjs`, 85 linhas)

```text
Crie js/98-voz.js. Ele faz: 🗣 voz.cjs — a voz Francisco GRÁTIS, já DENTRO do programa do PC (não precisa de Python). Liga sozinha junto com o programa, em http://127.0.0.1:7790 — o mesmo endereço do voz-francisco.py, então os apps (Meu Chat, Assistente Jurídico…) usam igualzinho: ⚙️ → Voz → 🗣 Francisco. Usa a voz do Microsoft Edge (pacote msedge-tts). Precisa de internet. Só aceita pedidos deste PC.
No app original ele tinha estas funções/partes: umAudio, falar, vozes, cabecalhos, json, ligar.
O original usava as bibliotecas http, msedge-tts: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 149 — `js/98-preload-nav.js` (era `electron/preload-nav.cjs`, 4 linhas)

```text
Crie js/98-preload-nav.js. Ele faz: 🌐 o Navegador do Mini SK só pode pedir uma coisa ao programa: abrir a página no navegador do Windows.
O original usava as bibliotecas electron: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 150 — `js/98-preload.js` (era `electron/preload.cjs`, 6 linhas)

```text
Crie js/98-preload.js. Ele faz: Conta para o Mini SK que ele está no PC (terminal e ponte já ligados pelo programa).
No app original ele tinha estas funções/partes: arg.
O original usava as bibliotecas electron: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 151 — `js/98-raiox-projetos.js` (era `app/ferramentas/cacabug/ferramentas/raiox-projetos.js`, 3 linhas)

```text
Crie js/98-raiox-projetos.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Raio-X de Projetos (1).html.
No app original ele tinha estas funções/partes: extOf, isTextPath, stripRoot, newProject, addFile, countLines, projectFromZip, projectFromFolder, projectFromObject, isMap, isMinified, isBuildPath, scan, snippetAt, maskSecret, stripJsonComments, parseJsonLoose, dirOf.
O original usava as bibliotecas @neondatabase/serverless, express, @workspace/db, mammoth, react, vite, path, @replit/vite-plugin-runtime-error-modal: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas GET /api/ementas, POST /api/ementas, POST /api/documentos, POST /api/importar, POST /api/ai/stream. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Ele chamava estes endereços: /api/documentos, /api/ementas/${id}, /api/export/docx, /api/ai/stream. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 152 — `js/98-dividir-juntar.js` (era `app/ferramentas/ai-studio/ferramentas/dividir-juntar.html`, 1 linhas)

```text
Crie js/98-dividir-juntar.js. Ele faz: Mesa: Divisor-22.html + Juntador-2.html.
No app original ele tinha estas funções/partes: processarArquivo, processarZip, dividir, dividirEmSecoes, renderPartes, selecionarParte, mudarTab, atualizarVisual, baixarParte, baixarParteId, baixarTudo, baixarIndice, copiarParte, lerTexto, addLog, limparTudo, formatBytes, escapeHtml.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 153 — `js/98-gerenciador-chaves.js` (era `app/ferramentas/ai-studio/ferramentas/gerenciador-chaves.html`, 198 linhas)

```text
Crie js/98-gerenciador-chaves.js. Ele faz: Gerenciador de Chaves — 🔑 Gerenciador de Chaves 27/11.
No app original ele tinha estas funções/partes: aviso, b64, de64, chaveDe, ler, gravar, abrir, inicio, esconder, nomeTipo, pintar, limpar, buscar, testar, hoje, baixar.
Ele chamava estes endereços: http://127.0.0.1:, https://corsproxy.io/?. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 154 — `js/98-imagem.js` (era `app/ferramentas/ai-studio/ferramentas/imagem.html`, 1 linhas)

```text
Crie js/98-imagem.js. Ele faz: Mesa: Medidor-de-Imagem.html + Preparador-pprinfs.html + Conversor-1.html.
No app original ele tinha estas funções/partes: fmt, caber, gemini, claude, openai, abrirImagem, versao, linhas, pintar, trocarAba, adicionarImagens, soltarArquivos, atualizarGrade, removerImagem, limparImagens, gerarMosaico, baixarMosaico, copiarMosaicoBase64.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 155 — `js/98-leitor-backup.js` (era `app/ferramentas/ai-studio/ferramentas/leitor-backup.html`, 1262 linhas)

```text
Crie js/98-leitor-backup.js. Ele faz: 📂 Leitor Universal de Arquivos — Leitor Universal de Arquivos.
No app original ele tinha estas funções/partes: processFile, detectFormat, renderAll, renderAIStudio, renderMsg, renderChatGPT, renderMessages, renderGenericJSON, renderText, renderRaw, showTab, toggleConv, resetApp, esc, escJS, fmtDate, formatBytes, infoBox.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 156 — `js/98-markdown.js` (era `app/ferramentas/ai-studio/ferramentas/markdown.html`, 778 linhas)

```text
Crie js/98-markdown.js. Ele faz: Visualizador de Markdown — Visualizador de Markdown.
No app original ele tinha estas funções/partes: loadFile, readFile, render, buildTOC, bindCodeCopies, copySection, copySectionMD, extractText, extractMarkdownSection, exportHTML, toggleSearch, clearSearch, doSearch, walkAndHighlight, searchKey, toggleTOC, escapeHTML, escapeAttr.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 157 — `js/98-ai-studio.js` (era `app/ferramentas/ai-studio/index.html`, 1929 linhas)

```text
Crie js/98-ai-studio.js. Ele faz: AI Studio PC — Título.
No app original ele tinha estas funções/partes: est, uid, isMobile, escapeHtml, copyText, activeConv, MODULE_Storage, pacote, idb, salvarIdb, lerIdb, marcarSalvo, save, carregarIdb, saveSoon, load, aplicar, normMemory.
Ele usa o que já foi criado em: js/91-segredos.js, js/30-pc-extras.js, js/25-pc-acoes.js, js/70-zip-indice.js, js/35-ponte-pai.js, js/45-rodar-projeto.js, js/15-editor-projeto.js, js/10-economico.js, js/50-saldo-comum.js, js/20-pacotes.js, js/65-voz-conversa.js, js/60-voz-ais.js, js/55-sk-repo.js, js/40-repo-ais.js (pelo APP).
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, http://127.0.0.1:, https://corsproxy.io/?, https://api.anthropic.com/v1/models?limit=100, https://google.serper.dev/search. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 158 — `js/98-banco-neon.js` (era `app/ferramentas/banco-neon.html`, 579 linhas)

```text
Crie js/98-banco-neon.js. Ele faz: Banco de Dados (Neon) — 🗄 Banco de Dados (Neon) v27/11.
No app original ele tinha estas funções/partes: vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown, mostrarModelo, traduzir, listar, grade, cel, nomeSeguro, ver, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 159 — `js/98-cacabug.js` (era `app/ferramentas/cacabug/index.html`, 106 linhas)

```text
Crie js/98-cacabug.js. Ele faz: Caça-Bug.
Ele usa o que já foi criado em: js/98-zip.js, js/98-projeto.js, js/98-cirurgiao.js, js/98-projeto-lab.js, js/94-analisador-universal.js, js/98-triagem.js, js/98-gerador-eas.js, js/98-raiox.js, js/98-desembrulhar.js, js/98-scanner-pro.js, js/92-analisador-corretor.js, js/98-corretor-auto.js, js/97-cirurgiao-juridico.js, js/98-dependencias.js, js/98-mapeador.js, js/98-dissecador.js, js/98-raiox-projetos.js, js/93-analisador-projeto.js, js/98-comparador-versoes.js, js/96-catalogador.js, js/98-raiox-zip.js, js/98-raiox-pacotes.js, js/98-leitor.js, js/98-dividir-juntar.js, js/98-procurar.js, js/98-preparador.js, js/98-pwa.js, js/98-oficina-v4.js, js/95-caca-sql.js, js/98-playground.js, js/98-ferramentas.js, js/98-relatorios.js, js/98-comparar.js, js/98-plano-core.js, js/98-expo-core.js, js/98-organizar-core.js, js/98-organizar.js, js/98-limpo.js, js/98-abrir-github.js, js/98-ia.js, js/98-terminal.js, js/98-tema.js, js/98-janela-pc.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 160 — `js/98-colecionador.js` (era `app/ferramentas/colecionador.html`, 1672 linhas)

```text
Crie js/98-colecionador.js. Ele faz: Colecionador de Comandos.
No app original ele tinha estas funções/partes: req, QR8bitByte, QRBitBuffer, QRPolynomial, QRRSBlock, QRCode, esc, semAcento, uid, toast, ler, salvar, copiar, adivinhar, desenharFiltros, desenhar, cartao, lembrete.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 161 — `js/98-comparador.js` (era `app/ferramentas/comparador.html`, 389 linhas)

```text
Crie js/98-comparador.js. Ele faz: Comparador de Versões — ⚖️ Comparador de Versões.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 162 — `js/98-desmontador-backup.js` (era `app/ferramentas/desmontador-backup.html`, 634 linhas)

```text
Crie js/98-desmontador-backup.js. Ele faz: Restaurador Universal — ♻️ Restaurador Universal v21/11-A.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 163 — `js/98-desmontador-codigo.js` (era `app/ferramentas/desmontador-codigo.html`, 356 linhas)

```text
Crie js/98-desmontador-codigo.js. Ele faz: Laboratório: mudar e desmontar — 🧪 Laboratório: mudar e desmontar.
No app original ele tinha estas funções/partes: esc, texto, frasesJS, pulaTexto, fecha, usaNome, analisar, abrirArquivos, pintarLista, cam, escolherCodigo, renderVista, guardarPasso, mudou, elAtual, lerValores, elDoCaminho, descreve.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 164 — `js/98-estudio-historias.js` (era `app/ferramentas/estudio-historias/index.html`, 222 linhas)

```text
Crie js/98-estudio-historias.js. Ele faz: Estúdio de Histórias.
Ele usa o que já foi criado em: js/98-base.js, js/98-ia.js, js/98-caso.js, js/98-roteiro.js, js/98-som.js, js/98-voz-ia.js, js/98-voz-clonada.js, js/98-voz.js, js/98-musica.js, js/98-imagens-ia.js, js/98-imagens.js, js/98-video.js, js/98-config.js, js/98-arrumar.js, js/98-inicio.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 165 — `js/98-faxina-projetos.js` (era `app/ferramentas/faxina-projetos.html`, 183 linhas)

```text
Crie js/98-faxina-projetos.js. Ele faz: Faxina de Projetos — 🧹 Faxina de Projetos.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 166 — `js/98-arrumador.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/arrumador.html`, 404 linhas)

```text
Crie js/98-arrumador.js. Ele faz: Arrumador de Backups — 🗃 Arrumador de Backups.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 167 — `js/98-colador.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/colador.html`, 797 linhas)

```text
Crie js/98-colador.js. Ele faz: Colador de Links — 🔗 Colador de Links.
No app original ele tinha estas funções/partes: uid, ler, gravar, nomeLista, nomeDe, pintar, fixar, tirar, mover, recarregar, pintarJanela, iniciar, montar, salvar, daLista, contar, pintarListas, caixaDe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 168 — `js/98-dissecador.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/dissecador.html`, 318 linhas)

```text
Crie js/98-dissecador.js. Ele faz: 🔬 Dissecador de Código — 🔬 Dissecador de Código.
No app original ele tinha estas funções/partes: aviso, baixar, tamanho, tipoDe, quemConversa, topoJ, abrirArquivo, abrirZip, carregar, gerarIndice, palavra, rastrear, dissecar, analisar, pintar, irPara, cabecalho, copiar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 169 — `js/98-dividir-juntar.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/dividir-juntar.html`, 199 linhas)

```text
Crie js/98-dividir-juntar.js. Ele faz: ✂️ Dividir e Juntar — ✂️ Dividir e 🧩 Juntar.
No app original ele tinha estas funções/partes: baixar, log, ext, b64, norm, lerProjeto, juntar, achar, dataUri, cssDentro, dividir, num.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 170 — `js/98-faxina.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/faxina.html`, 470 linhas)

```text
Crie js/98-faxina.js. Ele faz: 🧹 Faxina de Repetidos — 🧹 Faxina de Repetidos.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 171 — `js/98-iara-suite.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/iara-suite.html`, 1536 linhas)

```text
Crie js/98-iara-suite.js. Ele faz: Iara Suite — Code Editor · APK Builder · Site Extractor — Olá, Mundo!.
No app original ele tinha estas funções/partes: qsa, lsSet, switchTab, detectProvider, getActiveSlot, updateAIStatus, openKeyModal, closeKeyModal, renderSlots, autoDetectSlot, toggleSlotActive, saveSlots, callAI, initEditor, renderFileList, fileIcon, openFile, onCodeChange.
O original usava as bibliotecas @capacitor/cli, electron, path, react-native, react-native-webview: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, https://generativelanguage.googleapis.com/v1beta/models/${model}:generateContent. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 172 — `js/98-juntador.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/juntador.html`, 437 linhas)

```text
Crie js/98-juntador.js. Ele faz: Juntador de Arquivos — 🧩 Juntador de Arquivos.
No app original ele tinha estas funções/partes: esc, uid, toast, ext, lang, isTexto, bytesFmt, linhas, decode, pareceBinario, b64, unb64, inflate, lerZip, CRC, crc32, escreverZip, textoDocx.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 173 — `js/98-laboratorio2.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/index.html`, 4112 linhas)

```text
Crie js/98-laboratorio2.js. Ele faz: 🔬 Laboratório 2 — 🔬 Laboratório 2.
Ele usa o que já foi criado em: js/98-casca.js, js/98-importar.js, js/98-dependencias.js, js/98-analisar.js, js/98-05a-markdown.js, js/98-plano.js, js/98-scripts.js, js/98-06b-scripts-fim.js, js/98-07a-busca-npm.js, js/98-terminal.js, js/98-exportar.js, js/98-integracao.js, js/98-celular.js, js/98-lab-base.js, js/98-lab-mapa.js, js/98-lab-previa.js, js/98-lab-pesquisa.js, js/98-15a-tar.js, js/98-lab-comparar.js, js/98-lab-ferramentas.js, js/98-lab-termux.js, js/98-lab-desmontar.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 174 — `js/98-mapeador.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/mapeador.html`, 410 linhas)

```text
Crie js/98-mapeador.js. Ele faz: 🗺 Mapeador de Projeto.
No app original ele tinha estas funções/partes: redimensionar, norm, dorme, abrir, lerAliases, tem, importsDe, ehLocal, resolver, classe, icone, cor, selo, montar, arrumar, aplicarFiltro, listar, chipLista.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 175 — `js/98-meu-projeto.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/meu-projeto.html`, 250 linhas)

```text
Crie js/98-meu-projeto.js. Ele faz: 🚀 Meu Projeto — 🚀 Meu Projeto.
No app original ele tinha estas funções/partes: aviso, baixar, copiar, abrirDB, todos, gravar, tirar, MODELO, proj, lembrar, ehBin, iniciar, pintarProjetos, importar, addBin, pintarArvore, pintarEditor, salvar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 176 — `js/98-montador.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/montador.html`, 952 linhas)

```text
Crie js/98-montador.js. Ele faz: Montador Universal — 🧩 Montador Universal.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 177 — `js/98-numerador.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/numerador.html`, 241 linhas)

```text
Crie js/98-numerador.js. Ele faz: Numerador de Códigos — 🔢 Numerador de Códigos.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 178 — `js/98-picotador.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/picotador.html`, 458 linhas)

```text
Crie js/98-picotador.js. Ele faz: Picotador de Memória e Backup — ✂️ Picotador de Memória e Backup.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 179 — `js/98-preparador.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/preparador.html`, 833 linhas)

```text
Crie js/98-preparador.js. Ele faz: Preparador Universal — 🧰 Preparador Universal.
O original usava as bibliotecas electron, path, fs, http: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 180 — `js/98-projeto-lab.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/projeto-lab.html`, 2006 linhas)

```text
Crie js/98-projeto-lab.js. Ele faz: Projeto Lab.
No app original ele tinha estas funções/partes: esc, tick, fmtSize, fmtDate, normPath, dirname, basename, extOf, joinPath, hex, inflate, mask, lineFinder, parseLenientJSON, langOf, sniff, zipEntries, parsePax.
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, https://api.anthropic.com/v1/models?limit=100. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 181 — `js/98-replicador.js` (era `app/ferramentas/laboratorio-projetos/ferramentas/replicador.html`, 805 linhas)

```text
Crie js/98-replicador.js. Ele faz: Replicador de Projeto.
No app original ele tinha estas funções/partes: goTab, toggleFilePanel, loadZip, processZip, root, renderFileList, filterFiles, openFile, copyViewer, downloadViewer, sendFileToAI, renderAnalysis, buildPkgJson, buildCommands, buildTree, print, refreshModels, saveKey.
Ele chamava estes endereços: https://registry.npmjs.org/${encodeURIComponent(pkg)}/latest, ${bases[provider]}/chat/completions. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 182 — `js/98-laboratorio-projetos.js` (era `app/ferramentas/laboratorio-projetos/index.html`, 134 linhas)

```text
Crie js/98-laboratorio-projetos.js. Ele faz: Laboratório — 🔬 Laboratório.
Ele usa o que já foi criado em: js/98-base.js, js/98-banco.js, js/98-importar.js, js/98-analise.js, js/98-plano.js, js/98-comparar.js, js/98-ferramentas.js, js/98-ia.js, js/98-memoria.js, js/98-terminal.js, js/98-lab-ponte.js, js/98-lab-base.js, js/98-lab-mapa.js, js/98-lab-previa.js, js/98-lab-desmontar.js, js/98-fatiador.js, js/98-recuperar.js, js/98-brincar.js, js/98-combinar.js, js/98-98w-desembrulhar.js, js/98-98x-raiox.js, js/98-98x2-raiox-mais.js, js/98-98y-grupos.js, js/98-98z-navegar.js, js/98-96e-editar.js, js/98-96f-ponte-studio.js, js/98-sk-repo.js, js/98-96g-repo.js, js/98-tema.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 183 — `js/98-laboratorio.js` (era `app/ferramentas/laboratorio.html`, 823 linhas)

```text
Crie js/98-laboratorio.js. Ele faz: Laboratório HTML — Advocacia Previdenciária.
No app original ele tinha estas funções/partes: separar, ler, cssDosAjustes, regra, completo, guardar, caminho, limpo, info, marcar, pagina, quemE, hex, transparente, num, montar, carregar, enviar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 184 — `js/98-navegador-sk.js` (era `app/ferramentas/navegador-sk/index.html`, 70 linhas)

```text
Crie js/98-navegador-sk.js. Ele faz: Navegador SK.
Ele usa o que já foi criado em: js/98-base.js, js/98-busca.js, js/98-traducao.js, js/98-leitura.js, js/98-pagina.js, js/98-guardar.js, js/98-inicio.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 185 — `js/98-organizador-codigos.js` (era `app/ferramentas/organizador-codigos.html`, 255 linhas)

```text
Crie js/98-organizador-codigos.js. Ele faz: Organizador de Códigos — 🗂 Organizador de Códigos.
No app original ele tinha estas funções/partes: fmtB, esc, u16, bytes, indice, dadosDe, texto, tipoDe, tituloDe, funcoesDe, fnv, assinatura, parecido, adicionar, lerZip, analisar, raiz, pintar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 186 — `js/98-raio-x-zip.js` (era `app/ferramentas/raio-x-zip.html`, 201 linhas)

```text
Crie js/98-raio-x-zip.js. Ele faz: Raio-X de ZIP — 🩻 Raio-X de ZIP.
No app original ele tinha estas funções/partes: fmtB, u16, bytes, indice, nome, dadosDe, tampar, CRC, crc32, zipar, raioX, status, visitar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 187 — `js/98-app.js` (era `app/index.html`, 56 linhas)

```text
Crie js/98-app.js. Ele faz: Laboratório SK — 🔬 Laboratório SK.
No app original ele tinha estas funções/partes: semEsticar, esc, pintar, abrir, fechar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 188 — `js/98-navegador.js` (era `electron/navegador.html`, 69 linhas)

```text
Crie js/98-navegador.js. Ele faz: 🌐 Navegador — Mini SK.
No app original ele tinha estas funções/partes: historico, guardar, arrumar, botoes.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 189 — `js/98-inicio.js` (era `index.html`, 81 linhas)

```text
Crie js/98-inicio.js. Ele faz: laboratorio-sk-pc (5) — laboratorio-sk-pc (5).
No app original ele tinha estas funções/partes: rec, esc, card, show.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 190 — `js/99-app.js` e conferir

```text
Crie js/99-app.js: ele olha APP.modulos e monta o menu/abas com um botão para cada módulo. Depois, me mande o index.html atualizado com todos os <script src="js/…"> na ordem certa: js/00-core.js, js/10-economico.js, js/15-editor-projeto.js, js/20-pacotes.js, js/25-pc-acoes.js, js/30-pc-extras.js, js/35-ponte-pai.js, js/40-repo-ais.js, js/45-rodar-projeto.js, js/50-saldo-comum.js, js/55-sk-repo.js, js/60-voz-ais.js, js/65-voz-conversa.js, js/70-zip-indice.js, js/75-juntar.js, js/80-organizar.js, js/85-servir.js, js/90-voz-francisco.js, js/91-segredos.js, js/92-analisador-corretor.js, js/93-analisador-projeto.js, js/94-analisador-universal.js, js/95-caca-sql.js, js/96-catalogador.js, js/97-cirurgiao-juridico.js, js/98-cirurgiao.js, js/98-comparador-versoes.js, js/98-corretor-auto.js, js/98-dependencias.js, js/98-desembrulhar.js, js/98-dissecador.js, js/98-dividir-juntar.js, js/98-gerador-eas.js, js/98-leitor.js, js/98-mapeador.js, js/98-montar.js, js/98-oficina-v4.js, js/98-playground.js, js/98-preparador.js, js/98-procurar.js, js/98-projeto-lab.js, js/98-pwa.js, js/98-raiox-pacotes.js, js/98-raiox-zip.js, js/98-raiox.js, js/98-scanner-pro.js, js/98-triagem.js, js/98-zip.js, js/98-projeto.js, js/98-ferramentas.js, js/98-organizar.js, js/98-limpo.js, js/98-abrir-github.js, js/98-relatorios.js, js/98-comparar.js, js/98-ia.js, js/98-terminal.js, js/98-janela-pc.js, js/98-expo-core.js, js/98-organizar-core.js, js/98-plano-core.js, js/98-tema.js, js/98-base.js, js/98-ia.js, js/98-caso.js, js/98-roteiro.js, js/98-voz.js, js/98-som.js, js/98-voz-ia.js, js/98-musica.js, js/98-voz-clonada.js, js/98-imagens.js, js/98-imagens-ia.js, js/98-video.js, js/98-config.js, js/98-arrumar.js, js/98-inicio.js, js/98-voz-clonada.js, js/98-voz-francisco.js, js/98-casca.js, js/98-importar.js, js/98-dependencias.js, js/98-analisar.js, js/98-plano.js, js/98-05a-markdown.js, js/98-scripts.js, js/98-06b-scripts-fim.js, js/98-terminal.js, js/98-07a-busca-npm.js, js/98-exportar.js, js/98-integracao.js, js/98-celular.js, js/98-lab-base.js, js/98-lab-mapa.js, js/98-lab-previa.js, js/98-lab-pesquisa.js, js/98-lab-comparar.js, js/98-15a-tar.js, js/98-lab-ferramentas.js, js/98-lab-termux.js, js/98-lab-desmontar.js, js/98-base.js, js/98-banco.js, js/98-importar.js, js/98-analise.js, js/98-plano.js, js/98-comparar.js, js/98-ferramentas.js, js/98-ia.js, js/98-memoria.js, js/98-terminal.js, js/98-lab-ponte.js, js/98-lab-base.js, js/98-lab-mapa.js, js/98-lab-previa.js, js/98-lab-desmontar.js, js/98-fatiador.js, js/98-recuperar.js, js/98-96e-editar.js, js/98-96f-ponte-studio.js, js/98-96g-repo.js, js/98-brincar.js, js/98-combinar.js, js/98-98w-desembrulhar.js, js/98-98x-raiox.js, js/98-98x2-raiox-mais.js, js/98-98y-grupos.js, js/98-98z-navegar.js, js/98-sk-repo.js, js/98-tema.js, js/98-juntar.js, js/98-kit-replit.js, js/98-organizar.js, js/98-ferramentas.js, js/98-montar.js, js/98-servir.js, js/98-voz-francisco.js, js/98-base.js, js/98-busca.js, js/98-traducao.js, js/98-leitura.js, js/98-pagina.js, js/98-guardar.js, js/98-inicio.js, js/98-faxina.js, js/98-ponte.js, js/98-terminal.js, js/98-saude.js, js/98-voz.js, js/98-preload-nav.js, js/98-preload.js, js/98-raiox-projetos.js, js/98-dividir-juntar.js, js/98-gerenciador-chaves.js, js/98-imagem.js, js/98-leitor-backup.js, js/98-markdown.js, js/98-ai-studio.js, js/98-banco-neon.js, js/98-cacabug.js, js/98-colecionador.js, js/98-comparador.js, js/98-desmontador-backup.js, js/98-desmontador-codigo.js, js/98-estudio-historias.js, js/98-faxina-projetos.js, js/98-arrumador.js, js/98-colador.js, js/98-dissecador.js, js/98-dividir-juntar.js, js/98-faxina.js, js/98-iara-suite.js, js/98-juntador.js, js/98-laboratorio2.js, js/98-mapeador.js, js/98-meu-projeto.js, js/98-montador.js, js/98-numerador.js, js/98-picotador.js, js/98-preparador.js, js/98-projeto-lab.js, js/98-replicador.js, js/98-laboratorio-projetos.js, js/98-laboratorio.js, js/98-navegador-sk.js, js/98-organizador-codigos.js, js/98-raio-x-zip.js, js/98-app.js, js/98-navegador.js, js/98-inicio.js, js/99-app.js.
```

## 5. Conferir no final

- [ ] Abrir o index.html na prévia: aparece a tela sem erro (▤ console vazio)?
- [ ] Cada botão abre a sua parte?
- [ ] Fechar e abrir de novo: os dados continuam?
- [ ] Nada com "replit", "REPL_", "@workspace" no código (🏗️ Preparar confere).
- [ ] 📱 PWA → deixar instalável; 📦 APK ou 🖥️ .exe.
