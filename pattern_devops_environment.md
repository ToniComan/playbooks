---
name: Pattern — DevOps & Environment
description: Python venv, PowerShell, WSL2 I/O, inotify, startup hooks, review cycles
type: reference
---

## Problema
Environment pitfalls in WSL2 + Windows + Docker.

## Patterns

### Python venv — mereu .venv/bin/python
- `python3` din PATH = system Python fara pachete venv
- **Regula:** `.venv/bin/python -m <module>` sau `.venv/bin/python script.py`

### PowerShell ExecutionPolicy
- Windows default blocheaza .ps1
- **Regula:** `PowerShell -ExecutionPolicy Bypass -File "script.ps1"`

### WSL2 file I/O performance
- **Sursa:** BIP — `import pandas` = 7.7s pe `/mnt/c/`
- Cauza: DrvFs overhead Windows↔WSL
- **Fix:** Lazy imports — muta pandas/openpyxl in functii, nu la module level
- Impact: 7.7s → 0.5s startup

### errno 13 pe /mnt/c/ (Permission denied)
- WSL2 DrvFs: Permission denied cand file handle e deschis
- **Fix:** citeste in bytes (`open(path,'rb').read()`), close imediat, lucreaza cu `io.BytesIO(bytes)`
- Extra: daca `~$filename.xlsx` exista, Excel are fisierul deschis

### inotify nu functioneaza pe /mnt/c/
- File watcher (watchdog, inotify) pe `/mnt/c/*` = zero events din Windows
- **Fix:** CLI trigger manual in loc de file watcher daemon

### Startup hook pt review reminders
- **Sursa:** BIP
- `.claude/settings.json` cu `UserPromptSubmit` hook
- Daily flag (`.checked_YYYY-MM-DD`) previne repetari
- Auto-clean flags >30 zile

### Token review cycle (la 10 zile)
- **Sursa:** BIP
- `bip/core/review/` module — scaneaza templates, compara cu baseline
- Detecteaza regresii >15% peste target
- Target: -5% tokens per iteratie

## Ultima actualizare
2026-11-07
