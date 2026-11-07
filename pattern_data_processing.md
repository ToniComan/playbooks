---
name: Pattern — Data Processing
description: Geo filtering, CAEN, Excel parsing, pandas traps, dedup, semantic search fallback
type: reference
---

## Problema
Procesare date din surse externe (Excel, API, DB) cu pitfalls comune.

## Patterns

### Haversine distance pt geo filtering
- **Sursa:** BIP Prospect Discovery
- Nu filtra pe judete cu +50km buffer — include judete irelevante
- **Fix:** `haversine_km(center, target) <= radius_km` per entry
- Doua code paths (web UI + report) TREBUIE sa foloseasca aceeasi logica → extract shared function

### CAEN code filtering (primar vs secundar)
- **Sursa:** BIP
- CAEN secundar returneaza firme irelevante (ex: RE CONSULTING cu CAEN 4332 secundar)
- **Fix:** prioritizeaza `caen_cod` principal, penalizeaza secundar cu 0.80x score

### Semantic search cu DB fallback
- Daca semantic search (Tavily+Groq) returneaza 0 → fallback la DB CAEN query
- Seteaza `result.sursa_date` INAINTE de geocoding (determina GeoNames instant vs Nominatim 1.1s/firma)

### Excel column normalization
- `df.columns = [c.strip().upper()]` fail cand header are int/float
- **Fix:** `str(c).strip().upper()` MEREU

### Excel sheet name matching
- `sheet_name="StrProCon"` fail pt "StrPro Cons"
- **Fix:** `next((s for s in wb.sheetnames if "STRPROCON" in s.upper().replace(" ", "")), None)`

### pandas str.contains() regex trap
- `df["col"].str.contains(name)` cu `regex=True` (default) fail pe paranteze
- **Fix:** `regex=False` sau escape special chars

### Excel date parsing — serial numbers
- `pd.to_datetime(col, dayfirst=True)` pe serial (45678) → NaT → `zile_inactivitate = 20596`
- **Fix:** `pd.to_datetime(col, origin="1899-12-30", unit="D")` pt Excel serials

### Dedup awareness
- **Sursa:** BIP — `orders` 671K rows (98.4% duplicate) vs `orders_dedup` 6K → revenue inflat 100x
- **Regula:** documenta Entry Points — care tabela pt care query type

## Ultima actualizare
2026-11-07
