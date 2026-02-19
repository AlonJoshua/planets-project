# CLAUDE.md

This file provides guidance for AI assistants working with the planets-project codebase.

## Project Overview

A Node.js script that processes NASA Kepler mission exoplanet data to identify potentially habitable planets. It reads a large CSV dataset from the NASA Exoplanet Archive and filters candidates based on established habitability criteria.

## Repository Structure

```
planets-project/
├── index.js          # Main entry point — all application logic
├── kepler_data.csv   # NASA Kepler dataset (~9,617 data rows + comment header)
├── package.json      # Node.js project manifest
└── package-lock.json # Locked dependency versions
```

## Running the Project

### Install dependencies

```bash
npm install
```

### Run the script

```bash
node index.js
```

**Expected output:** A list of confirmed habitable planet names (e.g., `Kepler-442 b`) followed by the total count.

> Note: The `npm test` script is not implemented — it exits with an error. There is currently no test suite.

## Key File: `index.js`

The entire application lives in one file. It:

1. Opens `kepler_data.csv` as a Node.js readable stream
2. Pipes the stream through `csv-parse` to parse rows into objects keyed by column name
3. Lines starting with `#` are treated as comments and skipped automatically
4. Each parsed row is tested against `isHabitablePlanet()` and matching planets are collected
5. On stream end, the Kepler names and total count are printed to stdout

### Habitability Filter (`isHabitablePlanet`)

A planet passes the filter if all three conditions are met:

| Field | Condition | Meaning |
|---|---|---|
| `koi_disposition` | `=== 'CONFIRMED'` | Confirmed exoplanet (not a false positive or candidate) |
| `koi_insol` | `> 0.36 && < 1.11` | Insolation flux within habitable zone (Earth flux units) |
| `koi_prad` | `< 1.6` | Planetary radius less than 1.6 Earth radii (rocky/Earth-sized) |

These thresholds come from the conservative habitable zone definition used in planetary science research.

## Dataset: `kepler_data.csv`

- **Source:** NASA Exoplanet Archive — http://exoplanetarchive.ipac.caltech.edu
- **Snapshot date:** February 6, 2021
- **Format:** CSV with a multi-line `#`-prefixed comment header describing each column
- **Size:** ~9,617 data rows

### Key columns used by the application

| Column | Description |
|---|---|
| `kepler_name` | Human-readable planet name (e.g., `Kepler-442 b`) |
| `koi_disposition` | Exoplanet Archive disposition: `CONFIRMED`, `FALSE POSITIVE`, `CANDIDATE` |
| `koi_insol` | Insolation flux received by the planet [Earth flux] |
| `koi_prad` | Planetary radius [Earth radii] |

Many other columns exist in the dataset (orbital period, transit depth, stellar parameters, etc.) but are not used by the current application.

## Dependencies

| Package | Version | Purpose |
|---|---|---|
| `csv-parse` | `^5.5.1` | Streaming CSV parser (CommonJS `parse` function from `csv-parse/lib`) |

This project uses the v5 API of `csv-parse`. The `parse()` function is imported directly:
```js
const { parse } = require('csv-parse');
```

Earlier versions of `csv-parse` used a different import path — this was migrated across commits `c6f7795` and `f330af5`.

## Development Conventions

- **Single-file design:** All logic is in `index.js`. Keep it simple unless there is a strong reason to split.
- **Streaming I/O:** The CSV is read as a stream for memory efficiency — do not buffer the entire file into memory.
- **No build step:** Plain CommonJS Node.js — no transpilation, bundler, or TypeScript.
- **No framework:** No Express or other web framework; this is a standalone CLI script.
- **Error handling:** Stream errors are logged via the `.on('error', ...)` handler on the parse pipeline.

## Git History Summary

| Commit | Description |
|---|---|
| `839c4d4` | Initial commit — added `kepler_data.csv`, `package.json`, bare `index.js` |
| `9ca28fc` | Added raw file read stream (no parsing yet) |
| `17e3cd2` | Integrated `csv-parse` to parse rows into objects |
| `00dadff` | Added `isHabitablePlanet` filter and `habitablePlanets` array |
| `654a6e6` | Print `kepler_name` for each habitable planet |
| `c6f7795` | Migrated to `csv-parse` v5 API |
| `f330af5` | Updated to latest `csv-parse` version |

## Common Tasks for AI Assistants

**Adding a new filter criterion:** Modify the `isHabitablePlanet` function in `index.js`. Column names must exactly match the headers in `kepler_data.csv` (see the `# COLUMN` comment lines at the top of the CSV for the full list).

**Inspecting available columns:** The CSV file starts with comment lines in the format `# COLUMN <name>: <description>`. There are ~50+ columns covering orbital, transit, and stellar parameters.

**Installing dependencies after a fresh clone:**
```bash
npm install
```

**Checking Node.js version:** The project runs on Node.js v22+. No `.nvmrc` or `.node-version` file is present.
