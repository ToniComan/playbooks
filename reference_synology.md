---
name: Synology NAS — backup si acces
description: Credentiale SSH Synology, structura, rol backup receiver
type: reference
---

## Synology NAS

- **Tailscale IP:** 100.125.20.119
- **SSH:** `ssh -i ~/.ssh/synology_key toni.coman@100.125.20.119`
- **User:** `toni.coman` (NU `toni`)
- **Key:** `~/.ssh/synology_key`
- **Docker:** `/usr/local/bin/docker` (NU in PATH)
- **Docker compose:** `/usr/local/bin/docker compose`

## Rol
- Backup receiver (nu productie — productie e pe Hetzner VPS)
- BIP Alumni vechi inca ruleaza pe port 5010 (de oprit)

## Structura
```
/volume1/bip/
├── .env
├── docker-compose.yml
├── repo.git/          — bare git repo
├── app/               — working tree
├── data/              — date raw
├── outputs/           — outputs agenti
└── anaf-cache/        — cache ANAF/MF
```

## Greseli de evitat
- NU `toni@` — userul e `toni.coman`
- NU SSH fara `-i ~/.ssh/synology_key`
- NU presupune docker in PATH
- NU `sudo` — nu are parola non-interactive
