# GNSS Acquisition Quality Pipeline — Demo

> ⚠️ **Demo only — all data is synthetic.**  
> No real session IDs, no real operator names, no real vehicle IDs, no real company data.

## What it does

A browser-based pipeline that parses GNSS PositionProcessing emails and generates a structured acquisition quality report with:

- Interactive map (PDOP / satellite count / DRMS / ambiguity / degradation layers)
- Inline charts (PDOP distribution, year-over-year consistency, CDF of accuracy)
- Printable customer report (PDF-ready)
- Optional AI narrative via Anthropic API

## How to use

Open `index.html` in any modern browser — no server required.

Or visit the live demo on GitHub Pages (see repository settings).

**To try it:** Click **★ Load synthetic sample sessions** → **⚙ Parse emails** → **▶ Run pipeline**

## Tech stack

- Vanilla HTML / CSS / JavaScript (no framework, no build step)
- [Leaflet.js](https://leafletjs.com/) for mapping
- [Chart.js](https://www.chartjs.org/) for charts
- [Anthropic API](https://console.anthropic.com) (optional, for AI narrative)

## License

MIT — free to use and adapt.
