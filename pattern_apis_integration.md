---
name: Pattern — APIs & External Services
description: Geo-blocking, provider selection, .env pitfalls, ANAF integration, SSE keepalive
type: reference
---

## Problema
Integrare cu API-uri externe — selectie provider, geo-blocking, fiabilitate.

## Solutii

### Geo-blocked API verification [REGULA]
- **Sursa:** BIP/Alumni — Gemini Imagen (blocat EEA), Pomelli (doar US/CA/AU/NZ)
- **Regula:** Inainte de a propune orice API extern, verifica explicit restrictiile geografice in docs
- **Ce functioneaza in Romania:** fal.ai (FLUX.1 dev, Ideogram V3), Claude API, Gemini text-only

### Single provider > fallback chains
- **Sursa:** BIP/Alumni
- Problema: chain Gemini → fal.ai → DALL-E — toate fail din aceeasi cauza (geo-block)
- Fix: un provider cu 2 modele (fal.ai: FLUX.1 + Ideogram) in loc de 3 provideri
- Daca toata chain-ul fail din aceeasi cauza, complexitatea e inutila

### .env suffix corruption
- **Sursa:** BIP
- `TAVILY_API_KEY=tvly-dev-...XcYs7Xj6VkQIkhnUEnnpvRuSCg (Toni)` — python-dotenv include `(Toni)` in valoare → HTTP 401
- **Regula:** NICIODATA comentarii pe aceeasi linie cu valoarea env

### ANAF API (Romania specific)
- **Sursa:** BIP
- Servere intermitent indisponibile
- Solutie: Local DB (3.9M firme, data.gov.ro MF) + API online ca supplement
- TTL diferit: offline yearly, online API 90 zile
- URL-urile MF se schimba periodic — verifica via CKAN API anual

## Ultima actualizare
2026-11-07
