---
name: Pattern — Scraping Anti-Bot Bypass
description: Solutii pentru bypass Cloudflare, Akamai, anti-bot pe retaileri RO — headed browser, GitHub Actions, proxy
type: reference
---

## Problema
Retailerii folosesc anti-bot (Cloudflare, Akamai, WAF generic) care blocheaza scraping automat.

## Solutii

### #1 Headed browser + Xvfb + stealth script [RECOMANDAT]
- **Cost:** $0
- **Fiabilitate:** 90% (fail pe IP datacenter pt eMAG)
- **Complexitate:** medie
- **Autonomie:** 24/7
- **Sursa:** Price Scout — 23/23 retaileri RO din local, 19/23 de pe VPS
- **Detalii:** Playwright `headless=False` cu Xvfb virtual display. Stealth script: webdriver removal, chrome runtime, plugins spoof, WebGL vendor, permissions patch. `needs_headed` flag per retailer, dual browser pool (headless + headed).
- **Cand:** prima incercare, mereu. Trece Cloudflare, Akamai, generic WAF.
- **Cod cheie:** `ENV DISPLAY=:99` in docker-compose, `Xvfb :99 &` in CMD, semaphore=1 pe VPS 4GB

### #2 GitHub Actions ca proxy scraping
- **Cost:** $0 (free tier, 2000 min/luna)
- **Fiabilitate:** 95% (IP-uri Microsoft Azure, neblockate)
- **Complexitate:** medie
- **Autonomie:** 24/7
- **Sursa:** Price Scout — eMAG Cloudflare bypass de pe VPS
- **Detalii:** Workflow cu schedule cron, Playwright headless pe GitHub runner, POST rezultate la VPS via API. Secrets: VPS_URL + API_KEY.
- **Cand:** cand #1 fail pe IP datacenter (eMAG blocheaza Hetzner)

### #3 Proxy residential (IPRoyal, BrightData)
- **Cost:** $6-15/luna
- **Fiabilitate:** 99%
- **Complexitate:** mica
- **Autonomie:** 24/7
- **Sursa:** netestat inca
- **Cand:** ultima varianta, doar daca #1 si #2 fail

## Memoria browser pe VPS (4GB RAM)
- `semaphore=1` (un singur browser simultan)
- Close browser dupa fiecare batch
- `mem_limit: 1536m` in docker-compose
- Multiple concurrent browsers = OOM crash

## Greseli de evitat
- `DISPLAY` env trebuie setat in docker-compose.yml, nu doar in Dockerfile (nu se propaga)
- `sleep 1` dupa Xvfb start — display-ul nu e instant ready
- eMAG blocheaza TOATE request-urile de pe IP datacenter, inclusiv curl/API — nu e doar browser
- Headed browser NU inseamna ca trece pe orice IP — datacenter IP + headed tot fail pe eMAG

## Ultima actualizare
2026-11-07 — eMAG Cloudflare: headed fail pe Hetzner, GitHub Actions OK
