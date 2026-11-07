---
name: Pattern — Frontend / PWA
description: Leaflet maps, JS pitfalls in Python, mobile CSS, brand tokens, layout
type: reference
---

## Problema
Frontend bugs subtile si patterns de UI/UX validate.

## Patterns

### Leaflet map initialization
- **Sursa:** BIP
- jsdelivr (nu unpkg) pt CDN
- NICIODATA `z-index: 0` pe container Leaflet — doar `position: relative`
- `setTimeout(initMap, 50)` + `setTimeout(() => map.invalidateSize(), 200)`
- Daca `typeof L === "undefined"` → afiseaza mesaj, nu div gol

### Regex in JS din Python f-strings
- **Sursa:** BIP
- `\\` in f-string devine `\` in JS. `/\\/g` devine `/\/g` — regex invalid, sparge tot `<script>`
- **Fix:** `.split(x).join(y)` sau `String.prototype.replace` cu string (nu regex) in inline JS

### IIFE placement
- IIFE care depinde de variabile din script principal TREBUIE sa fie in ACELASI `<script>` block, DUPA definitii
- Altfel: ReferenceError → catch → fallback la lista goala (silentios!)

### Mobile CSS responsive (data-heavy pages)
- **Sursa:** BIP Fisa Client
- `@media (max-width: 600px)`: body padding 0, card border-radius 0, shadow none, KPI 4col→2col, sections 2col→1col, tables `display: block; overflow-x: auto`, CTA stack vertical

### CSS brand tokens
- **Sursa:** BIP, Brand Engine
- `brand_tokens.css` cu CSS variables (`var(--primary)`, etc.)
- Pagini noi TREBUIE sa foloseasca tokens. Existente migrate oportunistic.

### Layout laptop-first
- **Sursa:** Brand Engine
- Max-width 900-1000px (nu 720px), compact spacing, test pe 1366x768

## Ultima actualizare
2026-11-07
