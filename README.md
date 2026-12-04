# AyurGut – Smart Gut Health & Ayurvedic Wellness Tracker

A single-page web app that tracks digestive health through a daily chatbot check-in,
finds food–symptom patterns with lag-aware permutation tests, runs N-of-1 elimination
trials, and shows Ayurvedic (Prakriti/dosha) wellness information, clearly labelled as
traditional knowledge, not diagnosis.

Student project prototype. Not medical advice.

## Run it

No build step and no install. Open `index.html` in any modern browser (Chrome, Edge,
Firefox, Safari), or serve the folder:

    python -m http.server 8000      # then open http://localhost:8000

Click **Load demo data** to fill the app with a 28-day synthetic dataset.

## Files

| Path | What it is |
|---|---|
| `index.html` | The entire app: HTML, CSS and JavaScript in one file |
| `data/foods.txt` | Editable Indian food dictionary (234 foods, 800+ aliases) |
| `tools/build_foods.py` | Rebuilds the food tables inside `index.html` from `data/foods.txt` |
| `tests/e2e_test.py` | Playwright end-to-end test (parsing, check-in, analysis, trial) |

## Features

- **Check-in chatbot** – 15 questions: diet, foods (free text), meal timing, water, bowel
  frequency, Bristol stool type and colour, urine frequency and colour, bloating, pain,
  gas, sleep, stress, red flags.
- **Gut report** – 0–100 wellness score (stool 25, symptoms 25, diet 25, hydration 15,
  lifestyle 10), trend chart, diet summary, general guidance, Ayurvedic home remedies.
- **Insights** – food groups eaten 6–24 h before each symptom entry, compared with a
  2,000-shuffle permutation test and Bonferroni correction.
- **Elimination trial** – baseline → elimination → reintroduction, with compliance check.
- **Prakriti questionnaire** – 12 items, Vata/Pitta/Kapha shares.
- **Safety** – red-flag symptoms (blood/black/pale stool, red urine, weight loss, etc.)
  show a "see a doctor" banner and hide remedies.

## AI features (optional)

Free-text food parsing and "ask about your report" use Claude through the
`claude.use("sample")` runtime, which exists only when the page runs as a published
Claude artifact. Opened locally, the app detects that the runtime is missing and falls
back to the built-in dictionary parser; the AI question box stays hidden. Everything
else works offline.

No API key is needed or stored. Do not put an API key in this file: anything in a
web page's source is visible to every visitor.

## Data and privacy

All data stays in the browser's `localStorage` on the user's device. **Dashboard →
Export data** copies it as JSON. **Clear all data** deletes it.

## Edit the food dictionary

1. Add or change a line in `data/foods.txt`:
   `id;Display name;fodmap 0-2;fibre g;tag1,tag2;alias one,alias two`
2. Run `python tools/build_foods.py`. It rejects duplicate IDs and aliases.

Valid tags: dairy, wheat, legume, onion_garlic, fried, spicy, caffeine, fruit, fermented,
vegetable, grain, meat, protein (eggs), sweet, processed, nuts, alcohol.

## Test

    pip install playwright
    playwright install chromium
    python tests/e2e_test.py

## Limitations

- FODMAP and fibre values are approximate per-serving estimates; portion size is not recorded.
- Symptom items are a simplified subset of the GSRS, not the validated instrument.
- Score weights are design choices, not fitted to outcomes.
- The Prakriti questionnaire is not validated; Prakriti is not a biological measurement.
- Demo data is synthetic, with a planted dairy effect used to validate the analysis.
