# Test results — fishing-cat-bd (factory run #676, 2026-12-18)

- Unit: `node tests/run-tests.js` — **31/31 passed** (data shape/bilingual, IUCN + conflict facts, search EN/বাংলা + filters, clues, quiz scoring, weight classes, log validation, Bengali digits).
- Smoke: `node tests/smoke.mjs` — **28/28 passed** in headless Chromium at 1280px and 390px (7 tabs, 7 fact cards, compare 6, 10 topics, search, weight check, log validation + add, quiz options, বাংলা toggle, 0 page errors, 0 network requests, no horizontal overflow).

Status at build time: tests green locally; publication verified separately in the run log/ledger.
