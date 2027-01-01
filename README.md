# Macroly

Macroly is a personal calorie, macro, and body-weight tracker. Use the yearly calendar to open a day, add individual nutrition entries, record weight, and review your progress. Your records stay in your browser.

## Features

- **Yearly calendar:** browse all 12 months and open any date to see or edit its records.
- **Daily nutrition entries:** add, edit, and delete multiple entries per day; daily calories and macros update from the entries. Daily notes save automatically.
- **Nutrition summary:** see calorie progress and protein, fat, and carbohydrate totals for the selected day.
- **Body weight:** save a measurement per date, review the latest and previous readings, and open older measurements to edit or delete them individually.
- **Statistics:** view average calories and macros, weight change, and a weight chart with week, month, and year ranges.
- **Calorie calculator:** estimate BMR with Mifflin-St Jeor, estimate TDEE, and calculate a daily target for a weight goal and date. Estimates include safety warnings and are not guaranteed outcomes.
- **Date selection:** choose a date from a calendar, jump between months, select a month and year, or type a valid `YYYY-MM-DD` date.
- **Calendar views:** show 1, 3, 6, or 12 months. Zoomed-in views show the signed calorie difference from target on each logged day.
- **Themes:** Macroly opens in the white theme, with a dark theme switch in the **More** menu.
- **Import and export:** save a JSON backup or restore records from a backup.
- **Local persistence:** IndexedDB keeps data available after refreshes and browser restarts.

Macroly is a manual tracker. It does not include a food database, barcode scanner, or automatic meal lookup.

## Screenshots

Screenshots from the Macroly app:

### Year calendar

![Macroly yearly calendar](assets/readme/07-calendar.png)

### Statistics

![Macroly statistics](assets/readme/08-statistics.png)

### Calorie calculator

![Macroly calorie calculator](assets/readme/01-calculator.png)

### Add nutrition entry

![Macroly add nutrition entry dialog](assets/readme/02-add-entry.png)

### Daily logging

![Macroly daily nutrition and weight logging](assets/readme/03-day-1.png)

### Over-target day

![Macroly daily logging after exceeding the calorie target](assets/readme/04-day-4-over-target.png)

### Daily tracking

![Macroly daily nutrition and weight progress](assets/readme/05-day-14.png)

### Weight history

![Macroly individual weight history](assets/readme/06-weight-history.png)

## Technology stack

- HTML5 and CSS3, with responsive layouts and selectable white/dark themes
- Vanilla JavaScript; no build step or framework
- [IndexedDB](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API) for browser-local persistence
- [Chart.js 3.9.1](https://cdn.jsdelivr.net/npm/chart.js@3.9.1/dist/chart.min.js), loaded from jsDelivr, for the weight progress chart
- Inline SVG for the calorie ring and reusable icons

## Installation and setup

No package installation or build step is required.

```bash
git clone https://github.com/maxmonice/Macroly.git
cd Macroly
```

## How to run

Open `index.html` in a modern browser. Chart.js is loaded from jsDelivr, so the Statistics weight chart needs an internet connection. Macroly stores entries, notes, weights, and the calorie target in the browser's IndexedDB database named `macroly`.

To back up or restore data, open **More → Import / export** in the app. Restoring a backup asks for confirmation before replacing existing records.

## Project structure

```text
Macroly/
├── assets/
│   ├── macroly-icon.png     # App favicon
│   ├── macroly-logo-dark.png
│   ├── macroly-logo-light.png
│   └── readme/              # PNG screenshots shown in this README
├── index.html               # App markup, styles, and JavaScript
├── LICENSE                  # MIT License
└── README.md                # Project documentation
```

## Data storage and persistence

- Data is stored locally in the browser using IndexedDB; Macroly has no account system or application backend.
- `entries` stores individual nutrition entries and is indexed by date.
- `nutrition` stores daily notes keyed by `YYYY-MM-DD`.
- `weights` stores one or more measurements for each date.
- `settings` stores the active calorie target.
- Older daily calorie and macro records are migrated to a “Previous daily total” entry when the database upgrades. Notes and weight records are preserved.
- Nutrition entries and weight records are independent, so editing or deleting one does not affect the other.
- Days without nutrition records are excluded from nutrition averages rather than counted as zero-intake days.

## Disclaimer

Calorie and weight estimates are general information, not medical advice or guaranteed outcomes. Consult a qualified health professional before making major dietary changes.

## License

[MIT License](LICENSE) — Copyright (c) 2026 maxmonice
