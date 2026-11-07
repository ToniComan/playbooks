---
name: Pattern — Telegram Bots
description: Setup bot, comenzi, polling conflicts, alert formatting, lifecycle notifications
type: reference
---

## Problema
Configurare si operare Telegram bot pentru notificari automate si comenzi interactive.

## Solutii

### #1 python-telegram-bot + APScheduler [RECOMANDAT]
- **Cost:** $0
- **Fiabilitate:** 95%
- **Complexitate:** medie
- **Autonomie:** 24/7
- **Sursa:** Price Scout — @PretCorectBot, 14 comenzi
- **Detalii:** `python-telegram-bot` library, `CommandHandler` per comanda, `Application.builder().token().build()`, `start_polling(drop_pending_updates=True)`
- **Cand:** orice proiect care necesita notificari push + comenzi interactive

## Patterns validate

### Single entry point — /monitor
- O singura comanda pt adaugare: `/monitor Produs | retailer | prag`
- Face: search → match (scor) → auto-add → alert setup
- `/adauga` scos din meniu (backwards compat pastrat)
- Reduce confuzia utilizatorului

### Alert lifecycle (state machine)
- States: normal → scadere_detectata → sub_prag → mentinere → recuperare → normal
- sub_prag: 🚨 instant, o data
- mentinere: ✅ 1x/zi ("pretul e inca bun")
- recuperare: 📈 instant ("nu mai e de interes")
- Zero spam: acelasi state = nu repeta notificarea

### Urgency-based formatting
- 🚨🚨🚨 ALERTA PRET — sub prag, cu comparatie cross-retailer + economie
- ⚡ SCADERE MARE — >15% drop
- 📉 Scadere pret — drop normal
- ✅ Se mentine — 1x/zi reminder
- 📈 Pretul a revenit — auto-close

### Shopping list pe furnizori
- `msg_shopping_list()` — grupeaza produse pe retailer
- Subtotal per retailer, total general
- Link direct la fiecare produs
- Status sub/peste prag per produs

### Bot menu (set_my_commands)
- `bot.set_my_commands([BotCommand(...)])` — apare in Telegram UI
- Maxim 11-13 comenzi vizibile

## Greseli de evitat
- **Polling conflict:** doar O instanta poate face getUpdates simultan. Doua instante (local + VPS) = `Conflict: terminated by other getUpdates request`
- **Token in .env:** nu pune comentarii pe aceeasi linie cu valoarea
- **Linkuri in TOATE mesajele:** orice mentiune produs + pret = link direct. Utilizatorul trebuie sa poata actiona instant.
- **Initial scrape la startup:** bot-ul sa nu porneasca cu date goale

## Ultima actualizare
2026-11-07 — 14 comenzi, alert state machine, shopping list pe furnizori
