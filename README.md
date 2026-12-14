# AI Pulse: Model Constellation

Every notable AI model and product release from the last 30 days, plotted as a starfield — date on the horizontal axis, provider on the vertical axis, brightness by recency. Faint lines trace each provider's constellation.

**Live demo:** https://dikshant-exe.github.io/-AI-Pulse-Model-Constellation/

## Features

- **Constellation view** — 50+ recent AI releases as stars on a canvas; date → x, provider → y, brightness by recency
- **Orbit view** — radial constellation mode where providers form orbital rings
- **Grid / List view** — browsable card grid of filtered releases
- **Time machine slider** — filter releases by date range with smooth easing
- **Provider / type / confidence filter chips** — isolate any slice of the data
- **Search** — search model name, provider, or notes
- **Detail inspector** — click any star (or use arrow keys + Enter) to open its note, source link, confidence badge, and related releases from the same provider
- **Watchlist** — star releases you care about (`W` key); persists in your browser
- **Share links** — copy a URL hash that restores your view, provider filters, time range, search, and selection
- **Price radar** — SVG chart of input pricing per 1M tokens across selected providers
- **Export** — download `data/releases.json` or CSV of the current view (`E` key)
- **Keyboard operable** — arrows navigate, Enter opens source, `/` searches, `W` watchlist, `F` fullscreen, `S` sound, `T` theme, `E` export, `Esc` closes
- **Sound engine** — subtle Web Audio cues on interactions (`S` key)
- **Dark mode** — system-detect with manual toggle, persisted in localStorage
- **Accessibility** — focus outlines, ARIA labels, reduced-motion support, high-contrast focus rings
- **Legal & compliance** — cookie consent banner, Privacy Policy, Terms of Service, source-linked data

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
     "date": "2026-12-14",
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
- [x] Command palette / keyboard shortcuts
- [x] Searchable release feed
- [x] Per-day price radar (SVG)
- [x] Grid / Orbit / List views
- [x] Watchlist with localStorage
- [x] Cookie consent + Privacy Policy + Terms
- [x] CSV / JSON export
- [x] Fact audit and source citations

## Legal

See `Privacy Policy` and `Terms of Service` modals on the site. Not affiliated with any provider listed. All data links to public sources.

## License

MIT
