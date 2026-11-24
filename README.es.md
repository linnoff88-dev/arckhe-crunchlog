# CrunchLog: guÃ­a completa de uso (Windows, macOS y Linux)

[![CrunchLog: reuniones locales](guia/assets/banner-es.jpg)](https://linnoff88-dev.github.io/

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## ðŸ“– GuÃ­a de uso

GuÃ­a completa (landing + paso a paso): **https://linnoff88-dev.github.io/

**CrunchLog** graba reuniones y genera notas en Markdown **sin salir de tu equipo**. Pulsas una tecla cuando empieza la llamada y otra vez cuando termina. Unos segundos despuÃ©s aparece una nota con cada intervenciÃ³n marcada por persona ("Me" eres tÃº, "Speaker 2", "Speaker 3"... son los demÃ¡s). No entra ningÃºn bot en la llamada, no necesita cuenta ni clave de API.

- Autor: **Christian Landsteiner**. VersiÃ³n probada aquÃ­: **2.0.0a1** (build `1daf268`, 04/10/2026).
- Origen: post en la comunidad *AI Automations by Jack* (Skool), [CrunchLog: live meeting co-pilot + fully local private mode for Claude Code, Codex and Agentic OS](https://www.skool.com/aiautomationsbyjack/crunchlog-live-meeting-co-pilot-fully-local-private-mode-for-claude-code-codex-and-agentic-os-windows-mac?p=e0359d6f). El zip estÃ¡ adjunto allÃ­, solo para miembros.
- La integraciÃ³n con **Claude OS** es de **Jack Roberts** ([clase del Agentic OS](https://www.skool.com/aiautomationsbyjack/classroom/af686ad3?md=16da0f0bc87b4d399eadd0b1e69aabc5), solo para miembros). La licencia de CrunchLog exige mantener ese crÃ©dito.

> **Este repositorio no contiene CrunchLog.** La licencia es de evaluaciÃ³n y prohÃ­be redistribuir el software (mira [Licencia](#licencia)). AquÃ­ solo estÃ¡n esta guÃ­a, escrita por nosotros, y los scripts propios para Linux en [`linux/`](linux/). Para usarlo, descarga el zip en el post de Skool.

---

## Ãndice

1. [QuÃ© hace](#1-quÃ©-hace)
2. [CÃ³mo funciona por dentro](#2-cÃ³mo-funciona-por-dentro)
3. [Requisitos](#3-requisitos)
4. [Instalar en Windows o macOS](#4-instalar-en-windows-o-macos)
5. [Instalar en Linux (probado)](#5-instalar-en-linux-probado)
6. [Primera nota: el demo](#6-primera-nota-el-demo)
7. [Grabar una reuniÃ³n de verdad](#7-grabar-una-reuniÃ³n-de-verdad)
8. [CÃ³mo queda la nota](#8-cÃ³mo-queda-la-nota)
9. [Resumen y preguntas con Claude o Codex](#9-resumen-y-preguntas-con-claude-o-codex)
10. [Dashboard en el navegador](#10-dashboard-en-el-navegador)
11. [Hoja de apoyo antes de la reuniÃ³n (`prep`)](#11-hoja-de-apoyo-antes-de-la-reuniÃ³n-prep)
12. [MCP: preguntar por las reuniones dentro de Claude Code](#12-mcp-preguntar-por-las-reuniones-dentro-de-claude-code)
13. [Claude OS / Agentic OS](#13-claude-os--agentic-os)
14. [Modo Live (alpha)](#14-modo-live-alpha)
15. [Todos los comandos](#15-todos-los-comandos)
16. [ConfiguraciÃ³n](#16-configuraciÃ³n)
17. [Privacidad: quÃ© sale del equipo](#17-privacidad-quÃ©-sale-del-equipo)
18. [Problemas y soluciones](#18-problemas-y-soluciones)
19. [Actualizar y desinstalar](#19-actualizar-y-desinstalar)
20. [Licencia](#licencia)

---

## 1. QuÃ© hace

| FunciÃ³n | CÃ³mo es | Estado |
|---|---|---|
| **Dos pistas sin driver** | Graba lo que sale por los parlantes (el "far": Zoom, Meet, YouTube) separado del micrÃ³fono (el "mic"). AsÃ­ sabe quÃ© palabras son tuyas. No necesita VoiceMeeter ni BlackHole. | estable |
| **Una tecla** | `crunchlog toggle` enciende y apaga. Se puede asignar a un atajo, al Stream Deck o al dashboard. | estable |
| **Nota en Markdown** | En la carpeta de notas (funciona bien con Obsidian), con cada intervenciÃ³n marcada y tiempo `[mm:ss]`. | estable |
| **TranscripciÃ³n local** | Parakeet TDT 0.6B v2 (NVIDIA, int8, ONNX) en la CPU. Medido aquÃ­: **27,6Ã— el tiempo real** (1 h de llamada en ~2 min). | estable |
| **SeparaciÃ³n de hablantes** | pyannote segmentation 3.0 + TitaNet (sherpa-onnx) en la pista "far". | estable |
| **Resumen e Ã­tems de acciÃ³n** | Con tu sesiÃ³n de **Claude Code** o de **Codex** (suscripciÃ³n, sin API de pago). | experimental |
| **Preguntar a la reuniÃ³n** (`ask`) | Las respuestas citan `[mm:ss Hablante]`. | experimental |
| **Hoja de apoyo** (`prep`) | ReÃºne pendientes, decisiones y preguntas abiertas de las Ãºltimas notas de un cliente. Sin modelo. | experimental |
| **Servidor MCP** | Claude Code / Codex / Claude Desktop leen y buscan tus reuniones e inician grabaciones. | experimental |
| **Dashboard** | Grabador, forma de onda, transcripciÃ³n clicable, renombrar hablantes, prompts, configuraciÃ³n, doctor. | experimental |
| **Live co-pilot** | TranscripciÃ³n en vivo con AssemblyAI (tu cuenta) y resumen durante la llamada. **Desactivado por defecto.** | alpha |

LÃ­mites de esta versiÃ³n: **solo inglÃ©s**, la primera configuraciÃ³n descarga **~700 MB** de modelos, y en macOS exige **14.2+ en Apple Silicon**. Todo lo que va mÃ¡s allÃ¡ de grabar y generar la nota es experimental.

## 2. CÃ³mo funciona por dentro

```
 tecla / dashboard / MCP
          â”‚
          â–¼
  â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€ grabaciÃ³n (Windows: WASAPI Â· macOS: CoreAudio Â· Linux: nuestro pw-record) â”
  â”‚  far.wav  â† lo que oyes            mic.wav â† lo que dices         meta.json (reloj)       â”‚
  â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€ = 1 "bundle" (una carpeta por reuniÃ³n) â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
          â”‚
          â–¼  crunchlog process  (todo local, CPU)
  VAD (silero) â†’ ASR (Parakeet) por pista â†’ "gate" quita del mic el sonido que se colÃ³ de los parlantes
          â†’ separaciÃ³n de hablantes en el far â†’ intervenciones (turns.json) â†’ limpieza ("um", "uh", glosario)
          â”‚
          â”œâ”€â”€â–º nota Markdown en la carpeta de notas  (~/CrunchLog/notes/AAAA-MM-DD-HHMM-slug.md)
          â””â”€â”€â–º opcional: resumen / ask con `claude -p` o `codex` (tu suscripciÃ³n)
```

El "truco de las dos pistas": como el micrÃ³fono se graba por separado, todo lo que viene de Ã©l eres **tÃº** ("Me"). La separaciÃ³n por IA solo tiene que distinguir a las personas del otro lado. Si el sonido de los parlantes se cuela en el micrÃ³fono, el *gate* compara las pistas y descarta del mic las palabras que eran eco (en el demo fueron 262 de 396 palabras descartadas, que eran justamente el eco simulado).

## 3. Requisitos

| | Windows | macOS | Linux |
|---|---|---|---|
| Sistema | 10 u 11 | 14.2+ Apple Silicon | **no soportado oficialmente**; funciona con los scripts de este repo (probado en Ubuntu aarch64 con PipeWire) |
| Grabar | WASAPI, nativo | helper `crunchlog-audio` (viene listo en el zip) | `pw-record` (PipeWire) con nuestro `crunchlog-linux` |
| Demo con voz | System.Speech | `say` | Piper (instalado por nuestro script) |
| Siempre | [uv](https://docs.astral.sh/uv/) (descarga Python 3.12 por sÃ­ solo), ~1 GB libre para modelos | | |
| Opcional | `ffmpeg` (importar mp3/mp4), Claude Code o Codex con sesiÃ³n iniciada (resumen/ask) | | |

Instalar uv:

```powershell
# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```
```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
```

## 4. Instalar en Windows o macOS

1. Descarga `crunchlog-2.0.0a1.zip` en el post de Skool y descomprÃ­melo.
2. **Camino mÃ¡s fÃ¡cil (lo recomienda el autor):** abre una terminal en la carpeta, ejecuta `claude` y pega:

   ```
   I have extracted CrunchLog into this folder. Read START-HERE.md and AGENTS.md and install it for me, then run the demo so I get my first note.
   ```

   Claude Code sigue el `AGENTS.md` del zip: revisa uv y Python, instala, hace cuatro preguntas (carpeta de notas, dispositivo "far", micrÃ³fono, proveedor de resumen), ejecuta el `doctor` y termina con el `demo`.
3. **Camino manual (cuatro comandos, dentro de la carpeta descomprimida):**

   ```bash
   uv tool install --python 3.12 ".[mcp]"
   crunchlog setup        # Enter acepta los valores por defecto; --yes no pregunta nada
   crunchlog doctor       # exit 0 y ninguna lÃ­nea [fail] = puedes grabar
   crunchlog demo         # tu primera nota en ~1 min
   ```

- `".[mcp]"` ya incluye el servidor MCP. Para el Ã­cono en la bandeja: `".[mcp,tray]"`.
- Si no se encuentra `crunchlog`: `uv tool update-shell` y abre otra terminal (o usa `uv tool run crunchlog ...`).
- **macOS:** la primera grabaciÃ³n pide dos permisos para `crunchlog-audio` (no para la Terminal): **MicrÃ³fono** y **GrabaciÃ³n de pantalla y audio del sistema**. Sin el segundo, la pista far sale muda. Si Gatekeeper bloquea el helper, ejecuta `xattr -cr .` **solo en la carpeta descomprimida**.

## 5. Instalar en Linux (probado)

CrunchLog 2.0.0a1 no graba en Linux (`crunchlog devices` â†’ *no recorder backend for this platform*), pero **todo lo demÃ¡s corre**: transcripciÃ³n, separaciÃ³n de hablantes, nota, resumen, ask, export, prep, dashboard y MCP. Lo probamos en **Ubuntu, ARM64 (aarch64), PipeWire**, y las dependencias se instalaron sin ningÃºn parche. Para cubrir las dos lagunas (grabar y demo), este repo trae [`linux/`](linux/):

| Archivo | Para quÃ© sirve |
|---|---|
| `linux/recorder_linux.py` | Grabador de dos pistas con `pw-record`: monitor de la salida predeterminada â†’ `far.wav`, entrada predeterminada â†’ `mic.wav`, `meta.json` segÃºn el contrato oficial (`bundle_version: 2`). Al hacer `stop`, llama al pipeline oficial. |
| `linux/demo_linux.py` | El mismo `crunchlog demo` (mismo guion, mismo montaje, mismo pipeline), solo cambiando la voz del sistema por **Piper**. No modifica el cÃ³digo de CrunchLog. |
| `linux/crunchlog-linux` | Atajo: `demo`, `start`, `stop`, `toggle`, `status`, `devices`. |
| `linux/instalar-extras-linux.sh` | Instala Piper + 3 voces en inglÃ©s (~190 MB) y pone `crunchlog-linux` en `~/.local/bin`. |

Paso a paso (exactamente lo que ejecutamos):

```bash
# 1. CrunchLog (dentro de la carpeta descomprimida del zip)
uv tool install --python 3.12 ".[mcp]"
crunchlog --version          # crunchlog 2.0.0a1 (build 1daf268 of 2026-10-04)

# 2. Setup sin preguntas (en Linux no hay lista de dispositivos para elegir)
crunchlog setup --yes --provider none      # descarga los ~700 MB de modelos

# 3. Extras de este repo
git clone https://github.com/linnoff88-dev/crunchlog && bash crunchlog/linux/instalar-extras-linux.sh

# 4. Comprobar
crunchlog doctor
```

Salida real del `doctor` en Linux: las dos lÃ­neas `[fail]` son solo de la grabaciÃ³n nativa, que `crunchlog-linux` reemplaza.

```
[fail] platform: linux: CrunchLog records on Windows and macOS only
[ok  ] python: Python 3.12.3
[ok  ] sherpa-onnx: bundled onnxruntime not needed on this platform
[ok  ] config: /home/<tÃº>/.config/crunchlog/config.toml
[fail] devices: UnsupportedPlatform: CrunchLog records on Windows and macOS; this is linux
[ok  ] models: /home/<tÃº>/.cache/crunchlog/models
[ok  ] summary: provider none; on PATH: claude, codex
[ok  ] ffmpeg: /usr/bin/ffmpeg
[ok  ] asr speed: 27.6x realtime (a 1-hour call takes about 2 min)
[ok  ] disk: 211.9 GB free at /home/<tÃº>/CrunchLog
Recording cannot start: fix platform, devices.
```

Elegir otras tarjetas de sonido: `wpctl status` lista los dispositivos y `wpctl inspect <id> | grep node.name` muestra el nombre. DespuÃ©s basta con usar `CRUNCHLOG_FAR_TARGET=<sink>` y `CRUNCHLOG_MIC_TARGET=<source>` antes de `crunchlog-linux start`.

## 6. Primera nota: el demo

El demo representa una reuniÃ³n inventada con tres personas ("Me" en el micrÃ³fono; Dana y Lee del otro lado), graba las dos pistas con una fuga de parlantes simulada, procesa todo en el pipeline real e imprime la ruta de la nota. No necesita micrÃ³fono.

```bash
crunchlog demo            # Windows / macOS
crunchlog-linux demo      # Linux
```

Salida real en Linux:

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
note: /home/<tÃº>/CrunchLog/notes/2026-10-05-1642-demo.md
```

Opciones: `--no-process` (solo graba el bundle), `--voices A,B,C`, `--list-voices`, `--no-bleed` (sin fuga simulada).

## 7. Grabar una reuniÃ³n de verdad

```bash
crunchlog toggle                 # empieza (Windows/macOS)
# ... reuniÃ³n ...
crunchlog toggle                 # se detiene; la nota sale en unos segundos

crunchlog-linux toggle           # lo mismo en Linux
crunchlog start --slug acme --speakers 3   # nombre en la carpeta + total de personas (incluyÃ©ndote)
crunchlog status                 # idle / recording
```

**Asignarlo a una tecla:**
- **Windows:** PowerToys Keyboard Manager o AutoHotkey ejecutando `crunchlogw toggle` (`crunchlogw` no abre ventana de consola). Stream Deck: acciÃ³n "System: Open" â†’ `crunchlog.exe toggle`.
- **macOS:** atajo de la app Atajos con "Ejecutar script de shell" `crunchlog toggle`, o Raycast / Hammerspoon.
- **Linux:** atajo personalizado de GNOME/KDE que apunte a `~/.local/bin/crunchlog-linux toggle`.
- **Bandeja con atajo global** (Windows/macOS): instala con `".[mcp,tray]"` y ejecuta `crunchlog tray --hotkey ...`.

Antes de la primera llamada, `crunchlog check-audio --tone` graba unos segundos y dice si las dos pistas estÃ¡n escuchando (Windows/macOS).

**Archivos que ya tienes** (mp3, m4a, mp4, wav): `crunchlog process archivo.mp4`. Todo entra como pista "far", asÃ­ que no hay "Me" y los hablantes empiezan en Speaker 2. Una carpeta vigilada: `crunchlog watch ~/Grabadora`. Lo probamos con el video de walkthrough del autor (2:26): **nota lista en 18 s**.

## 8. CÃ³mo queda la nota

Archivo `~/CrunchLog/notes/2026-10-05-1642-demo.md` (reuniÃ³n inventada del demo):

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

## Summary            â† solo con proveedor claude/codex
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

Junto a ella, en la carpeta de la grabaciÃ³n (`~/CrunchLog/recordings/<nombre>/`), quedan `far.wav`, `mic.wav`, `meta.json`, `words.json`, `turns.json`, `summary.md`, `pipeline.log`.

DespuÃ©s de grabar:

```bash
crunchlog speakers <grabaciÃ³n> "Speaker 2=Dana" "Speaker 3=Lee"   # pone nombres y rehace la nota
crunchlog note "el cliente quiere la propuesta para el viernes"     # tus anotaciones entran en el resumen
crunchlog export ~/CrunchLog/recordings/<grabaciÃ³n> --format srt    # srt|vtt|txt|json|csv|md
crunchlog open latest --obsidian
crunchlog rerender <grabaciÃ³n>                                      # rehace la nota sin transcribir de nuevo
```

## 9. Resumen y preguntas con Claude o Codex

El resumen no usa API de pago: CrunchLog llama a **tu CLI con sesiÃ³n iniciada** (`claude -p ...` o `codex`) con herramientas, MCP y comandos desactivados, es decir, sale de tu suscripciÃ³n.

```toml
# ~/.config/crunchlog/config.toml
[summary]
provider = "claude"        # none | claude | codex | auto
claude_model = "opus"      # opus | sonnet | haiku
claude_effort = "medium"
```

Medido aquÃ­: resumen del demo con Claude en **10,3 s** (1.285 caracteres: Summary, Decisions, Action items, Open questions).

```bash
crunchlog ask latest "What was decided about the beta launch date and size?"
```

Respuesta real (con citas clicables en el dashboard):

> The beta starts on **November 12 with 200 testers**, and it opens to everyone else two weeks later [01:13 Me]. ... Me thought 500 was too many with a crash the team already knew about [00:49 Me].

Plantillas de resumen por tipo de reuniÃ³n: `crunchlog templates list | use standup | which` (standup, sales call, interview...). Los prompts se pueden editar en la pÃ¡gina **Prompts** del dashboard.

## 10. Dashboard en el navegador

```bash
crunchlog dashboard            # http://127.0.0.1:47431/ (solo local; --port lo cambia; --no-browser no lo abre)
```

En la primera visita de cada navegador, usa el enlace con `?t=...` que imprime (es el inicio de sesiÃ³n local) y despuÃ©s guarda la direcciÃ³n simple en favoritos.

| PÃ¡gina | QuÃ© tiene |
|---|---|
| **Overview** | BotÃ³n Record/Stop, medidores de las dos pistas, tÃ­tulo, nÃºmero de hablantes, Ãºltimas grabaciones, disco y modelos |
| **Recordings** | Archivo de grabaciones, filtros (sin procesar, con problema), calendario |
| **GrabaciÃ³n** | Forma de onda de las dos pistas, quiÃ©n habla y cuÃ¡ndo, reproductor (1Ã—â€“2Ã—), transcripciÃ³n clicable, renombrar hablantes, resumen, export, "Process again" |
| **Notes** | Todas las notas de la carpeta |
| **Prompts** | Plantillas de resumen; cuÃ¡l estÃ¡ en uso |
| **Settings** | Carpetas, dispositivos, transcripciÃ³n, etiquetas de hablantes, limpieza, resumen (Opus medio con tu suscripciÃ³n), ask, live, notificaciones |
| **Doctor** | Las mismas comprobaciones de `crunchlog doctor` y el botÃ³n "Update now" |

En Linux, el botÃ³n **Record** del dashboard no funciona (usa el grabador nativo). Graba con `crunchlog-linux`, y el dashboard muestra y reproduce la grabaciÃ³n con normalidad.

![Dashboard: grabaciÃ³n del demo con las dos pistas](guia/assets/dash-demo.jpg)

## 11. Hoja de apoyo antes de la reuniÃ³n (`prep`)

```bash
crunchlog prep "acme"                     # reÃºne las notas de los Ãºltimos 90 dÃ­as con "acme" en el tÃ­tulo/participantes
crunchlog prep "acme" --calendar "Jue 14h, Ana y Bruno" --dry-run
```

Genera `<notas>/AAAA-MM-DD-acme-cheatsheet.md` con Ã­tems de acciÃ³n abiertos, decisiones anteriores, preguntas abiertas y de 3 a 5 preguntas guÃ­a `(qN)`. No llama a ningÃºn modelo. Con `[prep] enabled = true`, cuando la prÃ³xima nota de Acme queda lista, **marca solo** las preguntas que fueron respondidas. Los enlaces por cliente quedan en `~/.config/crunchlog/links/acme.md`.

## 12. MCP: preguntar por las reuniones dentro de Claude Code

```bash
claude mcp add crunchlog -- crunchlog mcp
```

DespuÃ©s basta con preguntar en Claude Code: *"Â¿quÃ© acordamos con Acme el martes?"* o *"empieza a grabar la reuniÃ³n"*. Probamos el servidor por stdio, y responde con **15 herramientas**:

`status`, `list_recordings`, `get_transcript`, `get_note`, `get_summary`, `search_notes`, `prep`, `cheatsheet`, `start_recording`, `stop_recording`, `toggle_recording`, `process`, `rename_speakers`, `export`, `doctor`.

En Codex y en Claude Desktop, registra el mismo comando `crunchlog mcp` (stdio). El zip tambiÃ©n trae un **plugin de Claude Code** (`plugins/crunchlog`) con skills de briefing e Ã­tems de acciÃ³n: copia la carpeta a un lugar fijo y ejecuta `claude plugin marketplace add ./crunchlog` y `claude plugin install crunchlog@crunchlog`.

AtenciÃ³n: lo que el cliente MCP lee de las notas va al proveedor de su modelo (Anthropic, OpenAI), como en cualquier sesiÃ³n.

## 13. Claude OS / Agentic OS

Si usas el **Claude OS de Jack Roberts** ([clase del Agentic OS](https://www.skool.com/aiautomationsbyjack/classroom/af686ad3?md=16da0f0bc87b4d399eadd0b1e69aabc5), solo para miembros):

```bash
crunchlog connect agentic-os --dry-run    # muestra lo que va a hacer
crunchlog connect agentic-os              # registra el MCP en Claude Code + crea ~/Documents/Obsidian/CrunchLog/
crunchlog connect agentic-os --status | --undo
```

A partir de ahÃ­, cada nota nueva se copia a esa bÃ³veda, aparece en la pÃ¡gina **Memory** de Claude OS y cualquier sesiÃ³n de Claude Code puede buscarla. (No ejecutamos este comando, porque modifica el registro MCP de Claude Code.)

## 14. Modo Live (alpha)

Desactivado por defecto. Cuando se activa, transmite **las dos pistas a AssemblyAI** (con tu clave y en tu cuenta, que es de pago) y envÃ­a las intervenciones y preguntas a tu Claude/Codex. Durante la llamada aparecen: la hoja de apoyo marcando las preguntas respondidas, resÃºmenes por bloque que se pliegan, la Ãºltima pregunta fijada y un "pregÃºntale a la reuniÃ³n". **La nota final sigue saliendo del pipeline local.** No lo actives en llamadas confidenciales.

```toml
[live]
enabled = true
provider = "assemblyai"
api_key = "..."     # tu clave; nunca la compartas
```

## 15. Todos los comandos

| Comando | Para quÃ© sirve |
|---|---|
| `toggle [--no-process]` | Enciende/apaga la grabaciÃ³n (el de la tecla) |
| `start [--slug X] [--speakers N]` / `stop [--no-process]` / `status [--json]` | Control manual |
| `process <carpeta-o-archivo> [--speakers N]` | Procesa un bundle de nuevo o importa audio/video |
| `devices` / `check-audio [--tone]` | Dispositivos y prueba de 2 pistas |
| `setup [--yes] [--notes P] [--far N] [--mic N] [--provider X]` | Primera configuraciÃ³n + modelos |
| `doctor [--skip-benchmark] [--json]` | ComprobaciÃ³n completa (exit 0 = ok) |
| `init-config` / `config-path` | Config predeterminada / dÃ³nde estÃ¡ |
| `demo [--no-process] [--voices A,B,C]` | ReuniÃ³n inventada â†’ nota |
| `dashboard [--port N] [--no-browser]` | Panel web local |
| `mcp` | Servidor MCP (stdio) |
| `ask <grabaciÃ³n\|latest> "pregunta" [--follow-up]` | Pregunta a la reuniÃ³n |
| `note "texto"` | Tus anotaciones de la grabaciÃ³n actual |
| `templates list\|use\|which` | Plantilla de resumen por tipo de reuniÃ³n |
| `speakers <grabaciÃ³n> "Speaker 2=Nombre"` / `rerender` / `open` | Posprocesamiento de la nota |
| `export <carpeta> --format srt\|vtt\|txt\|json\|csv\|md` | Exportar |
| `prep "cliente"` | Hoja de apoyo previa a la reuniÃ³n |
| `watch <carpeta>` / `watch-meetings` | Procesa lo que caiga en una carpeta / avisa cuando empieza una llamada |
| `tray [--hotkey K]` | Ãcono en la bandeja (extra `tray`) |
| `connect agentic-os` | Conecta con Claude OS |
| `live tail` / `live summarise` | Modo live (alpha) |
| `update [zip] [--check]` | Actualiza a partir del zip en la carpeta Descargas |

Linux (de este repo): `crunchlog-linux demo | start | stop | toggle | status | devices`.

## 16. ConfiguraciÃ³n

Archivo: `~/.config/crunchlog/config.toml` (o `$CRUNCHLOG_CONFIG`, o `--config`). Los campos principales:

```toml
[paths]
recordings = "~/CrunchLog/recordings"
notes = "~/CrunchLog/notes"          # puede ser una carpeta dentro de la bÃ³veda de Obsidian
models = "~/.cache/crunchlog/models"

[audio]
far_device = ""                      # vacÃ­o = predeterminado del sistema
mic_device = ""

[asr]
model = "nemo-parakeet-tdt-0.6b-v2"  # inglÃ©s
quantization = "int8"                # o "none" (fp32, 4x RAM)

[diarization]
far_track = true
max_speakers = 0                     # 0 = automÃ¡tico

[speakers]
me_label = "Me"
them_label = "Speaker"

[gate]
enabled = true
margin_db = 3.0                      # sÃºbelo si tu mic capta mucho eco de los parlantes

[cleanup]
fillers = ["um", "umm", "uhm", "uh", "uhh"]
glossary = "~/.config/crunchlog/glossary.txt"   # "Quillery => Quillory", uno por lÃ­nea

[summary]
provider = "none"                    # none | claude | codex | auto
template = "~/.config/crunchlog/summary-prompt.md"

[dashboard]
port = 47431

[prep]
enabled = false
```

Consejo: el glosario corrige nombres que el ASR siempre se equivoca (en el demo, "Quillory" saliÃ³ como "Quillery").

## 17. Privacidad: quÃ© sale del equipo

- **Audio y carpetas de grabaciÃ³n: nunca salen.** Grabar y transcribir no abre ninguna conexiÃ³n.
- **El texto de la reuniÃ³n sale solo** si usas resumen o `ask` (va a Anthropic/OpenAI por tu CLI), un cliente MCP, o el modo Live (en ese caso el audio va a AssemblyAI).
- **Descargas:** solo los modelos, una vez (Hugging Face y releases de sherpa-onnx en GitHub).
- **Modo totalmente privado:** `provider = "none"` y `[live] enabled = false`.

## 18. Problemas y soluciones

| SÃ­ntoma | Causa / soluciÃ³n |
|---|---|
| `crunchlog: command not found` | `uv tool update-shell` y abre otra terminal, o usa `uv tool run crunchlog ...` |
| Pista far muda (macOS) | Falta el permiso "GrabaciÃ³n de pantalla y audio del sistema" para `crunchlog-audio`. ConcÃ©delo y graba de nuevo |
| Procesar falla, grabar funciona (Windows) | `doctor` muestra `sherpa-onnx ... bundled onnxruntime missing`. Ejecuta `uv tool install --python 3.12 --reinstall ".[mcp]"` en la carpeta del zip |
| `Access is denied` al reinstalar (Windows) | Cierra el tray y el dashboard antes |
| Hablantes unidos en uno solo | `crunchlog process <carpeta> --speakers N` (N te cuenta a ti) |
| Puerto 47431 ocupado | `crunchlog dashboard --port 47500` o `[dashboard] port` |
| **Linux:** `no recorder backend for this platform` | Es lo esperado. Usa `crunchlog-linux start/stop/toggle` |
| **Linux:** `crunchlog demo` dice que solo habla en Windows/macOS | Usa `crunchlog-linux demo` (Piper) |
| **Linux:** far vacÃ­o | Comprueba con `crunchlog-linux devices`; si el sonido sale por otra tarjeta, usa `CRUNCHLOG_FAR_TARGET=<node.name>` |
| **Linux:** mic sin palabras en una sesiÃ³n remota (RDP) | La entrada de RDP no tiene micrÃ³fono; usa una entrada real con `CRUNCHLOG_MIC_TARGET` |
| Nota de archivo importado sin "Me" | Es normal: un archivo Ãºnico se convierte solo en pista far |

Los problemas de macOS estÃ¡n detallados en `docs/mac-helper.md` dentro del zip, y los del demo en `docs/features/demo.md`.

## 19. Actualizar y desinstalar

- **Actualizar:** descarga el zip nuevo en la carpeta Descargas y haz clic en **Update CrunchLog** (bandeja), en **Update now** (Doctor del dashboard) o ejecuta `crunchlog update`. La config, las grabaciones, las notas y el inicio de sesiÃ³n del dashboard se conservan. En las primeras versiones, sin el comando `update`, cierra todo y ejecuta `uv tool install --python 3.12 --reinstall ".[mcp]"` en la carpeta nueva.
- **Desinstalar:** `uv tool uninstall crunchlog`, despuÃ©s borra `~/.cache/crunchlog` (modelos) y `~/.config/crunchlog` (config). Tus grabaciones y notas se quedan donde estÃ¡n. Los extras de Linux se quitan con `uv tool uninstall piper-tts` y `rm ~/.local/bin/crunchlog-linux`.

---

## Licencia

**CrunchLog** es Â© 2026 Christian Landsteiner, bajo la **CrunchLog Evaluation Licence**. Permite descargar, instalar y usar en tus equipos para uso personal y evaluaciÃ³n, ademÃ¡s de leer y modificar el cÃ³digo para ese fin. **ProhÃ­be** redistribuir (incluso en un repositorio pÃºblico), vender u ofrecer como servicio, y quitar el crÃ©dito a Claude OS de Jack Roberts. Por eso este repositorio **no** contiene el zip, el cÃ³digo ni los videos del autor. Contacto para otros usos: el correo que aparece en el `LICENSE` dentro del zip.

El contenido de este repositorio (esta guÃ­a, la guÃ­a en `guia/` y los scripts en `linux/`) es de ARCKHÉ. Los scripts de `linux/` solo funcionan con un CrunchLog que tÃº mismo descargaste e instalaste.
