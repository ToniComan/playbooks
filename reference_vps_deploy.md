---
name: VPS Hetzner — deploy reference global
description: Credentiale SSH, structura, Docker, deploy flow, porturi — referinta OBLIGATORIE la orice deploy pe VPS, din orice proiect
type: reference
---

## Hetzner VPS (CX23) — PRODUCTIE

- **ID:** #174944532
- **Hostname:** ubuntu-4gb-fsn1-1
- **IPv4:** 178.105.241.235
- **Tailscale IP:** 100.100.25.18
- **SSH:** `ssh root@178.105.241.235` (key: ~/.ssh/id_ed25519, default)
- **OS:** Ubuntu 24.04
- **Specs:** 2 vCPU, 4 GB RAM, 40 GB NVMe, 2GB swap
- **Docker:** v29.9.3, compose v5.7.0
- **UFW:** ports 22, 80, 443, 5010, 8055
- **Cost:** ~€5.99/luna

## Structura directoare pe VPS

```
/opt/
├── bip/app/          — BIP (port 5010, LIVE)
├── price-scout/      — Price Scout (port 8055)
├── brand-engine/     — Brand Engine (TBD)
├── qualis/           — Qualis Verde (TBD)
└── nginx/            — Reverse proxy (TBD)
```

## Deploy flow — pattern standard pentru ORICE proiect

### 1. Prima data (setup)
```bash
ssh root@178.105.241.235
cd /opt/<proiect>/
git clone <repo_url> app/
cp .env.example .env  # editezi cu valorile reale
docker compose build
docker compose up -d
ufw allow <port>/tcp
```

### 2. Update cod (dupa development local)
```bash
ssh root@178.105.241.235 "cd /opt/<proiect>/app && git pull && docker compose build && docker compose up -d"
```

### 3. Verificare
```bash
ssh root@178.105.241.235 "docker ps"
ssh root@178.105.241.235 "docker logs <container> --tail 20"
curl http://178.105.241.235:<port>/api/health
```

## Porturi alocate

| Proiect | Port | Status |
|---------|------|--------|
| BIP | 5010 | LIVE |
| Price Scout | 8055 | De deployed |
| Brand Engine | TBD | - |
| Qualis Verde | TBD | - |
| Nginx | 80/443 | TBD |

## Synology NAS (backup)
- **Tailscale IP:** 100.125.20.119
- **SSH:** `ssh -i ~/.ssh/synology_key toni.coman@100.125.20.119`
- **Docker:** `/usr/local/bin/docker`
- **Rol:** backup receiver, nu productie

## Greseli de evitat
- NU folosi parola — doar SSH key (~/.ssh/id_ed25519)
- NU uita sa deschizi portul in UFW inainte de test
- NU rula fara .env — containerul crapa fara variabilele de mediu
- NU uita docker compose down inainte de rebuild daca schimbi Dockerfile major
- Memoria e 4GB — atentie la browsere Playwright (semaphore=1, close dupa batch)
- Pe Synology userul e `toni.coman` NU `toni`
- Pe Synology docker e la `/usr/local/bin/docker` NU in PATH
