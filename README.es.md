# CrunchLog: guêÂ­a completa de uso (Windows, macOS y Linux)

[![CrunchLog: reuniones locales](guia/assets/capa/capa.png)](https://linnoff88-dev.github.io/arckhe-crunchlog/

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## ê°Å¸ââ GuêÂ­a de uso

GuêÂ­a completa (landing + paso a paso): **https://linnoff88-dev.github.io/arckhe-crunchlog/

**CrunchLog** graba reuniones y genera notas en Markdown **sin salir de tu equipo**. Pulsas una tecla cuando empieza la llamada y otra vez cuando termina. Unos segundos despuêÂ©s aparece una nota con cada intervenciêÂ³n marcada por persona ("Me" eres têÂº, "Speaker 2", "Speaker 3"... son los demêÂ¡s). No entra ningêÂºn bot en la llamada, no necesita cuenta ni clave de API.

- Autor: **Christian Landsteiner**. VersiêÂ³n probada aquêÂ­: **2.0.0a1** (build `1daf268`, 04/10/2026).
- Origen: post en la comunidad *AI Automations by Jack* (Skool), [CrunchLog: live meeting co-pilot + fully local private mode for Claude Code, Codex and Agentic OS](https://www.skool.com/aiautomationsbyjack/crunchlog-live-meeting-co-pilot-fully-local-private-mode-for-claude-code-codex-and-agentic-os-windows-mac?p=e0359d6f). El zip estêÂ¡ adjunto allêÂ­, solo para miembros.
- La integraciêÂ³n con **Claude OS** es de **Jack Roberts** ([clase del Agentic OS](https://www.skool.com/aiautomationsbyjack/classroom/af686ad3?md=16da0f0bc87b4d399eadd0b1e69aabc5), solo para miembros). La licencia de CrunchLog exige mantener ese crêÂ©dito.

> **Este repositorio no contiene CrunchLog.** La licencia es de evaluaciêÂ³n y prohêÂ­be redistribuir el software (mira [Licencia](#licencia)). AquêÂ­ solo estêÂ¡n esta guêÂ­a, escrita por nosotros, y los scripts propios para Linux en [`linux/`](linux/). Para usarlo, descarga el zip en el post de Skool.

---

## êÂndice

1. [QuêÂ© hace](#1-quêÂ©-hace)
2. [CêÂ³mo funciona por dentro](#2-cêÂ³mo-funciona-por-dentro)
3. [Requisitos](#3-requisitos)
4. [Instalar en Windows o macOS](#4-instalar-en-windows-o-macos)
5. [Instalar en Linux (probado)](#5-instalar-en-linux-probado)
6. [Primera nota: el demo](#6-primera-nota-el-demo)
7. [Grabar una reuniêÂ³n de verdad](#7-grabar-una-reuniêÂ³n-de-verdad)
8. [CêÂ³mo queda la nota](#8-cêÂ³mo-queda-la-nota)
9. [Resumen y preguntas con Claude o Codex](#9-resumen-y-preguntas-con-claude-o-codex)
10. [Dashboard en el navegador](#10-dashboard-en-el-navegador)
11. [Hoja de apoyo antes de la reuniêÂ³n (`prep`)](#11-hoja-de-apoyo-antes-de-la-reuniêÂ³n-prep)
12. [MCP: preguntar por las reuniones dentro de Claude Code](#12-mcp-preguntar-por-las-reuniones-dentro-de-claude-code)
13. [Claude OS / Agentic OS](#13-claude-os--agentic-os)
14. [Modo Live (alpha)](#14-modo-live-alpha)
15. [Todos los comandos](#15-todos-los-comandos)
16. [ConfiguraciêÂ³n](#16-configuraciêÂ³n)
17. [Privacidad: quêÂ© sale del equipo](#17-privacidad-quêÂ©-sale-del-equipo)
18. [Problemas y soluciones](#18-problemas-y-soluciones)
19. [Actualizar y desinstalar](#19-actualizar-y-desinstalar)
20. [Licencia](#licencia)

---

## 1. QuêÂ© hace

| FunciêÂ³n | CêÂ³mo es | Estado |
|---|---|---|
| **Dos pistas sin driver** | Graba lo que sale por los parlantes (el "far": Zoom, Meet, YouTube) separado del micrêÂ³fono (el "mic"). AsêÂ­ sabe quêÂ© palabras son tuyas. No necesita VoiceMeeter ni BlackHole. | estable |
| **Una tecla** | `crunchlog toggle` enciende y apaga. Se puede asignar a un atajo, al Stream Deck o al dashboard. | estable |
| **Nota en Markdown** | En la carpeta de notas (funciona bien con Obsidian), con cada intervenciêÂ³n marcada y tiempo `[mm:ss]`. | estable |
| **TranscripciêÂ³n local** | Parakeet TDT 0.6B v2 (NVIDIA, int8, ONNX) en la CPU. Medido aquêÂ­: **27,6êâ el tiempo real** (1 h de llamada en ~2 min). | estable |
| **SeparaciêÂ³n de hablantes** | pyannote segmentation 3.0 + TitaNet (sherpa-onnx) en la pista "far". | estable |
| **Resumen e êÂ­tems de acciêÂ³n** | Con tu sesiêÂ³n de **Claude Code** o de **Codex** (suscripciêÂ³n, sin API de pago). | experimental |
| **Preguntar a la reuniêÂ³n** (`ask`) | Las respuestas citan `[mm:ss Hablante]`. | experimental |
| **Hoja de apoyo** (`prep`) | ReêÂºne pendientes, decisiones y preguntas abiertas de las êÂºltimas notas de un cliente. Sin modelo. | experimental |
| **Servidor MCP** | Claude Code / Codex / Claude Desktop leen y buscan tus reuniones e inician grabaciones. | experimental |
| **Dashboard** | Grabador, forma de onda, transcripciêÂ³n clicable, renombrar hablantes, prompts, configuraciêÂ³n, doctor. | experimental |
| **Live co-pilot** | TranscripciêÂ³n en vivo con AssemblyAI (tu cuenta) y resumen durante la llamada. **Desactivado por defecto.** | alpha |

LêÂ­mites de esta versiêÂ³n: **solo inglêÂ©s**, la primera configuraciêÂ³n descarga **~700 MB** de modelos, y en macOS exige **14.2+ en Apple Silicon**. Todo lo que va mêÂ¡s allêÂ¡ de grabar y generar la nota es experimental.

## 2. CêÂ³mo funciona por dentro

```
 tecla / dashboard / MCP
          ê¢ââ
          ê¢âÂ¼
  ê¢âÅê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ grabaciêÂ³n (Windows: WASAPI êÂ· macOS: CoreAudio êÂ· Linux: nuestro pw-record) ê¢âÂ
  ê¢ââ  far.wav  ê¢â Â lo que oyes            mic.wav ê¢â Â lo que dices         meta.json (reloj)       ê¢ââ
  ê¢ââê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ = 1 "bundle" (una carpeta por reuniêÂ³n) ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢ââ¬ê¢âË
          ê¢ââ
          ê¢âÂ¼  crunchlog process  (todo local, CPU)
  VAD (silero) ê¢â â ASR (Parakeet) por pista ê¢â â "gate" quita del mic el sonido que se colêÂ³ de los parlantes
          ê¢â â separaciêÂ³n de hablantes en el far ê¢â â intervenciones (turns.json) ê¢â â limpieza ("um", "uh", glosario)
          ê¢ââ
          ê¢âÅê¢ââ¬ê¢ââ¬ê¢âÂº nota Markdown en la carpeta de notas  (~/CrunchLog/notes/AAAA-MM-DD-HHMM-slug.md)
          ê¢ââê¢ââ¬ê¢ââ¬ê¢âÂº opcional: resumen / ask con `claude -p` o `codex` (tu suscripciêÂ³n)
```

El "truco de las dos pistas": como el micrêÂ³fono se graba por separado, todo lo que viene de êÂ©l eres **têÂº** ("Me"). La separaciêÂ³n por IA solo tiene que distinguir a las personas del otro lado. Si el sonido de los parlantes se cuela en el micrêÂ³fono, el *gate* compara las pistas y descarta del mic las palabras que eran eco (en el demo fueron 262 de 396 palabras descartadas, que eran justamente el eco simulado).

## 3. Requisitos

| | Windows | macOS | Linux |
|---|---|---|---|
| Sistema | 10 u 11 | 14.2+ Apple Silicon | **no soportado oficialmente**; funciona con los scripts de este repo (probado en Ubuntu aarch64 con PipeWire) |
| Grabar | WASAPI, nativo | helper `crunchlog-audio` (viene listo en el zip) | `pw-record` (PipeWire) con nuestro `crunchlog-linux` |
| Demo con voz | System.Speech | `say` | Piper (instalado por nuestro script) |
| Siempre | [uv](https://docs.astral.sh/uv/) (descarga Python 3.12 por sêÂ­ solo), ~1 GB libre para modelos | | |
| Opcional | `ffmpeg` (importar mp3/mp4), Claude Code o Codex con sesiêÂ³n iniciada (resumen/ask) | | |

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

1. Descarga `crunchlog-2.0.0a1.zip` en el post de Skool y descomprêÂ­melo.
2. **Camino mêÂ¡s fêÂ¡cil (lo recomienda el autor):** abre una terminal en la carpeta, ejecuta `claude` y pega:

   ```
   I have extracted CrunchLog into this folder. Read START-HERE.md and AGENTS.md and install it for me, then run the demo so I get my first note.
   ```

   Claude Code sigue el `AGENTS.md` del zip: revisa uv y Python, instala, hace cuatro preguntas (carpeta de notas, dispositivo "far", micrêÂ³fono, proveedor de resumen), ejecuta el `doctor` y termina con el `demo`.
3. **Camino manual (cuatro comandos, dentro de la carpeta descomprimida):**

   ```bash
   uv tool install --python 3.12 ".[mcp]"
   crunchlog setup        # Enter acepta los valores por defecto; --yes no pregunta nada
   crunchlog doctor       # exit 0 y ninguna lêÂ­nea [fail] = puedes grabar
   crunchlog demo         # tu primera nota en ~1 min
   ```

- `".[mcp]"` ya incluye el servidor MCP. Para el êÂ­cono en la bandeja: `".[mcp,tray]"`.
- Si no se encuentra `crunchlog`: `uv tool update-shell` y abre otra terminal (o usa `uv tool run crunchlog ...`).
- **macOS:** la primera grabaciêÂ³n pide dos permisos para `crunchlog-audio` (no para la Terminal): **MicrêÂ³fono** y **GrabaciêÂ³n de pantalla y audio del sistema**. Sin el segundo, la pista far sale muda. Si Gatekeeper bloquea el helper, ejecuta `xattr -cr .` **solo en la carpeta descomprimida**.

## 5. Instalar en Linux (probado)

CrunchLog 2.0.0a1 no graba en Linux (`crunchlog devices` ê¢â â *no recorder backend for this platform*), pero **todo lo demêÂ¡s corre**: transcripciêÂ³n, separaciêÂ³n de hablantes, nota, resumen, ask, export, prep, dashboard y MCP. Lo probamos en **Ubuntu, ARM64 (aarch64), PipeWire**, y las dependencias se instalaron sin ningêÂºn parche. Para cubrir las dos lagunas (grabar y demo), este repo trae [`linux/`](linux/):

| Archivo | Para quêÂ© sirve |
|---|---|
| `linux/recorder_linux.py` | Grabador de dos pistas con `pw-record`: monitor de la salida predeterminada ê¢â â `far.wav`, entrada predeterminada ê¢â â `mic.wav`, `meta.json` segêÂºn el contrato oficial (`bundle_version: 2`). Al hacer `stop`, llama al pipeline oficial. |
| `linux/demo_linux.py` | El mismo `crunchlog demo` (mismo guion, mismo montaje, mismo pipeline), solo cambiando la voz del sistema por **Piper**. No modifica el cêÂ³digo de CrunchLog. |
| `linux/crunchlog-linux` | Atajo: `demo`, `start`, `stop`, `toggle`, `status`, `devices`. |
| `linux/instalar-extras-linux.sh` | Instala Piper + 3 voces en inglêÂ©s (~190 MB) y pone `crunchlog-linux` en `~/.local/bin`. |

Paso a paso (exactamente lo que ejecutamos):

```bash
# 1. CrunchLog (dentro de la carpeta descomprimida del zip)
uv tool install --python 3.12 ".[mcp]"
crunchlog --version          # crunchlog 2.0.0a1 (build 1daf268 of 2026-10-04)

# 2. Setup sin preguntas (en Linux no hay lista de dispositivos para elegir)
crunchlog setup --yes --provider none      # descarga los ~700 MB de modelos

# 3. Extras de este repo
git clone https://github.com/linnoff88-dev/arckhe-crunchlog && bash arckhe-crunchlog/linux/instalar-extras-linux.sh

# 4. Comprobar
crunchlog doctor
```

Salida real del `doctor` en Linux: las dos lêÂ­neas `[fail]` son solo de la grabaciêÂ³n nativa, que `crunchlog-linux` reemplaza.

```
[fail] platform: linux: CrunchLog records on Windows and macOS only
[ok  ] python: Python 3.12.3
[ok  ] sherpa-onnx: bundled onnxruntime not needed on this platform
[ok  ] config: /home/<têÂº>/.config/arckhe-crunchlog/config.toml
[fail] devices: UnsupportedPlatform: CrunchLog records on Windows and macOS; this is linux
[ok  ] models: /home/<têÂº>/.cache/arckhe-crunchlog/models
[ok  ] summary: provider none; on PATH: claude, codex
[ok  ] ffmpeg: /usr/bin/ffmpeg
[ok  ] asr speed: 27.6x realtime (a 1-hour call takes about 2 min)
[ok  ] disk: 211.9 GB free at /home/<têÂº>/CrunchLog
Recording cannot start: fix platform, devices.
```

Elegir otras tarjetas de sonido: `wpctl status` lista los dispositivos y `wpctl inspect <id> | grep node.name` muestra el nombre. DespuêÂ©s basta con usar `CRUNCHLOG_FAR_TARGET=<sink>` y `CRUNCHLOG_MIC_TARGET=<source>` antes de `crunchlog-linux start`.

## 6. Primera nota: el demo

El demo representa una reuniêÂ³n inventada con tres personas ("Me" en el micrêÂ³fono; Dana y Lee del otro lado), graba las dos pistas con una fuga de parlantes simulada, procesa todo en el pipeline real e imprime la ruta de la nota. No necesita micrêÂ³fono.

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
note: /home/<têÂº>/CrunchLog/notes/2026-10-05-1642-demo.md
```

Opciones: `--no-process` (solo graba el bundle), `--voices A,B,C`, `--list-voices`, `--no-bleed` (sin fuga simulada).

## 7. Grabar una reuniêÂ³n de verdad

```bash
crunchlog toggle                 # empieza (Windows/macOS)
# ... reuniêÂ³n ...
crunchlog toggle                 # se detiene; la nota sale en unos segundos

crunchlog-linux toggle           # lo mismo en Linux
crunchlog start --slug acme --speakers 3   # nombre en la carpeta + total de personas (incluyêÂ©ndote)
crunchlog status                 # idle / recording
```

**Asignarlo a una tecla:**
- **Windows:** PowerToys Keyboard Manager o AutoHotkey ejecutando `crunchlogw toggle` (`crunchlogw` no abre ventana de consola). Stream Deck: acciêÂ³n "System: Open" ê¢â â `crunchlog.exe toggle`.
- **macOS:** atajo de la app Atajos con "Ejecutar script de shell" `crunchlog toggle`, o Raycast / Hammerspoon.
- **Linux:** atajo personalizado de GNOME/KDE que apunte a `~/.local/bin/crunchlog-linux toggle`.
- **Bandeja con atajo global** (Windows/macOS): instala con `".[mcp,tray]"` y ejecuta `crunchlog tray --hotkey ...`.

Antes de la primera llamada, `crunchlog check-audio --tone` graba unos segundos y dice si las dos pistas estêÂ¡n escuchando (Windows/macOS).

**Archivos que ya tienes** (mp3, m4a, mp4, wav): `crunchlog process archivo.mp4`. Todo entra como pista "far", asêÂ­ que no hay "Me" y los hablantes empiezan en Speaker 2. Una carpeta vigilada: `crunchlog watch ~/Grabadora`. Lo probamos con el video de walkthrough del autor (2:26): **nota lista en 18 s**.

## 8. CêÂ³mo queda la nota

Archivo `~/CrunchLog/notes/2026-10-05-1642-demo.md` (reuniêÂ³n inventada del demo):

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

## Summary            ê¢â Â solo con proveedor claude/codex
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

Junto a ella, en la carpeta de la grabaciêÂ³n (`~/CrunchLog/recordings/<nombre>/`), quedan `far.wav`, `mic.wav`, `meta.json`, `words.json`, `turns.json`, `summary.md`, `pipeline.log`.

DespuêÂ©s de grabar:

```bash
crunchlog speakers <grabaciêÂ³n> "Speaker 2=Dana" "Speaker 3=Lee"   # pone nombres y rehace la nota
crunchlog note "el cliente quiere la propuesta para el viernes"     # tus anotaciones entran en el resumen
crunchlog export ~/CrunchLog/recordings/<grabaciêÂ³n> --format srt    # srt|vtt|txt|json|csv|md
crunchlog open latest --obsidian
crunchlog rerender <grabaciêÂ³n>                                      # rehace la nota sin transcribir de nuevo
```

## 9. Resumen y preguntas con Claude o Codex

El resumen no usa API de pago: CrunchLog llama a **tu CLI con sesiêÂ³n iniciada** (`claude -p ...` o `codex`) con herramientas, MCP y comandos desactivados, es decir, sale de tu suscripciêÂ³n.

```toml
# ~/.config/arckhe-crunchlog/config.toml
[summary]
provider = "claude"        # none | claude | codex | auto
claude_model = "opus"      # opus | sonnet | haiku
claude_effort = "medium"
```

Medido aquêÂ­: resumen del demo con Claude en **10,3 s** (1.285 caracteres: Summary, Decisions, Action items, Open questions).

```bash
crunchlog ask latest "What was decided about the beta launch date and size?"
```

Respuesta real (con citas clicables en el dashboard):

> The beta starts on **November 12 with 200 testers**, and it opens to everyone else two weeks later [01:13 Me]. ... Me thought 500 was too many with a crash the team already knew about [00:49 Me].

Plantillas de resumen por tipo de reuniêÂ³n: `crunchlog templates list | use standup | which` (standup, sales call, interview...). Los prompts se pueden editar en la pêÂ¡gina **Prompts** del dashboard.

## 10. Dashboard en el navegador

```bash
crunchlog dashboard            # http://127.0.0.1:47431/ (solo local; --port lo cambia; --no-browser no lo abre)
```

En la primera visita de cada navegador, usa el enlace con `?t=...` que imprime (es el inicio de sesiêÂ³n local) y despuêÂ©s guarda la direcciêÂ³n simple en favoritos.

| PêÂ¡gina | QuêÂ© tiene |
|---|---|
| **Overview** | BotêÂ³n Record/Stop, medidores de las dos pistas, têÂ­tulo, nêÂºmero de hablantes, êÂºltimas grabaciones, disco y modelos |
| **Recordings** | Archivo de grabaciones, filtros (sin procesar, con problema), calendario |
| **GrabaciêÂ³n** | Forma de onda de las dos pistas, quiêÂ©n habla y cuêÂ¡ndo, reproductor (1êâê¢â¬â2êâ), transcripciêÂ³n clicable, renombrar hablantes, resumen, export, "Process again" |
| **Notes** | Todas las notas de la carpeta |
| **Prompts** | Plantillas de resumen; cuêÂ¡l estêÂ¡ en uso |
| **Settings** | Carpetas, dispositivos, transcripciêÂ³n, etiquetas de hablantes, limpieza, resumen (Opus medio con tu suscripciêÂ³n), ask, live, notificaciones |
| **Doctor** | Las mismas comprobaciones de `crunchlog doctor` y el botêÂ³n "Update now" |

En Linux, el botêÂ³n **Record** del dashboard no funciona (usa el grabador nativo). Graba con `crunchlog-linux`, y el dashboard muestra y reproduce la grabaciêÂ³n con normalidad.

![Dashboard: grabaciêÂ³n del demo con las dos pistas](guia/assets/dash-demo.jpg)

## 11. Hoja de apoyo antes de la reuniêÂ³n (`prep`)

```bash
crunchlog prep "acme"                     # reêÂºne las notas de los êÂºltimos 90 dêÂ­as con "acme" en el têÂ­tulo/participantes
crunchlog prep "acme" --calendar "Jue 14h, Ana y Bruno" --dry-run
```

Genera `<notas>/AAAA-MM-DD-acme-cheatsheet.md` con êÂ­tems de acciêÂ³n abiertos, decisiones anteriores, preguntas abiertas y de 3 a 5 preguntas guêÂ­a `(qN)`. No llama a ningêÂºn modelo. Con `[prep] enabled = true`, cuando la prêÂ³xima nota de Acme queda lista, **marca solo** las preguntas que fueron respondidas. Los enlaces por cliente quedan en `~/.config/arckhe-crunchlog/links/acme.md`.

## 12. MCP: preguntar por las reuniones dentro de Claude Code

```bash
claude mcp add crunchlog -- crunchlog mcp
```

DespuêÂ©s basta con preguntar en Claude Code: *"êÂ¿quêÂ© acordamos con Acme el martes?"* o *"empieza a grabar la reuniêÂ³n"*. Probamos el servidor por stdio, y responde con **15 herramientas**:

`status`, `list_recordings`, `get_transcript`, `get_note`, `get_summary`, `search_notes`, `prep`, `cheatsheet`, `start_recording`, `stop_recording`, `toggle_recording`, `process`, `rename_speakers`, `export`, `doctor`.

En Codex y en Claude Desktop, registra el mismo comando `crunchlog mcp` (stdio). El zip tambiêÂ©n trae un **plugin de Claude Code** (`plugins/crunchlog`) con skills de briefing e êÂ­tems de acciêÂ³n: copia la carpeta a un lugar fijo y ejecuta `claude plugin marketplace add ./crunchlog` y `claude plugin install crunchlog@crunchlog`.

AtenciêÂ³n: lo que el cliente MCP lee de las notas va al proveedor de su modelo (Anthropic, OpenAI), como en cualquier sesiêÂ³n.

## 13. Claude OS / Agentic OS

Si usas el **Claude OS de Jack Roberts** ([clase del Agentic OS](https://www.skool.com/aiautomationsbyjack/classroom/af686ad3?md=16da0f0bc87b4d399eadd0b1e69aabc5), solo para miembros):

```bash
crunchlog connect agentic-os --dry-run    # muestra lo que va a hacer
crunchlog connect agentic-os              # registra el MCP en Claude Code + crea ~/Documents/Obsidian/CrunchLog/
crunchlog connect agentic-os --status | --undo
```

A partir de ahêÂ­, cada nota nueva se copia a esa bêÂ³veda, aparece en la pêÂ¡gina **Memory** de Claude OS y cualquier sesiêÂ³n de Claude Code puede buscarla. (No ejecutamos este comando, porque modifica el registro MCP de Claude Code.)

## 14. Modo Live (alpha)

Desactivado por defecto. Cuando se activa, transmite **las dos pistas a AssemblyAI** (con tu clave y en tu cuenta, que es de pago) y envêÂ­a las intervenciones y preguntas a tu Claude/Codex. Durante la llamada aparecen: la hoja de apoyo marcando las preguntas respondidas, resêÂºmenes por bloque que se pliegan, la êÂºltima pregunta fijada y un "pregêÂºntale a la reuniêÂ³n". **La nota final sigue saliendo del pipeline local.** No lo actives en llamadas confidenciales.

```toml
[live]
enabled = true
provider = "assemblyai"
api_key = "..."     # tu clave; nunca la compartas
```

## 15. Todos los comandos

| Comando | Para quêÂ© sirve |
|---|---|
| `toggle [--no-process]` | Enciende/apaga la grabaciêÂ³n (el de la tecla) |
| `start [--slug X] [--speakers N]` / `stop [--no-process]` / `status [--json]` | Control manual |
| `process <carpeta-o-archivo> [--speakers N]` | Procesa un bundle de nuevo o importa audio/video |
| `devices` / `check-audio [--tone]` | Dispositivos y prueba de 2 pistas |
| `setup [--yes] [--notes P] [--far N] [--mic N] [--provider X]` | Primera configuraciêÂ³n + modelos |
| `doctor [--skip-benchmark] [--json]` | ComprobaciêÂ³n completa (exit 0 = ok) |
| `init-config` / `config-path` | Config predeterminada / dêÂ³nde estêÂ¡ |
| `demo [--no-process] [--voices A,B,C]` | ReuniêÂ³n inventada ê¢â â nota |
| `dashboard [--port N] [--no-browser]` | Panel web local |
| `mcp` | Servidor MCP (stdio) |
| `ask <grabaciêÂ³n\|latest> "pregunta" [--follow-up]` | Pregunta a la reuniêÂ³n |
| `note "texto"` | Tus anotaciones de la grabaciêÂ³n actual |
| `templates list\|use\|which` | Plantilla de resumen por tipo de reuniêÂ³n |
| `speakers <grabaciêÂ³n> "Speaker 2=Nombre"` / `rerender` / `open` | Posprocesamiento de la nota |
| `export <carpeta> --format srt\|vtt\|txt\|json\|csv\|md` | Exportar |
| `prep "cliente"` | Hoja de apoyo previa a la reuniêÂ³n |
| `watch <carpeta>` / `watch-meetings` | Procesa lo que caiga en una carpeta / avisa cuando empieza una llamada |
| `tray [--hotkey K]` | êÂcono en la bandeja (extra `tray`) |
| `connect agentic-os` | Conecta con Claude OS |
| `live tail` / `live summarise` | Modo live (alpha) |
| `update [zip] [--check]` | Actualiza a partir del zip en la carpeta Descargas |

Linux (de este repo): `crunchlog-linux demo | start | stop | toggle | status | devices`.

## 16. ConfiguraciêÂ³n

Archivo: `~/.config/arckhe-crunchlog/config.toml` (o `$CRUNCHLOG_CONFIG`, o `--config`). Los campos principales:

```toml
[paths]
recordings = "~/CrunchLog/recordings"
notes = "~/CrunchLog/notes"          # puede ser una carpeta dentro de la bêÂ³veda de Obsidian
models = "~/.cache/arckhe-crunchlog/models"

[audio]
far_device = ""                      # vacêÂ­o = predeterminado del sistema
mic_device = ""

[asr]
model = "nemo-parakeet-tdt-0.6b-v2"  # inglêÂ©s
quantization = "int8"                # o "none" (fp32, 4x RAM)

[diarization]
far_track = true
max_speakers = 0                     # 0 = automêÂ¡tico

[speakers]
me_label = "Me"
them_label = "Speaker"

[gate]
enabled = true
margin_db = 3.0                      # sêÂºbelo si tu mic capta mucho eco de los parlantes

[cleanup]
fillers = ["um", "umm", "uhm", "uh", "uhh"]
glossary = "~/.config/arckhe-crunchlog/glossary.txt"   # "Quillery => Quillory", uno por lêÂ­nea

[summary]
provider = "none"                    # none | claude | codex | auto
template = "~/.config/arckhe-crunchlog/summary-prompt.md"

[dashboard]
port = 47431

[prep]
enabled = false
```

Consejo: el glosario corrige nombres que el ASR siempre se equivoca (en el demo, "Quillory" saliêÂ³ como "Quillery").

## 17. Privacidad: quêÂ© sale del equipo

- **Audio y carpetas de grabaciêÂ³n: nunca salen.** Grabar y transcribir no abre ninguna conexiêÂ³n.
- **El texto de la reuniêÂ³n sale solo** si usas resumen o `ask` (va a Anthropic/OpenAI por tu CLI), un cliente MCP, o el modo Live (en ese caso el audio va a AssemblyAI).
- **Descargas:** solo los modelos, una vez (Hugging Face y releases de sherpa-onnx en GitHub).
- **Modo totalmente privado:** `provider = "none"` y `[live] enabled = false`.

## 18. Problemas y soluciones

| SêÂ­ntoma | Causa / soluciêÂ³n |
|---|---|
| `crunchlog: command not found` | `uv tool update-shell` y abre otra terminal, o usa `uv tool run crunchlog ...` |
| Pista far muda (macOS) | Falta el permiso "GrabaciêÂ³n de pantalla y audio del sistema" para `crunchlog-audio`. ConcêÂ©delo y graba de nuevo |
| Procesar falla, grabar funciona (Windows) | `doctor` muestra `sherpa-onnx ... bundled onnxruntime missing`. Ejecuta `uv tool install --python 3.12 --reinstall ".[mcp]"` en la carpeta del zip |
| `Access is denied` al reinstalar (Windows) | Cierra el tray y el dashboard antes |
| Hablantes unidos en uno solo | `crunchlog process <carpeta> --speakers N` (N te cuenta a ti) |
| Puerto 47431 ocupado | `crunchlog dashboard --port 47500` o `[dashboard] port` |
| **Linux:** `no recorder backend for this platform` | Es lo esperado. Usa `crunchlog-linux start/stop/toggle` |
| **Linux:** `crunchlog demo` dice que solo habla en Windows/macOS | Usa `crunchlog-linux demo` (Piper) |
| **Linux:** far vacêÂ­o | Comprueba con `crunchlog-linux devices`; si el sonido sale por otra tarjeta, usa `CRUNCHLOG_FAR_TARGET=<node.name>` |
| **Linux:** mic sin palabras en una sesiêÂ³n remota (RDP) | La entrada de RDP no tiene micrêÂ³fono; usa una entrada real con `CRUNCHLOG_MIC_TARGET` |
| Nota de archivo importado sin "Me" | Es normal: un archivo êÂºnico se convierte solo en pista far |

Los problemas de macOS estêÂ¡n detallados en `docs/mac-helper.md` dentro del zip, y los del demo en `docs/features/demo.md`.

## 19. Actualizar y desinstalar

- **Actualizar:** descarga el zip nuevo en la carpeta Descargas y haz clic en **Update CrunchLog** (bandeja), en **Update now** (Doctor del dashboard) o ejecuta `crunchlog update`. La config, las grabaciones, las notas y el inicio de sesiêÂ³n del dashboard se conservan. En las primeras versiones, sin el comando `update`, cierra todo y ejecuta `uv tool install --python 3.12 --reinstall ".[mcp]"` en la carpeta nueva.
- **Desinstalar:** `uv tool uninstall crunchlog`, despuêÂ©s borra `~/.cache/crunchlog` (modelos) y `~/.config/crunchlog` (config). Tus grabaciones y notas se quedan donde estêÂ¡n. Los extras de Linux se quitan con `uv tool uninstall piper-tts` y `rm ~/.local/bin/crunchlog-linux`.

---

## Licencia

**CrunchLog** es êÂ© 2026 Christian Landsteiner, bajo la **CrunchLog Evaluation Licence**. Permite descargar, instalar y usar en tus equipos para uso personal y evaluaciêÂ³n, ademêÂ¡s de leer y modificar el cêÂ³digo para ese fin. **ProhêÂ­be** redistribuir (incluso en un repositorio pêÂºblico), vender u ofrecer como servicio, y quitar el crêÂ©dito a Claude OS de Jack Roberts. Por eso este repositorio **no** contiene el zip, el cêÂ³digo ni los videos del autor. Contacto para otros usos: el correo que aparece en el `LICENSE` dentro del zip.

El contenido de este repositorio (esta guêÂ­a, la guêÂ­a en `guia/` y los scripts en `linux/`) es de ARCKHê. Los scripts de `linux/` solo funcionan con un CrunchLog que têÂº mismo descargaste e instalaste.
