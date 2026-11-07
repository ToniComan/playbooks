---
name: Pattern — Architecture & Multi-Agent
description: Multi-tenant, backward compat, knowledge portability, handoff protocol, scope hash, workday guard
type: reference
---

## Problema
Arhitectura scalabila pentru sisteme multi-agent si multi-tenant.

## Patterns

### Multi-tenant isolation (BIP model)
- `core/` (shared, client-agnostic) + `tenants/{client_id}/` (config, data, outputs)
- Config YAML per tenant (weights, sources, features)
- Factory: `Engine.for_client(client_id)` incarca tenant config
- Output paths via `self.tenant.outputs_dir` — NICIODATA hardcodat
- Auth: JWT + bcrypt + SQLite. `MODE=local` (auth optional) vs `MODE=remote` (auth forced)

### Backward compatibility via shim layer
- **Sursa:** BIP FirmIntelEngine
- Modul nou inlocuieste module vechi → callers nu pot fi actualizati toti odata
- **Fix:** modul vechi devine shim 10 linii care re-exporta din modul nou
- `compat/web_intel_shim.py` re-exporta `FirmProfile` ca `FirmIntel`

### Knowledge portability (4 tiers)
1. `~/.claude/CLAUDE.md` — global, activ acum, Claude-only
2. `init --client {id}` — scaffolding cu knowledge pre-copiat
3. pip package — pt teams/productie
4. git subtree — pt 2-5 devs
- Current: Tier 1 activ. Tier 2 pt proiecte noi. Tier 3 cand 3+ clienti.

### Handoff protocol intre agenti
- **Sursa:** BIP
- SA salveaza `handoff_*.json` cu `applied_filters` + data
- Strategist cauta in `outputs/handoff/` matching filters, most recent first
- Fallback: ruleaza SA intern

### Scope hash pt matching strategies
- `hashlib.md5(json.dumps(filters, sort_keys=True).encode()).hexdigest()[:8]`
- Match frozen strategy cu acelasi set de filtre indiferent de ordine

### Workday guard pe notificari automate
- **Sursa:** BIP
- `is_workday()` guard inainte de orice notificare automata
- Override doar cu explicit `force=True`
- Weekend/holidays = noise, reduce trust

### CompactAnalysisRef pt inter-agent data
- `CompactAnalysisRef(kpi_summary, excel_path, period_label)` — scalar KPI + path
- Nu pasa DataFrames intre agenti: -2,500 tokens/run
- Extract DataFrames INAINTE de conversie (ireversibil)

## Ultima actualizare
2026-11-07
