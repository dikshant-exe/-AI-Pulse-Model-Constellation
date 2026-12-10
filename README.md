# AI Pulse: Model Constellation

Every notable AI model and product release from the last 30 days, plotted as a starfield — date on the horizontal axis, provider on the vertical axis, brightness by recency. Faint lines trace each provider's constellation.

![Demo placeholder](docs/demo.gif)

**Live demo:** https://dikshant-exe.github.io/-AI-Pulse-Model-Constellation/

## Features

- **Constellation view** — 40+ recent AI releases as stars on a canvas; date → x, provider → y, brightness by recency
- **Time machine slider** — filter releases by date range with smooth easing
- **Provider toggles** — click a provider pill to isolate its constellation
- **Detail cards** — click any star (or use arrow keys + Enter) to open its note, source link, and confidence badge
- **Share links** — copy a URL hash that restores your provider selection, search, and date range
- **Keyboard operable** — arrows navigate stars, Enter opens, Esc closes, `/` opens the command palette
- **List-view fallback** — shows when canvas is unavailable or reduced motion is on
- **Dark mode** — system-detect with manual toggle, persisted in localStorage

## How it works

- `data/releases.json` holds every release with date, provider, name, type, note, source URL, and confidence
- `index.html` is a single file with inline CSS and vanilla JS — no frameworks, no build step, no external requests except Google Fonts
- The canvas renders stars and same-provider connector lines; filters run against the live dataset, never hardcoded
- Anyone can add a release: edit `data/releases.json` and open a PR

## How to add a release via PR

1. Fork the repo and create a branch: `git checkout -b add-release`
2. Open `data/releases.json` and append an object:
   ```json
   {
     "date": "2026-12-10",
     "name": "Model Name",
     "provider": "Provider",
     "type": "model",
     "note": "One-line fact.",
     "source": "https://provider.example.com/announcement",
     "confidence": "verified"
   }
   ```
3. Commit and push your branch
4. Open a pull request against `main`

## Data schema

`data/releases.json` is an array of:
```json
{
  "date": "YYYY-MM-DD",
  "name": "string",
  "provider": "string",
  "type": "model | product",
  "note": "string",
  "source": "https://url",
  "confidence": "verified | unverified"
}
```

`data/themes.json` is an array of:
```json
{
  "title": "string",
  "summary": "string",
  "items": [
    { "month": "YYYY-MM", "text": "string", "source": "https://url" }
  ]
}
```

## Roadmap

- [x] Canvas starfield with time-machine slider
- [x] Provider constellation toggles
- [x] Detail cards with confidence badges
- [x] Shareable URL hash state
- [x] Command palette (`/`)
- [x] Searchable release feed
- [ ] Per-day SVG bar chart
- [ ] Four theme cards
- [ ] Sources section with full citations
- [ ] Fact audit report

## License

MIT
