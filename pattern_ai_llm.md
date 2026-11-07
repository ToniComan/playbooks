---
name: Pattern — AI/LLM Integration
description: Token optimization, output parsing, streaming, model tiering, inter-agent transfer, field protection
type: reference
---

## Problema
Integrare eficienta cu LLM-uri (Claude, Gemini) — cost, fiabilitate output, token efficiency.

## Solutii

### Token optimization — 8 tehnici ordonate dupa impact [RECOMANDAT]
- **Sursa:** BIP — -60-65% tokens in 2 runde
1. **Column Slimming** (cel mai mare impact): `_slim_df(df, preferred_cols)` inainte de serializare Markdown
2. **Static context → system prompt**: date invariabile (industrie, moneda) in system.md, nu user_template
3. **KPI pe o linie**: `" | ".join()` nu lista Markdown
4. **Template compact**: `**Bold:**` inline, elimina `---`, guard sectiuni goale
5. **max_rows diferentiat**: trend=3, top clienti=5, dimensiuni=3
6. **Cache I/O in-memory**: citeste fisierul O data per instanta
7. **Numere compacte**: `_fmt_compact(n)` — 1M/10K format
8. **Guard sectiuni goale**: `{% if data != "(fara date)" %}`

### Model tiering (cost optimization)
- **Sursa:** BIP Alumni
- Haiku pt intermediate steps (web search, scope, key_points, cross-validate)
- Sonnet doar pt sinteza finala
- Reducere semnificativa cost/run

### LLM trigger on_source_change
- **Sursa:** BIP FirmIntelEngine
- Hash input data, compara cu cache. LLM doar cand date noi.
- Zero tokens consumati daca input identic.

### CompactAnalysisRef pt inter-agent transfer
- **Sursa:** BIP
- `CompactAnalysisRef(kpi_summary, excel_path, period_label)` — scalar KPI + path
- Nu pasa DataFrames intre agenti: -2,500 tokens/run

## Output parsing

### JSON/YAML in markdown fences
- Claude returneaza ``` yaml ... ``` chiar daca ceri pure YAML
- Fix: `re.sub(r"^```[a-z]*\n?", "", raw).rstrip("` ")`

### json-repair pt output malformat
- `json-repair` library (v0.58.7) pt newlines in string values
- Foloseste inainte de `json.loads()`

### Streaming obligatoriu pt >16K tokens
- Anthropic SDK: streaming required pt `max_tokens > 16000`
- Strategist needs 20-22K → `max_tokens >= 32000` cu streaming

### LLM overwrites pre-calculated fields (triple fix)
- Problema: prompt zice "Complete fields: ..., agent_executie" — LLM suprascrie valoarea corecta
- Fix: (1) scoate din lista completion, (2) "DO NOT MODIFY" explicit, (3) post-process enforcement

## SSE keepalive pt long-running AI calls
- `queue.get(timeout=30)` in loop
- Trimite `": keepalive\n\n"` (SSE comment) la fiecare 30s
- Total timeout 600s

## Greseli de evitat
- Nu presupune ca output-ul LLM e JSON valid — INTOTDEAUNA parse cu error handling
- Nu pasa DataFrames in prompt — converteste la scalar KPI
- Nu rula LLM daca datele nu s-au schimbat — hash check first

## Ultima actualizare
2026-11-07 — consolidat din BIP + Alumni
