# arckhe-crunchlog — ARCKHÉ AI

> Tradução para português do README original. [English](README.md) · [Español](README.es.md)

# CrunchLog: guia completo de uso (Windows, macOS e Linux)

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


[![CrunchLog: reuniêÂµes locais](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-crunchlog/

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-crunchlog/

**CrunchLog** grava reuniêÂµes e gera notas em Markdown **sem sair da sua mêÂ¡quina**. VocêÂª aperta uma tecla quando a call comeêÂ§a e de novo quando termina. Alguns segundos depois cai uma nota com cada fala marcada por pessoa ("Me" êÂ© vocêÂª, "Speaker 2", "Speaker 3"... sêÂ£o os outros). NêÂ£o entra bot na call, nêÂ£o precisa de conta nem de chave de API.

- Autor: **Christian Landsteiner**. VersêÂ£o testada aqui: **2.0.0a1** (build `1daf268`, 04/10/2026). - Origem: post na comunidade *AI Automations by Jack* (Skool), [CrunchLog: live meeting co-pilot + fully local private mode for Claude Code, Codex and Agentic OS](https://www.skool.com/aiautomationsbyjack/crunchlog-live-meeting-co-pilot-fully-local-private-mode-for-claude-code-codex-and-agentic-os-windows-mac?p=e0359d6f).
O zip fica anexado lêÂ¡, sêÂ³ para membros. - A integraêÂ§êÂ£o com o **Claude OS** êÂ© de **Jack Roberts** ([aula do Agentic OS](https://www.skool.com/aiautomationsbyjack/classroom/af686ad3?md=16da0f0bc87b4d399eadd0b1e69aabc5), sêÂ³ para membros). A licenêÂ§a do CrunchLog exige manter esse crêÂ©dito.

> **Este repositêÂ³rio nêÂ£o contêÂ©m o CrunchLog.** A licenêÂ§a êÂ© de avaliaêÂ§êÂ£o e proêÂ­be redistribuir o software (veja [LicenêÂ§a](#licenêÂ§a)). Aqui estêÂ£o sêÂ³ este guia, escrito por nêÂ³s, e os scripts prêÂ³prios para Linux em [`linux/`](linux/). Para usar, baixe o zip no post do Skool.

---

## SumêÂ¡rio

1. [O que ele faz](#1-o-que-ele-faz) 2. [Como funciona por dentro](#2-como-funciona-por-dentro) 3. [Requisitos](#3-requisitos) 4. [Instalar no Windows ou macOS](#4-instalar-no-windows-ou-macos) 5. [Instalar no Linux (testado)](#5-instalar-no-linux-testado) 6. [Primeira nota: o demo](#6-primeira-nota-o-demo) 7. [Gravar uma reuniêÂ£o de verdade](#7-gravar-uma-reuniêÂ£o-de-verdade) 8. [Como fica a nota](#8-como-fica-a-nota) 9.
[Resumo e perguntas com Claude ou Codex](#9-resumo-e-perguntas-com-claude-ou-codex) 10. [Dashboard no navegador](#10-dashboard-no-navegador) 11. [Cola antes da reuniêÂ£o (`prep`)](#11-cola-antes-da-reuniêÂ£o-prep) 12. [MCP: perguntar das reuniêÂµes dentro do Claude Code](#12-mcp-perguntar-das-reuniêÂµes-dentro-do-claude-code) 13. [Claude OS / Agentic OS](#13-claude-os--agentic-os) 14. [Modo Live (alpha)](#14-modo-live-alpha) 15.
[Todos os comandos](#15-todos-os-comandos) 16. [ConfiguraêÂ§êÂ£o](#16-configuraêÂ§êÂ£o) 17. [Privacidade: o que sai da mêÂ¡quina](#17-privacidade-o-que-sai-da-mêÂ¡quina) 18. [Problemas e soluêÂ§êÂµes](#18-problemas-e-soluêÂ§êÂµes) 19. [Atualizar e desinstalar](#19-atualizar-e-desinstalar) 20. [LicenêÂ§a](#licenêÂ§a)

---

## 1. O que ele faz

| Recurso | Como êÂ© | Estado |
|---|---|---|
| **Duas faixas sem driver** | Grava o que sai da caixa de som (o "far": Zoom, Meet, YouTube) separado do microfone (o "mic"). Assim ele sabe quais palavras sêÂ£o suas. NêÂ£o precisa de VoiceMeeter nem BlackHole. | estêÂ¡vel |
| **Uma tecla** | `crunchlog toggle` liga e desliga. DêÂ¡ pra ligar num atalho, no Stream Deck ou no dashboard. | estêÂ¡vel |
| **Nota em Markdown** | Na pasta de notas (funciona bem com Obsidian), com cada fala marcada e tempo `[mm:ss]`. | estêÂ¡vel |
| **TranscriêÂ§êÂ£o local** | Parakeet TDT 0.6B v2 (NVIDIA, int8, ONNX) na CPU. Medido aqui: **27,6êâ o tempo real** (1 h de call em ~2 min). | estêÂ¡vel |
| **SeparaêÂ§êÂ£o de falantes** | pyannote segmentation 3.0 + TitaNet (sherpa-onnx) na faixa "far". | estêÂ¡vel |
| **Resumo e itens de aêÂ§êÂ£o** | Pelo seu login do **Claude Code** ou do **Codex** (assinatura, sem API paga). | experimental |
| **Perguntar êÂ  reuniêÂ£o** (`ask`) | Respostas citam `[mm:ss Falante]`. | experimental |
| **Cola de reuniêÂ£o** (`prep`) | Junta pendêÂªncias, decisêÂµes e perguntas abertas das êÂºltimas notas de um cliente. Sem modelo. | experimental |
| **Servidor MCP** | Claude Code / Codex / Claude Desktop leem e buscam suas reuniêÂµes e iniciam gravaêÂ§êÂµes. | experimental |
| **Dashboard** | Gravador, forma de onda, transcriêÂ§êÂ£o clicêÂ¡vel, renomear falantes, prompts, configuraêÂ§êÂµes, doctor. | experimental |
| **Live co-pilot** | TranscriêÂ§êÂ£o ao vivo por AssemblyAI (sua conta) e resumo durante a call. **Desligado por padrêÂ£o.** | alpha |

Limites desta versêÂ£o: **sêÂ³ inglêÂªs**, a primeira configuraêÂ§êÂ£o baixa **~700 MB** de modelos, e no macOS exige **14.2+ em Apple Silicon**. Tudo alêÂ©m de gravar e gerar a nota êÂ© experimental.

## 2. Como funciona por dentro

```
 tecla / dashboard / MCP
          ê¢ââ
          ê¢âÂ¼
  ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ gravaêÂ§êÂ£o (Windows: WASAPI êÂ· macOS: CoreAudio êÂ· Linux: nosso pw-record) ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âÂ
  ê¢ââ  far.wav  ê¢â Â o que vocêÂª ouve        mic.wav ê¢â Â o que vocêÂª fala      meta.json (relêÂ³gio)     ê¢ââ
  ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ = 1 "bundle" (uma pasta por reuniêÂ£o) ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
          ê¢ââ
          ê¢âÂ¼  crunchlog process  (tudo local, CPU)
  VAD (silero) ê¢â â ASR (Parakeet) por faixa ê¢â â "gate" tira do mic o som que vazou da caixa
          ê¢â â separaêÂ§êÂ£o de falantes no far ê¢â â falas (turns.json) ê¢â â limpeza ("um", "uh", glossêÂ¡rio)
          ê¢ââ
          ê¢âÅê¢ââ¬ê¢ââ¬ê¢âÂº nota Markdown na pasta de notas  (~/CrunchLog/notes/AAAA-MM-DD-HHMM-slug.md)
          ê¢ââê¢ââ¬ê¢ââ¬ê¢âÂº opcional: resumo / ask por `claude -p` ou `codex` (sua assinatura)
```

O "truque das duas faixas": como o microfone êÂ© gravado separado, tudo o que vem dele êÂ© **vocêÂª** ("Me"). A separaêÂ§êÂ£o por IA sêÂ³ precisa distinguir as pessoas do outro lado. Se a caixa de som vaza no microfone, o *gate* compara as faixas e descarta do mic as palavras que eram eco (no demo foram 262 de 396 palavras descartadas, que eram justamente o eco simulado).

## 3. Requisitos

| | Windows | macOS | Linux |
|---|---|---|---|
| Sistema | 10 ou 11 | 14.2+ Apple Silicon | **nêÂ£o suportado oficialmente**; funciona com os scripts deste repo (testado em Ubuntu aarch64 com PipeWire) |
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

1. Baixe `crunchlog-2.0.0a1.zip` no post do Skool e descompacte. 2. **Caminho mais fêÂ¡cil (o autor recomenda):** abra um terminal na pasta, rode `claude` e cole:

   ```
   I have extracted CrunchLog into this folder. Read START-HERE.md and AGENTS.md and install it for me, then run the demo so I get my first note.
   ```

O Claude Code segue o `AGENTS.md` do zip: confere uv e Python, instala, faz quatro perguntas (pasta de notas, dispositivo "far", microfone, provedor de resumo), roda o `doctor` e termina com o `demo`. 3. **Caminho manual (quatro comandos, dentro da pasta descompactada):**

   ```bash
   uv tool install --python 3.12 ".[mcp]"
   crunchlog setup        # Enter aceita os padrêÂµes; --yes nêÂ£o pergunta nada
   crunchlog doctor       # exit 0 e nenhuma linha [fail] = pode gravar
   crunchlog demo         # sua primeira nota em ~1 min
   ```

- `".[mcp]"` jêÂ¡ inclui o servidor MCP. Para o êÂ­cone na bandeja: `".[mcp,tray]"`. - Se `crunchlog` nêÂ£o for encontrado: `uv tool update-shell` e abra outro terminal (ou use `uv tool run crunchlog ...`). - **macOS:** a primeira gravaêÂ§êÂ£o pede duas permissêÂµes para `crunchlog-audio` (nêÂ£o para o Terminal): **Microfone** e **GravaêÂ§êÂ£o de Tela e êÂudio do Sistema**. Sem a segunda, a faixa far sai muda.
Se o Gatekeeper bloquear o helper, rode `xattr -cr .` **sêÂ³ na pasta descompactada**.

## 5. Instalar no Linux (testado)

O CrunchLog 2.0.0a1 nêÂ£o grava no Linux (`crunchlog devices` ê¢â â *no recorder backend for this platform*), mas **todo o resto roda**: transcriêÂ§êÂ£o, separaêÂ§êÂ£o de falantes, nota, resumo, ask, export, prep, dashboard e MCP. NêÂ³s testamos em **Ubuntu, ARM64 (aarch64), PipeWire**, e as dependêÂªncias instalaram sem nenhum patch. Para fechar as duas lacunas (gravar e demo), este repo traz [`linux/`](linux/):

| Arquivo | Para quêÂª |
|---|---|
| `linux/recorder_linux.py` | Gravador de duas faixas com `pw-record`: monitor da saêÂ­da padrêÂ£o ê¢â â `far.wav`, entrada padrêÂ£o ê¢â â `mic.wav`, `meta.json` no contrato oficial (`bundle_version: 2`). No `stop`, chama o pipeline oficial. |
| `linux/demo_linux.py` | O mesmo `crunchlog demo` (mesmo roteiro, mesma montagem, mesmo pipeline), sêÂ³ trocando a voz do sistema pelo **Piper**. NêÂ£o altera o cêÂ³digo do CrunchLog. |
| `linux/crunchlog-linux` | Atalho: `demo`, `start`, `stop`, `toggle`, `status`, `devices`. |
| `linux/instalar-extras-linux.sh` | Instala Piper + 3 vozes inglesas (~190 MB) e pêÂµe `crunchlog-linux` em `~/.local/bin`. |

Passo a passo (exatamente o que rodamos):

```bash
# 1. CrunchLog (dentro da pasta descompactada do zip)
uv tool install --python 3.12 ".[mcp]"
crunchlog --version          # crunchlog 2.0.0a1 (build 1daf268 of 2026-10-04)

# 2. Setup sem perguntas (no Linux nêÂ£o hêÂ¡ lista de dispositivos para escolher)
crunchlog setup --yes --provider none      # baixa os ~700 MB de modelos

# 3. Extras deste repo
git clone https://github.com/linnoff88-dev/arckhe-crunchlog && bash arckhe-crunchlog/linux/instalar-extras-linux.sh

# 4. Conferir
crunchlog doctor
```

SaêÂ­da real do `doctor` no Linux: as duas linhas `[fail]` sêÂ£o sêÂ³ da gravaêÂ§êÂ£o nativa, que o `crunchlog-linux` substitui.

```
[fail] platform: linux: CrunchLog records on Windows and macOS only
[ok  ] python: Python 3.12.3
[ok  ] sherpa-onnx: bundled onnxruntime not needed on this platform
[ok  ] config: /home/<vocêÂª>/.config/arckhe-crunchlog/config.toml
[fail] devices: UnsupportedPlatform: CrunchLog records on Windows and macOS; this is linux
[ok  ] models: /home/<vocêÂª>/.cache/arckhe-crunchlog/models
[ok  ] summary: provider none; on PATH: claude, codex
[ok  ] ffmpeg: /usr/bin/ffmpeg
[ok  ] asr speed: 27.6x realtime (a 1-hour call takes about 2 min)
[ok  ] disk: 211.9 GB free at /home/<vocêÂª>/CrunchLog
Recording cannot start: fix platform, devices.
```

Escolher outras placas de som: `wpctl status` lista os dispositivos e `wpctl inspect <id> | grep node.name` mostra o nome. Depois êÂ© sêÂ³ usar `CRUNCHLOG_FAR_TARGET=<sink>` e `CRUNCHLOG_MIC_TARGET=<source>` antes do `crunchlog-linux start`.

## 6. Primeira nota: o demo

O demo encena uma reuniêÂ£o inventada com trêÂªs pessoas ("Me" no microfone; Dana e Lee do outro lado), grava as duas faixas com vazamento de caixa simulado, processa tudo no pipeline real e imprime o caminho da nota. NêÂ£o precisa de microfone.

```bash
crunchlog demo            # Windows / macOS
crunchlog-linux demo      # Linux
```

SaêÂ­da real no Linux:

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
note: /home/<vocêÂª>/CrunchLog/notes/2026-10-05-1642-demo.md
```

OpêÂ§êÂµes: `--no-process` (sêÂ³ grava o bundle), `--voices A,B,C`, `--list-voices`, `--no-bleed` (sem vazamento simulado).

## 7. Gravar uma reuniêÂ£o de verdade

```bash
crunchlog toggle                 # comeêÂ§a (Windows/macOS)
# ... reuniêÂ£o ...
crunchlog toggle                 # para; a nota sai em alguns segundos

crunchlog-linux toggle           # o mesmo no Linux
crunchlog start --slug acme --speakers 3   # nome na pasta + total de pessoas (incluindo vocêÂª)
crunchlog status                 # idle / recording
```

**Ligar numa tecla:** - **Windows:** PowerToys Keyboard Manager ou AutoHotkey rodando `crunchlogw toggle` (o `crunchlogw` nêÂ£o abre janela de console). Stream Deck: aêÂ§êÂ£o "System: Open" ê¢â â `crunchlog.exe toggle`. - **macOS:** atalho do app Atalhos com "Executar Script de Shell" `crunchlog toggle`, ou Raycast / Hammerspoon. - **Linux:** atalho personalizado do GNOME/KDE apontando para `~/.local/bin/crunchlog-linux toggle`.
- **Bandeja com atalho global** (Windows/macOS): instale com `".[mcp,tray]"` e rode `crunchlog tray --hotkey ...`.

Antes da primeira call, `crunchlog check-audio --tone` grava alguns segundos e diz se as duas faixas estêÂ£o ouvindo (Windows/macOS).

**Arquivos que vocêÂª jêÂ¡ tem** (mp3, m4a, mp4, wav): `crunchlog process arquivo.mp4`. Tudo entra como faixa "far", entêÂ£o nêÂ£o hêÂ¡ "Me" e os falantes comeêÂ§am em Speaker 2. Uma pasta vigiada: `crunchlog watch ~/Gravador`. Testamos com o vêÂ­deo de walkthrough do autor (2:26): **nota pronta em 18 s**.

## 8. Como fica a nota

Arquivo `~/CrunchLog/notes/2026-10-05-1642-demo.md` (reuniêÂ£o inventada do demo):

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

## Summary            ê¢â Â sêÂ³ com provedor claude/codex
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

Ao lado, na pasta da gravaêÂ§êÂ£o (`~/CrunchLog/recordings/<nome>/`), ficam `far.wav`, `mic.wav`, `meta.json`, `words.json`, `turns.json`, `summary.md`, `pipeline.log`.

Depois de gravar:

```bash
crunchlog speakers <gravaêÂ§êÂ£o> "Speaker 2=Dana" "Speaker 3=Lee"   # dêÂ¡ nomes e refaz a nota
crunchlog note "cliente quer proposta atêÂ© sexta"                   # suas anotaêÂ§êÂµes entram no resumo
crunchlog export ~/CrunchLog/recordings/<gravaêÂ§êÂ£o> --format srt    # srt|vtt|txt|json|csv|md
crunchlog open latest --obsidian
crunchlog rerender <gravaêÂ§êÂ£o>                                      # refaz a nota sem transcrever de novo
```

## 9. Resumo e perguntas com Claude ou Codex

O resumo nêÂ£o usa API paga: o CrunchLog chama a **sua CLI logada** (`claude -p ...` ou `codex`) com ferramentas, MCP e comandos desligados, ou seja, sai da sua assinatura.

```toml
# ~/.config/arckhe-crunchlog/config.toml
[summary]
provider = "claude"        # none | claude | codex | auto
claude_model = "opus"      # opus | sonnet | haiku
claude_effort = "medium"
```

Medido aqui: resumo do demo pelo Claude em **10,3 s** (1.285 caracteres: Summary, Decisions, Action items, Open questions).

```bash
crunchlog ask latest "What was decided about the beta launch date and size?"
```

Resposta real (com citaêÂ§êÂµes clicêÂ¡veis no dashboard):

> The beta starts on **November 12 with 200 testers**, and it opens to everyone else two weeks later [01:13 Me]. ... Me thought 500 was too many with a crash the team already knew about [00:49 Me].

Modelos de resumo por tipo de reuniêÂ£o: `crunchlog templates list | use standup | which` (standup, sales call, interview...). Os prompts ficam editêÂ¡veis na pêÂ¡gina **Prompts** do dashboard.

## 10. Dashboard no navegador

```bash
crunchlog dashboard            # http://127.0.0.1:47431/ (sêÂ³ local; --port muda; --no-browser nêÂ£o abre)
```

Na primeira visita de cada navegador, use o link com `?t=...` que ele imprime (êÂ© o login local) e depois salve o endereêÂ§o simples nos favoritos.

| PêÂ¡gina | O que tem |
|---|---|
| **Overview** | BotêÂ£o Record/Stop, medidores das duas faixas, têÂ­tulo, nêÂºmero de falantes, êÂºltimas gravaêÂ§êÂµes, disco e modelos |
| **Recordings** | Arquivo de gravaêÂ§êÂµes, filtros (nêÂ£o processadas, com problema), calendêÂ¡rio |
| **GravaêÂ§êÂ£o** | Forma de onda das duas faixas, quem fala quando, player (1êâê¢â¬â2êâ), transcriêÂ§êÂ£o clicêÂ¡vel, renomear falantes, resumo, export, "Process again" |
| **Notes** | Todas as notas da pasta |
| **Prompts** | Modelos de resumo; qual estêÂ¡ em uso |
| **Settings** | Pastas, dispositivos, transcriêÂ§êÂ£o, rêÂ³tulos de falantes, limpeza, resumo (Opus mêÂ©dio pela assinatura), ask, live, notificaêÂ§êÂµes |
| **Doctor** | As mesmas checagens do `crunchlog doctor` e o botêÂ£o "Update now" |

No Linux, o botêÂ£o **Record** do dashboard nêÂ£o funciona (ele usa o gravador nativo). Grave com `crunchlog-linux`, e o dashboard mostra e toca a gravaêÂ§êÂ£o normalmente.

![Dashboard: gravaêÂ§êÂ£o do demo com as duas faixas](guia/assets/dash-demo.jpg)

## 11. Cola antes da reuniêÂ£o (`prep`)

```bash
crunchlog prep "acme"                     # junta das notas dos êÂºltimos 90 dias com "acme" no têÂ­tulo/participantes
crunchlog prep "acme" --calendar "Qui 14h, Ana e Bruno" --dry-run
```

Gera `<notas>/AAAA-MM-DD-acme-cheatsheet.md` com itens de aêÂ§êÂ£o em aberto, decisêÂµes anteriores, perguntas abertas e 3 a 5 perguntas-roteiro `(qN)`. NêÂ£o chama modelo nenhum. Com `[prep] enabled = true`, quando a prêÂ³xima nota da Acme fica pronta, ele **marca sozinho** as perguntas que foram respondidas. Links por cliente ficam em `~/.config/arckhe-crunchlog/links/acme.md`.

## 12. MCP: perguntar das reuniêÂµes dentro do Claude Code

```bash
claude mcp add crunchlog -- crunchlog mcp
```

Depois êÂ© sêÂ³ perguntar no Claude Code: *"o que combinamos com a Acme na terêÂ§a?"* ou *"comeêÂ§a a gravar a reuniêÂ£o"*. Testamos o servidor por stdio, e ele responde com **15 ferramentas**:

`status`, `list_recordings`, `get_transcript`, `get_note`, `get_summary`, `search_notes`, `prep`, `cheatsheet`, `start_recording`, `stop_recording`, `toggle_recording`, `process`, `rename_speakers`, `export`, `doctor`.

No Codex e no Claude Desktop, registre o mesmo comando `crunchlog mcp` (stdio). O zip tambêÂ©m traz um **plugin do Claude Code** (`plugins/crunchlog`) com skills de briefing e itens de aêÂ§êÂ£o: copie a pasta para um lugar fixo e rode `claude plugin marketplace add ./crunchlog` e `claude plugin install crunchlog@crunchlog`.

AtenêÂ§êÂ£o: o que o cliente MCP lêÂª das notas vai para o provedor do modelo dele (Anthropic, OpenAI), como em qualquer sessêÂ£o.

## 13. Claude OS / Agentic OS

Se vocêÂª usa o **Claude OS de Jack Roberts** ([aula do Agentic OS](https://www.skool.com/aiautomationsbyjack/classroom/af686ad3?md=16da0f0bc87b4d399eadd0b1e69aabc5), sêÂ³ para membros):

```bash
crunchlog connect agentic-os --dry-run    # mostra o que vai fazer
crunchlog connect agentic-os              # registra o MCP no Claude Code + cria ~/Documents/Obsidian/CrunchLog/
crunchlog connect agentic-os --status | --undo
```

A partir daêÂ­, cada nota nova êÂ© copiada para esse cofre, aparece na pêÂ¡gina **Memory** do Claude OS e qualquer sessêÂ£o do Claude Code consegue buscêÂ¡-la. (NêÂ£o rodamos este comando, porque ele altera o registro MCP do Claude Code.)

## 14. Modo Live (alpha)

Desligado por padrêÂ£o. Quando ligado, transmite **as duas faixas para a AssemblyAI** (com a sua chave e na sua conta, que êÂ© paga) e manda as falas e perguntas para o seu Claude/Codex. Durante a call aparecem: a cola marcando as perguntas respondidas, resumos por bloco que se recolhem, a êÂºltima pergunta fixada e um "pergunte êÂ  reuniêÂ£o". **A nota final continua vindo do pipeline local.** NêÂ£o ative em calls confidenciais.

```toml
[live]
enabled = true
provider = "assemblyai"
api_key = "..."     # sua chave; nunca compartilhe
```

## 15. Todos os comandos

| Comando | Para quêÂª |
|---|---|
| `toggle [--no-process]` | Liga/desliga a gravaêÂ§êÂ£o (o da tecla) |
| `start [--slug X] [--speakers N]` / `stop [--no-process]` / `status [--json]` | Controle manual |
| `process <pasta-ou-arquivo> [--speakers N]` | Processa um bundle de novo ou importa êÂ¡udio/vêÂ­deo |
| `devices` / `check-audio [--tone]` | Dispositivos e teste de 2 faixas |
| `setup [--yes] [--notes P] [--far N] [--mic N] [--provider X]` | Primeira configuraêÂ§êÂ£o + modelos |
| `doctor [--skip-benchmark] [--json]` | Checagem completa (exit 0 = ok) |
| `init-config` / `config-path` | Config padrêÂ£o / onde estêÂ¡ |
| `demo [--no-process] [--voices A,B,C]` | ReuniêÂ£o inventada ê¢â â nota |
| `dashboard [--port N] [--no-browser]` | Painel web local |
| `mcp` | Servidor MCP (stdio) |
| `ask <gravaêÂ§êÂ£o\|latest> "pergunta" [--follow-up]` | Pergunta êÂ  reuniêÂ£o |
| `note "texto"` | Suas anotaêÂ§êÂµes da gravaêÂ§êÂ£o atual |
| `templates list\|use\|which` | Modelo de resumo por tipo de reuniêÂ£o |
| `speakers <gravaêÂ§êÂ£o> "Speaker 2=Nome"` / `rerender` / `open` | PêÂ³s-processamento da nota |
| `export <pasta> --format srt\|vtt\|txt\|json\|csv\|md` | Exportar |
| `prep "cliente"` | Cola prêÂ©-reuniêÂ£o |
| `watch <pasta>` / `watch-meetings` | Processa o que cair numa pasta / avisa quando uma call comeêÂ§a |
| `tray [--hotkey K]` | êÂcone na bandeja (extra `tray`) |
| `connect agentic-os` | Liga no Claude OS |
| `live tail` / `live summarise` | Modo live (alpha) |
| `update [zip] [--check]` | Atualiza a partir do zip na pasta Downloads |

Linux (deste repo): `crunchlog-linux demo | start | stop | toggle | status | devices`.

## 16. ConfiguraêÂ§êÂ£o

Arquivo: `~/.config/arckhe-crunchlog/config.toml` (ou `$CRUNCHLOG_CONFIG`, ou `--config`). Os campos principais:

```toml
[paths]
recordings = "~/CrunchLog/recordings"
notes = "~/CrunchLog/notes"          # pode ser uma pasta dentro do cofre do Obsidian
models = "~/.cache/arckhe-crunchlog/models"

[audio]
far_device = ""                      # vazio = padrêÂ£o do sistema
mic_device = ""

[asr]
model = "nemo-parakeet-tdt-0.6b-v2"  # inglêÂªs
quantization = "int8"                # ou "none" (fp32, 4x RAM)

[diarization]
far_track = true
max_speakers = 0                     # 0 = automêÂ¡tico

[speakers]
me_label = "Me"
them_label = "Speaker"

[gate]
enabled = true
margin_db = 3.0                      # aumente se o seu mic pega muito eco da caixa

[cleanup]
fillers = ["um", "umm", "uhm", "uh", "uhh"]
glossary = "~/.config/arckhe-crunchlog/glossary.txt"   # "Quillery => Quillory", um por linha

[summary]
provider = "none"                    # none | claude | codex | auto
template = "~/.config/arckhe-crunchlog/summary-prompt.md"

[dashboard]
port = 47431

[prep]
enabled = false
```

Dica: o glossêÂ¡rio corrige nomes que o ASR erra sempre (no demo, "Quillory" virou "Quillery").

## 17. Privacidade: o que sai da mêÂ¡quina

- **êÂudio e pastas de gravaêÂ§êÂ£o: nunca saem.** Gravar e transcrever nêÂ£o abre conexêÂ£o nenhuma. - **Texto da reuniêÂ£o sai sêÂ³** se vocêÂª usar resumo ou `ask` (vai para a Anthropic/OpenAI pela sua CLI), um cliente MCP, ou o modo Live (aêÂ­ o êÂ¡udio vai para a AssemblyAI). - **Downloads:** sêÂ³ os modelos, uma vez (Hugging Face e releases do sherpa-onnx no GitHub).
- **Modo totalmente privado:** `provider = "none"` e `[live] enabled = false`.

## 18. Problemas e soluêÂ§êÂµes

| Sintoma | Causa / soluêÂ§êÂ£o |
|---|---|
| `crunchlog: command not found` | `uv tool update-shell` e abra outro terminal, ou use `uv tool run crunchlog ...` |
| Faixa far muda (macOS) | Falta a permissêÂ£o "GravaêÂ§êÂ£o de Tela e êÂudio do Sistema" para `crunchlog-audio`. Conceda e grave de novo |
| Processar falha, gravar funciona (Windows) | `doctor` mostra `sherpa-onnx ... bundled onnxruntime missing`. Rode `uv tool install --python 3.12 --reinstall ".[mcp]"` na pasta do zip |
| `Access is denied` ao reinstalar (Windows) | Feche o tray e o dashboard antes |
| Falantes juntados num sêÂ³ | `crunchlog process <pasta> --speakers N` (N conta vocêÂª) |
| Porta 47431 ocupada | `crunchlog dashboard --port 47500` ou `[dashboard] port` |
| **Linux:** `no recorder backend for this platform` | Esperado. Use `crunchlog-linux start/stop/toggle` |
| **Linux:** `crunchlog demo` diz que sêÂ³ fala no Windows/macOS | Use `crunchlog-linux demo` (Piper) |
| **Linux:** far vazio | Confira com `crunchlog-linux devices`; se o som sai por outra placa, use `CRUNCHLOG_FAR_TARGET=<node.name>` |
| **Linux:** mic sem palavras numa sessêÂ£o remota (RDP) | A entrada do RDP nêÂ£o tem microfone; use uma entrada real com `CRUNCHLOG_MIC_TARGET` |
| Nota de arquivo importado sem "Me" | Normal: um arquivo êÂºnico vira sêÂ³ faixa far |

Os problemas de macOS estêÂ£o detalhados em `docs/mac-helper.md` dentro do zip, e os do demo em `docs/features/demo.md`.

## 19. Atualizar e desinstalar

- **Atualizar:** baixe o zip novo na pasta Downloads e clique em **Update CrunchLog** (bandeja), em **Update now** (Doctor do dashboard) ou rode `crunchlog update`. Config, gravaêÂ§êÂµes, notas e o login do dashboard ficam. Nas primeiras versêÂµes, sem o comando `update`, feche tudo e rode `uv tool install --python 3.12 --reinstall ".[mcp]"` na pasta nova.
- **Desinstalar:** `uv tool uninstall crunchlog`, depois apague `~/.cache/crunchlog` (modelos) e `~/.config/crunchlog` (config). Suas gravaêÂ§êÂµes e notas ficam onde estêÂ£o. Os extras do Linux saem com `uv tool uninstall piper-tts` e `rm ~/.local/bin/crunchlog-linux`.

---

## LicenêÂ§a

O **CrunchLog** êÂ© êÂ© 2026 Christian Landsteiner, sob a **CrunchLog Evaluation Licence**. Ela permite baixar, instalar e usar nas suas mêÂ¡quinas para uso pessoal e avaliaêÂ§êÂ£o, alêÂ©m de ler e modificar o cêÂ³digo para isso. Ela **proêÂ­be** redistribuir (inclusive em repositêÂ³rio pêÂºblico), vender ou oferecer como serviêÂ§o, e remover o crêÂ©dito ao Claude OS de Jack Roberts.
Por isso este repositêÂ³rio **nêÂ£o** contêÂ©m o zip, o cêÂ³digo nem os vêÂ­deos do autor. Contato para outros usos: o e-mail que estêÂ¡ no `LICENSE` dentro do zip.

O conteêÂºdo deste repositêÂ³rio (este guia, o guia em `guia/` e os scripts em `linux/`) êÂ© do ARCKHê. Os scripts de `linux/` sêÂ³ funcionam com um CrunchLog que vocêÂª mesmo baixou e instalou.

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>