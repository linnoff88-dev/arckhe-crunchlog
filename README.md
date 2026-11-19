# CrunchLog: guia completo de uso (Windows, macOS e Linux)

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![CrunchLog: reuniÃµes locais](guia/assets/banner.jpg)](https://inematds.github.io/crunchlog/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/crunchlog/guia/**

**CrunchLog** grava reuniÃµes e gera notas em Markdown **sem sair da sua mÃ¡quina**. VocÃª aperta uma tecla quando a call comeÃ§a e de novo quando termina. Alguns segundos depois cai uma nota com cada fala marcada por pessoa ("Me" Ã© vocÃª, "Speaker 2", "Speaker 3"... sÃ£o os outros). NÃ£o entra bot na call, nÃ£o precisa de conta nem de chave de API.

- Autor: **Christian Landsteiner**. VersÃ£o testada aqui: **2.0.0a1** (build `1daf268`, 04/10/2026).
- Origem: post na comunidade *AI Automations by Jack* (Skool), [CrunchLog: live meeting co-pilot + fully local private mode for Claude Code, Codex and Agentic OS](https://www.skool.com/aiautomationsbyjack/crunchlog-live-meeting-co-pilot-fully-local-private-mode-for-claude-code-codex-and-agentic-os-windows-mac?p=e0359d6f). O zip fica anexado lÃ¡, sÃ³ para membros.
- A integraÃ§Ã£o com o **Claude OS** Ã© de **Jack Roberts** ([aula do Agentic OS](https://www.skool.com/aiautomationsbyjack/classroom/af686ad3?md=16da0f0bc87b4d399eadd0b1e69aabc5), sÃ³ para membros). A licenÃ§a do CrunchLog exige manter esse crÃ©dito.

> **Este repositÃ³rio nÃ£o contÃ©m o CrunchLog.** A licenÃ§a Ã© de avaliaÃ§Ã£o e proÃ­be redistribuir o software (veja [LicenÃ§a](#licenÃ§a)). Aqui estÃ£o sÃ³ este guia, escrito por nÃ³s, e os scripts prÃ³prios para Linux em [`linux/`](linux/). Para usar, baixe o zip no post do Skool.

---

## SumÃ¡rio

1. [O que ele faz](#1-o-que-ele-faz)
2. [Como funciona por dentro](#2-como-funciona-por-dentro)
3. [Requisitos](#3-requisitos)
4. [Instalar no Windows ou macOS](#4-instalar-no-windows-ou-macos)
5. [Instalar no Linux (testado)](#5-instalar-no-linux-testado)
6. [Primeira nota: o demo](#6-primeira-nota-o-demo)
7. [Gravar uma reuniÃ£o de verdade](#7-gravar-uma-reuniÃ£o-de-verdade)
8. [Como fica a nota](#8-como-fica-a-nota)
9. [Resumo e perguntas com Claude ou Codex](#9-resumo-e-perguntas-com-claude-ou-codex)
10. [Dashboard no navegador](#10-dashboard-no-navegador)
11. [Cola antes da reuniÃ£o (`prep`)](#11-cola-antes-da-reuniÃ£o-prep)
12. [MCP: perguntar das reuniÃµes dentro do Claude Code](#12-mcp-perguntar-das-reuniÃµes-dentro-do-claude-code)
13. [Claude OS / Agentic OS](#13-claude-os--agentic-os)
14. [Modo Live (alpha)](#14-modo-live-alpha)
15. [Todos os comandos](#15-todos-os-comandos)
16. [ConfiguraÃ§Ã£o](#16-configuraÃ§Ã£o)
17. [Privacidade: o que sai da mÃ¡quina](#17-privacidade-o-que-sai-da-mÃ¡quina)
18. [Problemas e soluÃ§Ãµes](#18-problemas-e-soluÃ§Ãµes)
19. [Atualizar e desinstalar](#19-atualizar-e-desinstalar)
20. [LicenÃ§a](#licenÃ§a)

---

## 1. O que ele faz

| Recurso | Como Ã© | Estado |
|---|---|---|
| **Duas faixas sem driver** | Grava o que sai da caixa de som (o "far": Zoom, Meet, YouTube) separado do microfone (o "mic"). Assim ele sabe quais palavras sÃ£o suas. NÃ£o precisa de VoiceMeeter nem BlackHole. | estÃ¡vel |
| **Uma tecla** | `crunchlog toggle` liga e desliga. DÃ¡ pra ligar num atalho, no Stream Deck ou no dashboard. | estÃ¡vel |
| **Nota em Markdown** | Na pasta de notas (funciona bem com Obsidian), com cada fala marcada e tempo `[mm:ss]`. | estÃ¡vel |
| **TranscriÃ§Ã£o local** | Parakeet TDT 0.6B v2 (NVIDIA, int8, ONNX) na CPU. Medido aqui: **27,6Ã— o tempo real** (1 h de call em ~2 min). | estÃ¡vel |
| **SeparaÃ§Ã£o de falantes** | pyannote segmentation 3.0 + TitaNet (sherpa-onnx) na faixa "far". | estÃ¡vel |
| **Resumo e itens de aÃ§Ã£o** | Pelo seu login do **Claude Code** ou do **Codex** (assinatura, sem API paga). | experimental |
| **Perguntar Ã  reuniÃ£o** (`ask`) | Respostas citam `[mm:ss Falante]`. | experimental |
| **Cola de reuniÃ£o** (`prep`) | Junta pendÃªncias, decisÃµes e perguntas abertas das Ãºltimas notas de um cliente. Sem modelo. | experimental |
| **Servidor MCP** | Claude Code / Codex / Claude Desktop leem e buscam suas reuniÃµes e iniciam gravaÃ§Ãµes. | experimental |
| **Dashboard** | Gravador, forma de onda, transcriÃ§Ã£o clicÃ¡vel, renomear falantes, prompts, configuraÃ§Ãµes, doctor. | experimental |
| **Live co-pilot** | TranscriÃ§Ã£o ao vivo por AssemblyAI (sua conta) e resumo durante a call. **Desligado por padrÃ£o.** | alpha |

Limites desta versÃ£o: **sÃ³ inglÃªs**, a primeira configuraÃ§Ã£o baixa **~700 MB** de modelos, e no macOS exige **14.2+ em Apple Silicon**. Tudo alÃ©m de gravar e gerar a nota Ã© experimental.

## 2. Como funciona por dentro

```
 tecla / dashboard / MCP
          â”‚
          â–¼
  â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€ gravaÃ§Ã£o (Windows: WASAPI Â· macOS: CoreAudio Â· Linux: nosso pw-record) â”€â”€â”€â”
  â”‚  far.wav  â† o que vocÃª ouve        mic.wav â† o que vocÃª fala      meta.json (relÃ³gio)     â”‚
  â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€ = 1 "bundle" (uma pasta por reuniÃ£o) â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
          â”‚
          â–¼  crunchlog process  (tudo local, CPU)
  VAD (silero) â†’ ASR (Parakeet) por faixa â†’ "gate" tira do mic o som que vazou da caixa
          â†’ separaÃ§Ã£o de falantes no far â†’ falas (turns.json) â†’ limpeza ("um", "uh", glossÃ¡rio)
          â”‚
          â”œâ”€â”€â–º nota Markdown na pasta de notas  (~/CrunchLog/notes/AAAA-MM-DD-HHMM-slug.md)
          â””â”€â”€â–º opcional: resumo / ask por `claude -p` ou `codex` (sua assinatura)
```

O "truque das duas faixas": como o microfone Ã© gravado separado, tudo o que vem dele Ã© **vocÃª** ("Me"). A separaÃ§Ã£o por IA sÃ³ precisa distinguir as pessoas do outro lado. Se a caixa de som vaza no microfone, o *gate* compara as faixas e descarta do mic as palavras que eram eco (no demo foram 262 de 396 palavras descartadas, que eram justamente o eco simulado).

## 3. Requisitos

| | Windows | macOS | Linux |
|---|---|---|---|
| Sistema | 10 ou 11 | 14.2+ Apple Silicon | **nÃ£o suportado oficialmente**; funciona com os scripts deste repo (testado em Ubuntu aarch64 com PipeWire) |
| Gravar | WASAPI, nativo | helper `crunchlog-audio` (vem pronto no zip) | `pw-record` (PipeWire) pelo nosso `crunchlog-linux` |
| Demo com voz | System.Speech | `say` | Piper (instalado pelo nosso script) |
| Sempre | [uv](https://docs.astral.sh/uv/) (ele baixa o Python 3.12 sozinho), ~1 GB livre para modelos | | |
| Opcional | `ffmpeg` (importar mp3/mp4), Claude Code ou Codex logados (resumo/ask) | | |

Instalar o uv:

```powershell
# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```
```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
```

## 4. Instalar no Windows ou macOS

1. Baixe `crunchlog-2.0.0a1.zip` no post do Skool e descompacte.
2. **Caminho mais fÃ¡cil (o autor recomenda):** abra um terminal na pasta, rode `claude` e cole:

   ```
   I have extracted CrunchLog into this folder. Read START-HERE.md and AGENTS.md and install it for me, then run the demo so I get my first note.
   ```

   O Claude Code segue o `AGENTS.md` do zip: confere uv e Python, instala, faz quatro perguntas (pasta de notas, dispositivo "far", microfone, provedor de resumo), roda o `doctor` e termina com o `demo`.
3. **Caminho manual (quatro comandos, dentro da pasta descompactada):**

   ```bash
   uv tool install --python 3.12 ".[mcp]"
   crunchlog setup        # Enter aceita os padrÃµes; --yes nÃ£o pergunta nada
   crunchlog doctor       # exit 0 e nenhuma linha [fail] = pode gravar
   crunchlog demo         # sua primeira nota em ~1 min
   ```

- `".[mcp]"` jÃ¡ inclui o servidor MCP. Para o Ã­cone na bandeja: `".[mcp,tray]"`.
- Se `crunchlog` nÃ£o for encontrado: `uv tool update-shell` e abra outro terminal (ou use `uv tool run crunchlog ...`).
- **macOS:** a primeira gravaÃ§Ã£o pede duas permissÃµes para `crunchlog-audio` (nÃ£o para o Terminal): **Microfone** e **GravaÃ§Ã£o de Tela e Ãudio do Sistema**. Sem a segunda, a faixa far sai muda. Se o Gatekeeper bloquear o helper, rode `xattr -cr .` **sÃ³ na pasta descompactada**.

## 5. Instalar no Linux (testado)

O CrunchLog 2.0.0a1 nÃ£o grava no Linux (`crunchlog devices` â†’ *no recorder backend for this platform*), mas **todo o resto roda**: transcriÃ§Ã£o, separaÃ§Ã£o de falantes, nota, resumo, ask, export, prep, dashboard e MCP. NÃ³s testamos em **Ubuntu, ARM64 (aarch64), PipeWire**, e as dependÃªncias instalaram sem nenhum patch. Para fechar as duas lacunas (gravar e demo), este repo traz [`linux/`](linux/):

| Arquivo | Para quÃª |
|---|---|
| `linux/recorder_linux.py` | Gravador de duas faixas com `pw-record`: monitor da saÃ­da padrÃ£o â†’ `far.wav`, entrada padrÃ£o â†’ `mic.wav`, `meta.json` no contrato oficial (`bundle_version: 2`). No `stop`, chama o pipeline oficial. |
| `linux/demo_linux.py` | O mesmo `crunchlog demo` (mesmo roteiro, mesma montagem, mesmo pipeline), sÃ³ trocando a voz do sistema pelo **Piper**. NÃ£o altera o cÃ³digo do CrunchLog. |
| `linux/crunchlog-linux` | Atalho: `demo`, `start`, `stop`, `toggle`, `status`, `devices`. |
| `linux/instalar-extras-linux.sh` | Instala Piper + 3 vozes inglesas (~190 MB) e pÃµe `crunchlog-linux` em `~/.local/bin`. |

Passo a passo (exatamente o que rodamos):

```bash
# 1. CrunchLog (dentro da pasta descompactada do zip)
uv tool install --python 3.12 ".[mcp]"
crunchlog --version          # crunchlog 2.0.0a1 (build 1daf268 of 2026-10-04)

# 2. Setup sem perguntas (no Linux nÃ£o hÃ¡ lista de dispositivos para escolher)
crunchlog setup --yes --provider none      # baixa os ~700 MB de modelos

# 3. Extras deste repo
git clone https://github.com/inematds/crunchlog && bash crunchlog/linux/instalar-extras-linux.sh

# 4. Conferir
crunchlog doctor
```

SaÃ­da real do `doctor` no Linux: as duas linhas `[fail]` sÃ£o sÃ³ da gravaÃ§Ã£o nativa, que o `crunchlog-linux` substitui.

```
[fail] platform: linux: CrunchLog records on Windows and macOS only
[ok  ] python: Python 3.12.3
[ok  ] sherpa-onnx: bundled onnxruntime not needed on this platform
[ok  ] config: /home/<vocÃª>/.config/crunchlog/config.toml
[fail] devices: UnsupportedPlatform: CrunchLog records on Windows and macOS; this is linux
[ok  ] models: /home/<vocÃª>/.cache/crunchlog/models
[ok  ] summary: provider none; on PATH: claude, codex
[ok  ] ffmpeg: /usr/bin/ffmpeg
[ok  ] asr speed: 27.6x realtime (a 1-hour call takes about 2 min)
[ok  ] disk: 211.9 GB free at /home/<vocÃª>/CrunchLog
Recording cannot start: fix platform, devices.
```

Escolher outras placas de som: `wpctl status` lista os dispositivos e `wpctl inspect <id> | grep node.name` mostra o nome. Depois Ã© sÃ³ usar `CRUNCHLOG_FAR_TARGET=<sink>` e `CRUNCHLOG_MIC_TARGET=<source>` antes do `crunchlog-linux start`.

## 6. Primeira nota: o demo

O demo encena uma reuniÃ£o inventada com trÃªs pessoas ("Me" no microfone; Dana e Lee do outro lado), grava as duas faixas com vazamento de caixa simulado, processa tudo no pipeline real e imprime o caminho da nota. NÃ£o precisa de microfone.

```bash
crunchlog demo            # Windows / macOS
crunchlog-linux demo      # Linux
```

SaÃ­da real no Linux:

```
synthesising 33 lines
voices: Me: en_GB-alan-medium; Dana: en_US-amy-medium; Lee: en_US-ryan-medium
wrote 2026-10-05-1642-demo: 158.3 s per track
asr far: 261 words in 9.124 s
asr mic: 396 words in 11.478 s
gate: kept 134 mic words, dropped 262 (margin 3.0 dB)
diarize: 22 spans, 2 far speakers (asked for 2) in 6.218 s
turns: 33 turns, talk seconds per role {'Me': 53.8, 'Speaker 2': 55.5, 'Speaker 3': 29.0}
done in 57 s
note: /home/<vocÃª>/CrunchLog/notes/2026-10-05-1642-demo.md
```

OpÃ§Ãµes: `--no-process` (sÃ³ grava o bundle), `--voices A,B,C`, `--list-voices`, `--no-bleed` (sem vazamento simulado).

## 7. Gravar uma reuniÃ£o de verdade

```bash
crunchlog toggle                 # comeÃ§a (Windows/macOS)
# ... reuniÃ£o ...
crunchlog toggle                 # para; a nota sai em alguns segundos

crunchlog-linux toggle           # o mesmo no Linux
crunchlog start --slug acme --speakers 3   # nome na pasta + total de pessoas (incluindo vocÃª)
crunchlog status                 # idle / recording
```

**Ligar numa tecla:**
- **Windows:** PowerToys Keyboard Manager ou AutoHotkey rodando `crunchlogw toggle` (o `crunchlogw` nÃ£o abre janela de console). Stream Deck: aÃ§Ã£o "System: Open" â†’ `crunchlog.exe toggle`.
- **macOS:** atalho do app Atalhos com "Executar Script de Shell" `crunchlog toggle`, ou Raycast / Hammerspoon.
- **Linux:** atalho personalizado do GNOME/KDE apontando para `~/.local/bin/crunchlog-linux toggle`.
- **Bandeja com atalho global** (Windows/macOS): instale com `".[mcp,tray]"` e rode `crunchlog tray --hotkey ...`.

Antes da primeira call, `crunchlog check-audio --tone` grava alguns segundos e diz se as duas faixas estÃ£o ouvindo (Windows/macOS).

**Arquivos que vocÃª jÃ¡ tem** (mp3, m4a, mp4, wav): `crunchlog process arquivo.mp4`. Tudo entra como faixa "far", entÃ£o nÃ£o hÃ¡ "Me" e os falantes comeÃ§am em Speaker 2. Uma pasta vigiada: `crunchlog watch ~/Gravador`. Testamos com o vÃ­deo de walkthrough do autor (2:26): **nota pronta em 18 s**.

## 8. Como fica a nota

Arquivo `~/CrunchLog/notes/2026-10-05-1642-demo.md` (reuniÃ£o inventada do demo):

```markdown
---
date: 2026-10-05
start: 16:42
duration: 02:38
speakers: 3
asr_model: nemo-parakeet-tdt-0.6b-v2:int8
diarization_model: sherpa-onnx:pyannote-segmentation-3.0+nemo_en_titanet_small
---

# Meeting 2026-10-05 16:42

## Summary            â† sÃ³ com provedor claude/codex
## Decisions
- The beta starts on November 12 with 200 testers and opens to everyone else two weeks later.
## Action items
- [ ] Speaker 3: Fix the sync crash on older tablets ..., by next Wednesday.
- [ ] Speaker 2: Write a draft invite email for the first 200 testers ..., by Friday.
## Open questions
- Do we charge for the premium tier during the beta ...?

## Transcript
[00:00] Me: Okay, let's get started. Thanks for joining Dana and Lee. ...
[00:09] Speaker 2: Sounds good. I have the numbers from the last test round ...
[00:27] Speaker 3: Most of what is left is the same crash on older tablets. ...
```

Ao lado, na pasta da gravaÃ§Ã£o (`~/CrunchLog/recordings/<nome>/`), ficam `far.wav`, `mic.wav`, `meta.json`, `words.json`, `turns.json`, `summary.md`, `pipeline.log`.

Depois de gravar:

```bash
crunchlog speakers <gravaÃ§Ã£o> "Speaker 2=Dana" "Speaker 3=Lee"   # dÃ¡ nomes e refaz a nota
crunchlog note "cliente quer proposta atÃ© sexta"                   # suas anotaÃ§Ãµes entram no resumo
crunchlog export ~/CrunchLog/recordings/<gravaÃ§Ã£o> --format srt    # srt|vtt|txt|json|csv|md
crunchlog open latest --obsidian
crunchlog rerender <gravaÃ§Ã£o>                                      # refaz a nota sem transcrever de novo
```

## 9. Resumo e perguntas com Claude ou Codex

O resumo nÃ£o usa API paga: o CrunchLog chama a **sua CLI logada** (`claude -p ...` ou `codex`) com ferramentas, MCP e comandos desligados, ou seja, sai da sua assinatura.

```toml
# ~/.config/crunchlog/config.toml
[summary]
provider = "claude"        # none | claude | codex | auto
claude_model = "opus"      # opus | sonnet | haiku
claude_effort = "medium"
```

Medido aqui: resumo do demo pelo Claude em **10,3 s** (1.285 caracteres: Summary, Decisions, Action items, Open questions).

```bash
crunchlog ask latest "What was decided about the beta launch date and size?"
```

Resposta real (com citaÃ§Ãµes clicÃ¡veis no dashboard):

> The beta starts on **November 12 with 200 testers**, and it opens to everyone else two weeks later [01:13 Me]. ... Me thought 500 was too many with a crash the team already knew about [00:49 Me].

Modelos de resumo por tipo de reuniÃ£o: `crunchlog templates list | use standup | which` (standup, sales call, interview...). Os prompts ficam editÃ¡veis na pÃ¡gina **Prompts** do dashboard.

## 10. Dashboard no navegador

```bash
crunchlog dashboard            # http://127.0.0.1:47431/ (sÃ³ local; --port muda; --no-browser nÃ£o abre)
```

Na primeira visita de cada navegador, use o link com `?t=...` que ele imprime (Ã© o login local) e depois salve o endereÃ§o simples nos favoritos.

| PÃ¡gina | O que tem |
|---|---|
| **Overview** | BotÃ£o Record/Stop, medidores das duas faixas, tÃ­tulo, nÃºmero de falantes, Ãºltimas gravaÃ§Ãµes, disco e modelos |
| **Recordings** | Arquivo de gravaÃ§Ãµes, filtros (nÃ£o processadas, com problema), calendÃ¡rio |
| **GravaÃ§Ã£o** | Forma de onda das duas faixas, quem fala quando, player (1Ã—â€“2Ã—), transcriÃ§Ã£o clicÃ¡vel, renomear falantes, resumo, export, "Process again" |
| **Notes** | Todas as notas da pasta |
| **Prompts** | Modelos de resumo; qual estÃ¡ em uso |
| **Settings** | Pastas, dispositivos, transcriÃ§Ã£o, rÃ³tulos de falantes, limpeza, resumo (Opus mÃ©dio pela assinatura), ask, live, notificaÃ§Ãµes |
| **Doctor** | As mesmas checagens do `crunchlog doctor` e o botÃ£o "Update now" |

No Linux, o botÃ£o **Record** do dashboard nÃ£o funciona (ele usa o gravador nativo). Grave com `crunchlog-linux`, e o dashboard mostra e toca a gravaÃ§Ã£o normalmente.

![Dashboard: gravaÃ§Ã£o do demo com as duas faixas](guia/assets/dash-demo.jpg)

## 11. Cola antes da reuniÃ£o (`prep`)

```bash
crunchlog prep "acme"                     # junta das notas dos Ãºltimos 90 dias com "acme" no tÃ­tulo/participantes
crunchlog prep "acme" --calendar "Qui 14h, Ana e Bruno" --dry-run
```

Gera `<notas>/AAAA-MM-DD-acme-cheatsheet.md` com itens de aÃ§Ã£o em aberto, decisÃµes anteriores, perguntas abertas e 3 a 5 perguntas-roteiro `(qN)`. NÃ£o chama modelo nenhum. Com `[prep] enabled = true`, quando a prÃ³xima nota da Acme fica pronta, ele **marca sozinho** as perguntas que foram respondidas. Links por cliente ficam em `~/.config/crunchlog/links/acme.md`.

## 12. MCP: perguntar das reuniÃµes dentro do Claude Code

```bash
claude mcp add crunchlog -- crunchlog mcp
```

Depois Ã© sÃ³ perguntar no Claude Code: *"o que combinamos com a Acme na terÃ§a?"* ou *"comeÃ§a a gravar a reuniÃ£o"*. Testamos o servidor por stdio, e ele responde com **15 ferramentas**:

`status`, `list_recordings`, `get_transcript`, `get_note`, `get_summary`, `search_notes`, `prep`, `cheatsheet`, `start_recording`, `stop_recording`, `toggle_recording`, `process`, `rename_speakers`, `export`, `doctor`.

No Codex e no Claude Desktop, registre o mesmo comando `crunchlog mcp` (stdio). O zip tambÃ©m traz um **plugin do Claude Code** (`plugins/crunchlog`) com skills de briefing e itens de aÃ§Ã£o: copie a pasta para um lugar fixo e rode `claude plugin marketplace add ./crunchlog` e `claude plugin install crunchlog@crunchlog`.

AtenÃ§Ã£o: o que o cliente MCP lÃª das notas vai para o provedor do modelo dele (Anthropic, OpenAI), como em qualquer sessÃ£o.

## 13. Claude OS / Agentic OS

Se vocÃª usa o **Claude OS de Jack Roberts** ([aula do Agentic OS](https://www.skool.com/aiautomationsbyjack/classroom/af686ad3?md=16da0f0bc87b4d399eadd0b1e69aabc5), sÃ³ para membros):

```bash
crunchlog connect agentic-os --dry-run    # mostra o que vai fazer
crunchlog connect agentic-os              # registra o MCP no Claude Code + cria ~/Documents/Obsidian/CrunchLog/
crunchlog connect agentic-os --status | --undo
```

A partir daÃ­, cada nota nova Ã© copiada para esse cofre, aparece na pÃ¡gina **Memory** do Claude OS e qualquer sessÃ£o do Claude Code consegue buscÃ¡-la. (NÃ£o rodamos este comando, porque ele altera o registro MCP do Claude Code.)

## 14. Modo Live (alpha)

Desligado por padrÃ£o. Quando ligado, transmite **as duas faixas para a AssemblyAI** (com a sua chave e na sua conta, que Ã© paga) e manda as falas e perguntas para o seu Claude/Codex. Durante a call aparecem: a cola marcando as perguntas respondidas, resumos por bloco que se recolhem, a Ãºltima pergunta fixada e um "pergunte Ã  reuniÃ£o". **A nota final continua vindo do pipeline local.** NÃ£o ative em calls confidenciais.

```toml
[live]
enabled = true
provider = "assemblyai"
api_key = "..."     # sua chave; nunca compartilhe
```

## 15. Todos os comandos

| Comando | Para quÃª |
|---|---|
| `toggle [--no-process]` | Liga/desliga a gravaÃ§Ã£o (o da tecla) |
| `start [--slug X] [--speakers N]` / `stop [--no-process]` / `status [--json]` | Controle manual |
| `process <pasta-ou-arquivo> [--speakers N]` | Processa um bundle de novo ou importa Ã¡udio/vÃ­deo |
| `devices` / `check-audio [--tone]` | Dispositivos e teste de 2 faixas |
| `setup [--yes] [--notes P] [--far N] [--mic N] [--provider X]` | Primeira configuraÃ§Ã£o + modelos |
| `doctor [--skip-benchmark] [--json]` | Checagem completa (exit 0 = ok) |
| `init-config` / `config-path` | Config padrÃ£o / onde estÃ¡ |
| `demo [--no-process] [--voices A,B,C]` | ReuniÃ£o inventada â†’ nota |
| `dashboard [--port N] [--no-browser]` | Painel web local |
| `mcp` | Servidor MCP (stdio) |
| `ask <gravaÃ§Ã£o\|latest> "pergunta" [--follow-up]` | Pergunta Ã  reuniÃ£o |
| `note "texto"` | Suas anotaÃ§Ãµes da gravaÃ§Ã£o atual |
| `templates list\|use\|which` | Modelo de resumo por tipo de reuniÃ£o |
| `speakers <gravaÃ§Ã£o> "Speaker 2=Nome"` / `rerender` / `open` | PÃ³s-processamento da nota |
| `export <pasta> --format srt\|vtt\|txt\|json\|csv\|md` | Exportar |
| `prep "cliente"` | Cola prÃ©-reuniÃ£o |
| `watch <pasta>` / `watch-meetings` | Processa o que cair numa pasta / avisa quando uma call comeÃ§a |
| `tray [--hotkey K]` | Ãcone na bandeja (extra `tray`) |
| `connect agentic-os` | Liga no Claude OS |
| `live tail` / `live summarise` | Modo live (alpha) |
| `update [zip] [--check]` | Atualiza a partir do zip na pasta Downloads |

Linux (deste repo): `crunchlog-linux demo | start | stop | toggle | status | devices`.

## 16. ConfiguraÃ§Ã£o

Arquivo: `~/.config/crunchlog/config.toml` (ou `$CRUNCHLOG_CONFIG`, ou `--config`). Os campos principais:

```toml
[paths]
recordings = "~/CrunchLog/recordings"
notes = "~/CrunchLog/notes"          # pode ser uma pasta dentro do cofre do Obsidian
models = "~/.cache/crunchlog/models"

[audio]
far_device = ""                      # vazio = padrÃ£o do sistema
mic_device = ""

[asr]
model = "nemo-parakeet-tdt-0.6b-v2"  # inglÃªs
quantization = "int8"                # ou "none" (fp32, 4x RAM)

[diarization]
far_track = true
max_speakers = 0                     # 0 = automÃ¡tico

[speakers]
me_label = "Me"
them_label = "Speaker"

[gate]
enabled = true
margin_db = 3.0                      # aumente se o seu mic pega muito eco da caixa

[cleanup]
fillers = ["um", "umm", "uhm", "uh", "uhh"]
glossary = "~/.config/crunchlog/glossary.txt"   # "Quillery => Quillory", um por linha

[summary]
provider = "none"                    # none | claude | codex | auto
template = "~/.config/crunchlog/summary-prompt.md"

[dashboard]
port = 47431

[prep]
enabled = false
```

Dica: o glossÃ¡rio corrige nomes que o ASR erra sempre (no demo, "Quillory" virou "Quillery").

## 17. Privacidade: o que sai da mÃ¡quina

- **Ãudio e pastas de gravaÃ§Ã£o: nunca saem.** Gravar e transcrever nÃ£o abre conexÃ£o nenhuma.
- **Texto da reuniÃ£o sai sÃ³** se vocÃª usar resumo ou `ask` (vai para a Anthropic/OpenAI pela sua CLI), um cliente MCP, ou o modo Live (aÃ­ o Ã¡udio vai para a AssemblyAI).
- **Downloads:** sÃ³ os modelos, uma vez (Hugging Face e releases do sherpa-onnx no GitHub).
- **Modo totalmente privado:** `provider = "none"` e `[live] enabled = false`.

## 18. Problemas e soluÃ§Ãµes

| Sintoma | Causa / soluÃ§Ã£o |
|---|---|
| `crunchlog: command not found` | `uv tool update-shell` e abra outro terminal, ou use `uv tool run crunchlog ...` |
| Faixa far muda (macOS) | Falta a permissÃ£o "GravaÃ§Ã£o de Tela e Ãudio do Sistema" para `crunchlog-audio`. Conceda e grave de novo |
| Processar falha, gravar funciona (Windows) | `doctor` mostra `sherpa-onnx ... bundled onnxruntime missing`. Rode `uv tool install --python 3.12 --reinstall ".[mcp]"` na pasta do zip |
| `Access is denied` ao reinstalar (Windows) | Feche o tray e o dashboard antes |
| Falantes juntados num sÃ³ | `crunchlog process <pasta> --speakers N` (N conta vocÃª) |
| Porta 47431 ocupada | `crunchlog dashboard --port 47500` ou `[dashboard] port` |
| **Linux:** `no recorder backend for this platform` | Esperado. Use `crunchlog-linux start/stop/toggle` |
| **Linux:** `crunchlog demo` diz que sÃ³ fala no Windows/macOS | Use `crunchlog-linux demo` (Piper) |
| **Linux:** far vazio | Confira com `crunchlog-linux devices`; se o som sai por outra placa, use `CRUNCHLOG_FAR_TARGET=<node.name>` |
| **Linux:** mic sem palavras numa sessÃ£o remota (RDP) | A entrada do RDP nÃ£o tem microfone; use uma entrada real com `CRUNCHLOG_MIC_TARGET` |
| Nota de arquivo importado sem "Me" | Normal: um arquivo Ãºnico vira sÃ³ faixa far |

Os problemas de macOS estÃ£o detalhados em `docs/mac-helper.md` dentro do zip, e os do demo em `docs/features/demo.md`.

## 19. Atualizar e desinstalar

- **Atualizar:** baixe o zip novo na pasta Downloads e clique em **Update CrunchLog** (bandeja), em **Update now** (Doctor do dashboard) ou rode `crunchlog update`. Config, gravaÃ§Ãµes, notas e o login do dashboard ficam. Nas primeiras versÃµes, sem o comando `update`, feche tudo e rode `uv tool install --python 3.12 --reinstall ".[mcp]"` na pasta nova.
- **Desinstalar:** `uv tool uninstall crunchlog`, depois apague `~/.cache/crunchlog` (modelos) e `~/.config/crunchlog` (config). Suas gravaÃ§Ãµes e notas ficam onde estÃ£o. Os extras do Linux saem com `uv tool uninstall piper-tts` e `rm ~/.local/bin/crunchlog-linux`.

---

## LicenÃ§a

O **CrunchLog** Ã© Â© 2026 Christian Landsteiner, sob a **CrunchLog Evaluation Licence**. Ela permite baixar, instalar e usar nas suas mÃ¡quinas para uso pessoal e avaliaÃ§Ã£o, alÃ©m de ler e modificar o cÃ³digo para isso. Ela **proÃ­be** redistribuir (inclusive em repositÃ³rio pÃºblico), vender ou oferecer como serviÃ§o, e remover o crÃ©dito ao Claude OS de Jack Roberts. Por isso este repositÃ³rio **nÃ£o** contÃ©m o zip, o cÃ³digo nem os vÃ­deos do autor. Contato para outros usos: o e-mail que estÃ¡ no `LICENSE` dentro do zip.

O conteÃºdo deste repositÃ³rio (este guia, o guia em `guia/` e os scripts em `linux/`) Ã© do INEMA. Os scripts de `linux/` sÃ³ funcionam com um CrunchLog que vocÃª mesmo baixou e instalou.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>