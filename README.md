# Macroly

Minimalist personal nutrition and body-weight tracking. Log daily calories, protein, fat, and carbohydrates, plus optional body weight, through a year-by-year calendar. View progress with calorie and weight charts, monthly/yearly statistics, and a Mifflin-St Jeor calorie calculator. All data stays on your device.

This is **not** a food diary: there is no food database, barcode scanner, meal tracking, or social features. You manually enter your daily totals.

## Features

- **Yearly calendar** — all 12 months of a selected year; click any day to log it. Prev/next year navigation.
- **Day indicators** — dots show whether a day has nutrition data, weight data, both, and whether the calorie target was met or exceeded.
- **Daily nutrition logging** — add named calorie and macro entries, then edit or delete each entry independently. Optional daily notes are saved automatically.
- **Macro calorie estimate** — protein 4 kcal/g, carbs 4 kcal/g, fat 9 kcal/g, shown separately from manual calories (manual calories stay independent and editable).
- **Body weight tracking** — optional decimal kg entries, multiple measurements per year, latest weight and difference vs. the previous measurement.
- **Daily progress overview** — animated calorie ring with consumed and remaining/exceeded totals, macro breakdown, and weight delta.
- **Calorie calculator** — Mifflin-St Jeor BMR, activity-multiplied TDEE, goal-adjusted suggestion (lose/maintain/gain), time-to-target, safety floor, medical disclaimer.
- **Weight progress chart** — line chart with 7d / 30d / 90d / 6mo / 1yr / all-time views; plots actual measurements only (no interpolation of missing days).
- **Calorie intake chart** — daily calories over time with a target reference line; 7d / 30d / 1yr / all-time views.
- **Statistics** — yearly summary and a monthly breakdown table (days logged, avg kcal, avg P/F/C, avg weight, weight start→end, days on target). Averages use only days with recorded data.
- **JSON import/export** — back up or restore your data; import confirms before replacing existing records.
- **Persistent local storage** — IndexedDB; survives refreshes and restarts. No account, no server.

## Screenshots

| Calendar dashboard | Daily logging panel | Weight progress |
|---|---|---|
| ![placeholder](https://via.placeholder.com/320x200?text=Calendar) | ![placeholder](https://via.placeholder.com/320x200?text=Daily+panel) | ![placeholder](https://via.placeholder.com/320x200?text=Weight+chart) |

_Replace placeholder URLs with real screenshots._

## Technology stack

- HTML5 / CSS3 (vanilla, custom properties, dark-mode support)
- Vanilla JavaScript (no build step, no framework)
- [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) for local persistence
- [Chart.js 3.9.1](https://cdn.jsdelivr.net/npm/chart.js@3.9.1/dist/chart.min.js) (loaded via CDN) for the two charts

## Installation and setup

No installation or build step is required.

```bash
git clone https://github.com/maxmonice/Macroly.git
cd Macroly
# open index.html in any modern browser
```

## How to run

Open `index.html` in a browser. The app stores everything in IndexedDB under the database name `macroly`, so your data persists across reloads. Use **More → Import / export** to back up or restore your data (you'll be asked to confirm before existing records are replaced).

## Project structure

```
Macroly/
├── index.html      # Single-page app: layout, styles, charts, persistence, logic
├── LICENSE         # MIT License
└── README.md       # This file
```

## Data storage and persistence

- All data is stored locally in your browser using **IndexedDB** (database `macroly`).
- Stores: `entries` (individual nutrition entries, indexed by date), `nutrition` (daily notes, keyed by `YYYY-MM-DD`), `weights` (one or more measurements per day), and `settings` (calorie target).
- Existing daily calorie and macro totals are migrated into a named “Previous daily total” entry when the database upgrades; daily notes and weight measurements are preserved.
- Dates use `YYYY-MM-DD` format.
- Nutrition and weight are stored independently, so either can be edited or deleted without affecting the other.
- Missing days are never treated as zero intake; averages are computed over days with recorded data only.
- No authentication, no backend, no data leaves your device.

## Disclaimer

The calorie calculator and all estimates are for general information only and are **not medical advice**. Consult a qualified health professional before making major dietary changes. Avoid aggressive weight-loss or weight-gain targets.

## License

[MIT License](LICENSE) — Copyright (c) 2026 maxmonice
