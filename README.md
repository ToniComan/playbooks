# Playbooks — Solutii tehnice validate

Patterns reutilizabile extrase din proiecte reale. 55+ solutii, 10 categorii.

Fiecare pattern: problema + solutii ranked (RECOMANDAT → alternative) + greseli de evitat.

## Categorii

| Fisier | Patterns | Domeniu |
|--------|----------|---------|
| [pattern_scraping_antibot.md](pattern_scraping_antibot.md) | 3 | Headed browser, Xvfb, GitHub Actions proxy, Cloudflare |
| [pattern_telegram_bots.md](pattern_telegram_bots.md) | 5 | Bot setup, alert lifecycle, urgency formatting |
| [pattern_fact_verification.md](pattern_fact_verification.md) | 4 | Registru fapte legale, fact-guard (watch/verify/scan EUR-Lex), sursa primara, formule testate |
| [pattern_ai_llm.md](pattern_ai_llm.md) | 8 | Token optimization, output parsing, streaming, tiering |
| [pattern_apis_integration.md](pattern_apis_integration.md) | 4 | Geo-blocking, provider selection, .env, ANAF |
| [pattern_database_sqlite.md](pattern_database_sqlite.md) | 5 | Async aggregates, cache TTL, JSON keys, entry points |
| [pattern_frontend_pwa.md](pattern_frontend_pwa.md) | 6 | Leaflet, JS pitfalls, mobile CSS, brand tokens |
| [pattern_devops_environment.md](pattern_devops_environment.md) | 7 | venv, PowerShell, WSL2 I/O, inotify, hooks |
| [pattern_data_processing.md](pattern_data_processing.md) | 8 | Geo filtering, Excel, pandas, dedup |
| [pattern_architecture_multiagent.md](pattern_architecture_multiagent.md) | 7 | Multi-tenant, shim layer, handoff, scope hash |

## Infrastructure

| Fisier | Continut |
|--------|----------|
| [reference_vps_deploy.md](reference_vps_deploy.md) | Hetzner VPS — SSH, Docker, porturi, deploy flow |
| [reference_synology.md](reference_synology.md) | Synology NAS — SSH, structura, backup |

## Cum se folosesc

1. Inainte de implementare → cauta pattern relevant
2. Foloseste solutia **RECOMANDAT** (prima)
3. Daca nu merge → urmatoarea alternativa din lista
4. Daca rezolvi o problema noua → adauga pattern nou
5. Daca o solutie fail → retrogradeaza, noteaza data + motiv

## Surse

Extrase din: BIP, Price Scout, Brand Engine, Qualis Verde, Alumni Sales Intelligence
