# Fishing Cat BD — মেছো বিড়াল / মেছো বাঘ Field Guide

Offline, bilingual (EN/বাংলা) field guide to the fishing cat (*Prionailurus viverrinus*) in Bangladesh — the stocky wetland cat of haors, beels, mangroves and village ponds, globally Vulnerable and Endangered in Bangladesh, most often killed over fish and ducks it may not even have taken.

**Live:** https://fahad3235.github.io/fishing-cat-bd/ · Factory run #676 · 2026-12-18

## Problem

The fishing cat lives mostly outside protected areas, beside the ponds and haors where families earn their living. Mistaken for a tiger cub, a civet or a thief, at least 160 were killed in Bangladesh in 2005–2021 media reports alone. This app puts sourced facts, look-alike comparisons, non-lethal pond protection and what-to-do-if-cornered guidance in one offline page, in English and বাংলা.

## Features

- **Guide** — 7 source-labelled facts (IUCN Red List assessments 2016 and 2024/2025; IUCN Bangladesh Red List 2015; Akash et al., *Global Ecology and Conservation*, 2025), including typical size, diet, the Bangladesh stronghold, Schedule I legal protection and the 160-killed conflict record.
- **Compare** — fishing cat vs 5 look-alikes (leopard cat, jungle cat, domestic cat, civets, tiger) with the one trait that separates each.
- **Places & threats** — 10 searchable/filterable cards: Sundarbans, Tanguar and Hakaluki haors, village ponds, wetland loss, retaliatory killing, snares/poison/roads, and 3 actions.
- **ID helper** — 6 clue cards; pick the animal each clue describes, instant feedback.
- **Weight check** — enter an estimated weight; get a plain-language size class (typical adults 5–17 kg, labelled typical).
- **Sighting log** — date/place/kind/count with validation (place required, no future dates, count 1–20), stored only in your browser. Keep exact locations private.
- **Quiz & data** — 8 bilingual questions with best score; validated JSON export/import; typed-`DELETE` erase.
- EN/বাংলা toggle persisted, Bengali digits in বাংলা mode, 390px mobile layout, zero network requests.

## Stack

Vanilla HTML/CSS/JS. No build step, no dependencies, no tracking. `js/core.js` holds data + pure logic (also loadable in Node for tests); `js/app.js` renders the UI.

## Prerequisites

Any modern browser. Node.js only for running the tests.

## Install / run

```bash
git clone https://github.com/fahad3235/fishing-cat-bd.git
cd fishing-cat-bd
# open index.html directly, or:
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Testing

```bash
node tests/run-tests.js   # 31 unit checks
node tests/smoke.mjs      # 28 headless-Chrome smoke checks @1280px + @390px (needs a local Chromium headless shell)
```

See `TEST_RESULTS.md` for the recorded results of this run.

## Environment

No environment variables, no secrets, no API keys.

## Deployment

Static site — GitHub Pages from `main` / root. Any static host works.

## Limitations

- Facts are a sourced snapshot checked 2026-12-18, not a live survey; no exact sighting locations are given, deliberately.
- Typical size ranges are labelled typical and vary by individual and sex.
- Conflict numbers come from media reports (2005–2021) and are a floor, not a census; there is no reliable national population count in the cited sources.
- The sighting log is local-only (browser `localStorage`); export JSON to back it up.
- No photos or audio — identification is by described traits and clues.

## Status

See `TEST_RESULTS.md` for this run's verified status. MIT-style reuse welcome; facts remain credited to their sources above.
