---
name: Pattern — Database SQLite
description: Async aggregates, cache TTL, JSON keys, entry points, migration pitfalls
type: reference
---

## Problema
SQLite pe datasets mari + caching + integritate date.

## Patterns

### Async aggregates (tabele mari)
- **Sursa:** BIP — COUNT pe 3.9M rows = 13 secunde
- Nu pune aggregate (COUNT, SUM, AVG) in HTML route
- Trimite placeholder gol, update async via `fetch('/api/db-status')`

### Cache cu TTL per sursa
- **Sursa:** BIP FirmIntelEngine
- `SourceSQLiteCache` class cu `get(key, ttl_days)`, `set(key, data)`
- Schema: `source_cache(key PK, data_json, fetched_at)`
- TTL diferit: ANAF 365d, Listafirme 180d, Web Risk 30d, News 14d

### Cache path validation dupa migrare
- Dupa orice migrare de path-uri, cache-ul returneaza path-uri invalide silentios
- **Regula:** `path.exists()` cand citesti din cache

### JSON integer keys → strings
- Python `{2024: 150000}` devine `{"2024": 150000}` dupa json.dumps + loads
- **Regula:** `by_year.get('2025')` nu `.get(2025)` cand citesti din JSON cache

### Entry Points table
- **Sursa:** BIP — `orders` 671K rows (98.4% duplicate) vs `orders_dedup` 6K
- Revenue inflat ~100x din cauza tabelei gresite
- **Regula:** documenta care tabela/view se foloseste pt fiecare query type

## Ultima actualizare
2026-11-07
