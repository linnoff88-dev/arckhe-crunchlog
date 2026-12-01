ï»¿# CLAUDE.md ê¢â¬â crunchlog

Guia + scripts Linux para o CrunchLog (notetaker local de reuniêÂµes, êÂ© Christian Landsteiner, licenêÂ§a de AVALIAêâ¡êÆO).

- **Nunca commitar/publicar o software do autor**: zip, `src/`, vêÂ­deos, transcriêÂ§êÂµes ficam em `_fonte/` (gitignored). A licenêÂ§a proêÂ­be redistribuir e repo pêÂºblico. O repo pêÂºblico sêÂ³ tem README, `guia/` e `linux/` (cêÂ³digo nosso). Manter o crêÂ©dito ao Claude OS de Jack Roberts sempre que citar o link do Agentic OS.
- Fonte: post Skool `aiautomationsbyjack` p=e0359d6f (zip 2.0.0a1, screenshot, vêÂ­deo 2:26 = mesmo do Tella). Rebaixar com `_fonte/fetch.py` (runbook skool.md, pegadinha do perfil do Firefox).
- Instalado neste host: `uv tool install --python 3.12 ".[mcp]"` na `_fonte/crunchlog-2.0.0a1`; config `~/.config/arckhe-crunchlog/config.toml` (provider none); notas em `~/CrunchLog/`.
- Linux: gravar = `linux/recorder_linux.py` (pw-record); demo = `linux/demo_linux.py` (Piper, injeta `tts_factory` no `demo.run`). Testar com o python do tool: `"$(uv tool dir)/arckhe-crunchlog/bin/python"`.
- Dashboard porta 47431: conferir `ss -ltn` antes; matar sêÂ³ o PID que subiu.
- Autor dos commits: `linnoff88-dev <linnoff88-dev@gmail.com>`.

## Self-learning

When I correct you, or you catch yourself making a mistake: before continuing, add the lesson as a one-line rule under ## Lessons, so it never happens again.

## Lessons

- `crunchlog export` exige o CAMINHO da pasta da gravaêÂ§êÂ£o (nêÂ£o aceita sêÂ³ o nome, ao contrêÂ¡rio do `ask`). (05/10/2026)
