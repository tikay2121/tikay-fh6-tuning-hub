[README.md](https://github.com/user-attachments/files/36596162/README.md)
# FH6 Tuning & Seasonal Hub

![Local-First SPA](https://img.shields.io/badge/Architecture-Local--First%20Single--File%20SPA-f43f5e?style=flat-square)
![Vanilla JS](https://img.shields.io/badge/JavaScript-ES6%2B%20Vanilla-f7df1e?style=flat-square&logo=javascript&logoColor=000)
![SheetJS](https://img.shields.io/badge/XLSX%2FCSV-SheetJS%200.20.2-217346?style=flat-square)
![No Build Step](https://img.shields.io/badge/Build%20Tools-None%20Required-10b981?style=flat-square)
![GitHub Pages](https://img.shields.io/badge/Demo-GitHub%20Pages-0f172a?style=flat-square&logo=github)

A **local-first, single-file Single-Page Application (SPA)** for managing *Forza Horizon 6* vehicle tunes, planning weekly Festival Playlist season pick lists, and analyzing garage coverage across PI classes, disciplines, and restrictions.

---

## Live Demo

**[Open FH6 Tuning & Seasonal Hub](https://tikay2121.github.io/tikay-fh6-tuning-hub/)**

You can use the hosted version directly in your browser or save the page locally via the built-in **Save HTML** action to run it completely offline from `file:///`.

---

## Disclaimer & Attribution

> **Fan-made project by TiKay21 ([tikay2121](https://github.com/tikay2121)).**  
> This application is **not** affiliated with, endorsed by, or sponsored by Microsoft Corporation or Playground Games.  
> *Forza Horizon* and all related trademarks, vehicle names, and event terminology are the property of their respective owners.

---

## Features

### 1. Tune Catalog
A sortable, searchable master database of your setups with real-time filtering and direct playlist syncing.
- **Full-Text & Sharecode Search:** Searches manufacturer, model, year, car type, PI value, discipline, country, notes, and both sharecodes (matching with or without spaces starting at 2 characters).
- **Multi-Select Dropdown Filters:** Searchable checkboxes for **Car Type** (all 39 official FH6 classes plus dynamically imported types), **Restrictions / Specials**, and **Country**.
- **Chip & Status Filters:** Combine multi-select chips for **Discipline** (`Road Race`, `Rally`, `Cross-Country`, `Drift`, `Drag`, `Road / Stunts`) and **PI Class** (`D`–`X`), plus quick-filter chips (`All`, `Favorites`, `META Only`, `Import`, `Own Tunes`, `3rd Party`) and a **Season Usage** filter (`All` / `In Season Picks` / `Not in Season Picks`).
- **Favorites & Badges:** Toggle favorites (`★` / `☆`) inline; pipe-separated notes (`|`) render as color-coded `META`, `IMPORT`, and tuner badges.
- **1-Click 9-Digit Sharecode Copy:** Displays sharecodes in grouped blocks (`XXX XXX XXX`) for readability, while clicking `COPY` (primary) or `ALT` (alternate) copies the raw 9-digit code without spaces for direct in-game paste.
- **Bidirectional Season Sync:** Editing a tune automatically updates all matching entries in the Season Pick List; tunes referenced in any season automatically show the synced `Season` check indicator.
- **Direct Embedding:** Save a new tune directly into an existing or new season event via *Embed directly in Season Pick List*.

### 2. Season Pick List
Organize Festival Playlist picks by season and event with drag-and-drop planning and instant sharing.
- **Season Sidebar & Event Cards:** Group picks by season and event with live entry counts, individual collapse/expand, and a global **Collapse All / Expand All** toggle.
- **Drag & Drop Reordering:** Reorder seasons in the sidebar and reorder event cards within a single season view (when no search filter is active).
- **Copy Summary (Plain & Discord):** Export the selected season as structured plain text or Discord Markdown (`###` headings, bold/italic metadata, `[FAV]` prefixes, and inline backtick sharecodes without spaces).
- **Weekly Season Generator:** Build a full week from your catalog starting from default event rows (`1-Weekly Car`, `2-The Trial`, `3-1` to `3-3 Seasonal Championship`, `PR`). Configure multi-PI checkboxes, event disciplines, and an optional **Strict Disc.** filter. Matches prioritize **Favorites → META → Alphabetical**; unmatched weekly cars automatically create a `no Tuning` stock placeholder.
- **Edit Event & Tuning Finder:** Rename or move an event, update its restriction/discipline, and re-run the Tuning Finder in **Replace** or **Append** mode (with duplicate protection by sharecode).
- **Manual Picks & Stock Cars:** Add individual picks (including `no Tuning` stock entries) with an option to automatically add new tunes to the Tune Catalog.

### 3. Coverage Matrix
A garage radar tab for identifying missing setups at a glance.
- **PI Class × Discipline Matrix:** 8×6 cross-table showing total tune counts and `META` counts per cell with color coding: red (`0` tunes), amber (`1–2` tunes), and green (`3+` tunes).
- **Restriction & Car Type Coverage:** Overview table displaying total tunes, `META` counts, and favorite counts for every custom restriction rule and dynamic car type.
- **1-Click Drill-Down:** Clicking any cell switches to the Tune Catalog and activates the exact matching filters.

### 4. Restriction Manager
Manage reusable *Horizon Specials* and custom vehicle collections.
- **19 Built-In Default Rules:** Includes collections such as `Total Muscle`, `Total Rally`, `Total Buggies & Offroad`, `Total Supercars`, `Track Life`, `Total AWD`, `Heavy Hitters`, `High Performance Dailies`, `Microcar Madness`, `Electric Vehicles`, `Rarity: Legendary`, `Honda & Acura`, `EVO vs. Impreza`, `JDM`, and country rules.
- **Complex Matching Engine:** Supports `OR` (`,`, `|`, `OR`) and `AND` (`+`, `AND`) logic, recursive nested rule lookups with cycle protection, decades (`1960s`–`2020s` or `90s`), country prefixes (`Country: Japan`), exact car-type matching, and substring matching on makes, models, and full car names.
- **Live Catalog Preview:** Shows immediately how many catalog tunes match the active rule while you add or remove entries, rename rules, create new ones, or restore defaults.

### 5. Import / Export
Seamless spreadsheet round-tripping and standalone offline HTML snapshots.
- **XLSX / XLS / CSV Import:** Trigger via file picker or **full-page drag & drop**. Automatically classifies workbook sheets by name and headers (`Tune Catalog`, `Season Pick List`, `Restrictions`).
- **Smart Upsert & Import Tagging:** Matches existing tunes first by normalized 9-digit sharecode (`sharecode` / `sharecode2`) and second by composite key (`year|make|model|piClass|piValue|discipline`). Only newly added or actually modified tunes receive the `Import` tag while preserving existing notes and favorites. Use **Clear Import Tags** to clean them up in one click after review.
- **3-Sheet XLSX Export:** Exports a dated `.xlsx` workbook containing `Tune Catalog`, `Season Pick List` (including `Event Discipline`), and `Restrictions`.
- **Save HTML Backup:** Closes all open modals/menus, serializes the complete current state (including custom restrictions, event disciplines, and a fresh `lastUpdated` timestamp) into `<script id="embedded-data">`, and downloads a standalone `.html` file.

### 6. Auto-Update Detection
Built for hosted deployments where the embedded database is updated regularly.
- The app compares the embedded `lastUpdated` timestamp in `index.html` against the visitor's `localStorage` copy.
- When a newer hosted database is detected, a banner prompts returning visitors to choose **Load new data** (replaces local data with the updated database) or **Keep my data** (dismisses the banner for that timestamp).

### 7. UI / UX
- **Dark / Light Mode** and **Compact / Normal Density** toggles persisted in `localStorage`.
- **Responsive Mobile Layout:** Dedicated layout breakpoints at `<= 900px` (scrollable navigation/tables, static header fallback) and `<= 700px` (stacked event rows and mobile-friendly generator cards).
- **Sticky Header Offset:** A `ResizeObserver` continuously updates `--header-offset` so sticky table headers and the season sidebar dock seamlessly below the top bar on desktop.
- **Global Autocomplete & Feedback:** Keyboard-navigable autocomplete (`ArrowUp`, `ArrowDown`, `Enter`, `Escape`) on season, event, category, country, car, and restriction inputs (parsing only the active segment after logical operators), plus toast notifications and a back-to-top button after scrolling `320px`.

---

## Data & Persistence

The app stores all runtime changes locally in the browser using `localStorage`, falling back to the embedded JSON block (`<script id="embedded-data" type="application/json">`) on first launch or after a reset.

| Storage Key | Purpose |
| :--- | :--- |
| `fh6_tuning_seasonal_hub_v5` | Primary state (`appData`: tunes, seasonal picks, season order, `lastUpdated`). |
| `fh6_custom_restrictions_v1` | Dictionary of custom and default restriction rules (`SPECIAL_RESTRICTION_RULES`). |
| `fh6_event_disciplines_v1` | Per-event discipline mapping (`eventDisciplines`). |
| `fh6_theme_mode_v1` | UI theme preference (`dark` or `light`). |
| `fh6_density_mode_v1` | Table density preference (`compact` or `normal`). |
| `fh6_db_last_updated_dismissed_v1` | Timestamp of a dismissed hosted database update banner. |

### Data Model Overview
- `appData.tunings`: Array of tune objects containing `id`, `category`, `year`, `make`, `model`, `piClass`, `piValue`, `sharecode`, `sharecode2`, `discipline`, `country`, `favorite`, `seasonUsed`, and `notes`.
- `appData.seasonalPicks`: Array of playlist picks containing `id`, `season`, `event`, `restriction`, `year`, `make`, `model`, `piClass`, `piValue`, `piRaw`, `sharecode` (9 digits or `no Tuning`), and `tag`.
- `appData.seasonOrder`: Ordered array of season names controlling sidebar and *All Seasons* display order.
- `appData.lastUpdated`: Unix timestamp updated automatically when exporting via **Save HTML**.
- `eventDisciplines`: Key-value map (`"Season|||EventName" → discipline`) controlling event header badges.
- `SPECIAL_RESTRICTION_RULES`: Key-value dictionary (`ruleName → string[]`) powering the Restriction Manager, filters, and generators.

> **Reset DB:** Clears `fh6_tuning_seasonal_hub_v5`, `fh6_event_disciplines_v1`, and `fh6_custom_restrictions_v1` from `localStorage` and reloads the page cleanly from `#embedded-data`.

---

## Tech Stack & Architecture

- **Single-File SPA:** Built with **HTML5**, **CSS3 (Custom Properties)**, and **Vanilla JavaScript (ES6+)** — zero build tools, bundlers, or backend services required.
- **External Libraries (CDN):**
  - **[SheetJS (`xlsx-0.20.2`)](https://cdn.sheetjs.com/xlsx-0.20.2/package/dist/xlsx.full.min.js)** for client-side `.xlsx`, `.xls`, and `.csv` parsing and generation (with graceful offline checks).
  - **[Google Fonts (`Inter`)](https://fonts.google.com/specimen/Inter)** for typography (`400–800`), with system sans-serif fallbacks.

### File Structure
```text
tikay-fh6-tuning-hub/
├── index.html   # Complete self-contained application (HTML, CSS, JS & embedded JSON DB)
└── README.md    # Project documentation
