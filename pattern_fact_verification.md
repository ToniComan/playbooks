---
name: Fact Verification Loop (multi-source triangulation)
description: Verificare fapte legale/numerice in continut client-facing — registru unic + sursa primara + modele cu cautare web independenta. Implementat in Qualis Verde 2026-12-10.
type: feedback
---

## Problema
Cifre legale/regulatorii (praguri, termene, penalitati) copiate in multe fisiere, scrise din memoria
modelului sau din articole secundare. Exemplu real (QV, 2026-12-10): prag CSRD din PROPUNEREA Comisiei
(€50M) in loc de textul FINAL (€450M), in 19 fisiere — inclusiv propunere comerciala si contract.

## Principiu cheie
**Acordul intre modele ≠ adevar.** Modelele au aceleasi date de antrenament → erori corelate.
Independenta reala vine din:
1. Cautare live pe motoare diferite (Gemini=Google, OpenAI=Bing, Claude=Brave)
2. Citat EXACT obligatoriu din sursa primara (verificat automat in text — modelele inventeaza citate)
3. Intrebare deschisa — modelul NU vede valoarea noastra (altfel confirma ce i-ai sugerat)
4. Status propunere / adoptat / in vigoare — doar "in vigoare" ajunge in continut

## Solutii (ranked)

### 0. fact-guard (motor reutilizabil) [RECOMANDAT din 2026-12-12]
- `/mnt/c/Users/utilizator/fact-guard` (pipx -e), repo `ToniComan/fact-guard` (privat). Instalat: Qualis Verde.
- `init --ci` -> config + hook Claude + pre-commit + workflow; apoi `watch --baseline` O DATA (altfel prima rulare = zeci de alerte istorice)
- `watch` pe actele de BAZA (actul modificat, ex. 2013/34 pt CSRD, 2003/87 pt factor CBAM), nu pe cel care modifica
- Triere fixa; issue GitHub per fapt + Telegram doar cu nr. issue; stare marcata doar dupa livrare
- CELLAR SPARQL poate incetini temporar (35 min o data): `timeout` server 60s + interogari paralele -> 15s
- Masina decide CAND se verifica; omul decide CE se schimba in continut
- `scan` (2026-12-13): gaseste cifre legale din continut NEacoperite de registru; triaj `--ok` cu motiv obligatoriu. In QV: 16 afirmatii neverificate, majoritatea gresite/depasite
- **Verifica FORMULA, nu doar cifrele** (QV 2026-12-13): „platesti 2,5% din emisii in 2026” avea procente corecte aplicate pe baza gresita (emisii vs benchmark). Registrul de cifre nu prinde asta → reguli de calcul = cod + teste pe valori oficiale + forbidden pe formularea gresita
- Tabele numerice EUR-Lex: parseaza XHTML (tr/td) din CELLAR, nu textul extras (coloane amestecate); verifica corecturi retroactive care inlocuiesc anexe (ex. 2026/1740)
- Setup Telegram: "chat not found" (400) = chat ID gresit (luat din token / update_id) sau bot fara Start; ia `chat.id` din getUpdates. Verifica cu `fact-guard test-notify` (workflow mode)

### 1. Registru + check offline + triangulare periodica (scripturi in proiect — inlocuit de fact-guard)
- Implementat: Qualis Verde `content/facts.yaml` + `tools/factcheck/` (2026-12-10, 9/9 VERIFIED prima rulare)
- `facts.yaml`: id, question (EN, deschisa), value, accept (grupuri variante), status, celex, quote, forbidden[pattern, severity]
- `check_content.py`: regex pe valori interzise, 2s, hook pre-commit (block/warn)
- `triangulate.py`: VERIFIED = citat registru in sursa oficiala + toti modelele de acord (min 2); REVIEW; BLOCK
- Cost: ~$0.03-0.05/fapt/rulare. Rulare lunara + la orice stire legislativa.
- Reutilizare: copiaza `tools/factcheck/` + schimba sursa oficiala (CELLAR pt UE; alt fetch pt RO/US)

### 2. Manual, prompt standard in ChatGPT + Gemini (search ON)
- Cost 0, ~10 min/fapt. Ok pt 2-3 verificari/luna. Nu scaleaza, depinde de disciplina.

### 3. [EVITAT] Intrebat 2-3 modele fara cautare web
- Confirma erorile din datele de antrenament. Ar fi validat pragul gresit.

## Detalii tehnice validate
- EUR-Lex blocheaza fetch automat (HTTP 202 gol, WAF). Foloseste CELLAR:
  `http://publications.europa.eu/resource/celex/{CELEX}` cu `Accept: application/xhtml+xml`, `Accept-Language: eng`
- Gemini: `gemini-2.5-flash` → 404 (dec 2026) desi apare in listare; foloseste aliasul `gemini-flash-latest`; tool `{"google_search": {}}`; nu combina cu response JSON mode → parseaza JSON din text
- Claude: tool `web_search_20250305`; JSON-ul final e in ULTIMUL bloc text
- OpenAI: Responses API `/v1/responses`, tool `{"type": "web_search"}`
- WSL /mnt/c: `os.walk` cu pruning, NU `Path.rglob` (10 min vs 2s)

## Detectie schimbari EUR-Lex — CELLAR SPARQL (validat 2026-12-12, <1s/interogare)
- Endpoint: `https://publications.europa.eu/webapi/rdf/sparql` (GET `query=`, `Accept: text/csv`), fara cheie
- Act de baza: `?base cdm:resource_legal_id_celex ?c FILTER(STR(?c)="32023R0956")`; actele noi: `?act ?p ?base` cu
  `?p IN (cdm:resource_legal_amends_resource_legal, ..._corrects_..., ..._proposes_to_amend_..., ..._based_on_...)`,
  data: `cdm:work_date_document`; titlu: `?e cdm:expression_belongs_to_work ?act; cdm:expression_title ?t; cdm:expression_uses_language <.../language/ENG>`
- A prins: Reg. 2025/2083 ca `amends` pe 2023/956; propunerea COM(2026) 616 ca `proposes_to_amend` pe Dir. 2003/87
- Corrigenda (`R(0n)`) sunt adesea pe O SINGURA limba (ex. SPA, EST) → filtreaza dupa limbile ENG/RON, altfel zgomot
- Propuneri COM: `resource/celex/5...PC...` da 300 (mai multe formate) → ia manifestarea xhtml prin SPARQL
  (`cdm:manifestation_manifests_expression`, `cdm:manifestation_type "xhtml"`) + `/DOC_1` pentru text
- `based_on` = multe acte de executie/decizii de registru → zgomot; util doar filtrat dupa titlu/relevanta

## Legatura
Complementar cu [Multi-Model Review](pattern_multimodel_review.md) — acela verifica forma (layout, brand, copy); acesta verifica faptele.
