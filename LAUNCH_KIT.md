# AI Pulse: Model Constellation — Launch Kit

Author: Dikshant Shrestha
Repo: https://github.com/dikshant-exe/-AI-Pulse-Model-Constellation
Demo: https://dikshant-exe.github.io/-AI-Pulse-Model-Constellation/

---

## (a) LinkedIn post (110–140 words)

Most AI dashboards are card grids. This one is an instrument.

I built AI Pulse: Model Constellation — a starfield where every recent AI release is a star. Date on the x-axis, provider on the y-axis, brightness by recency. Faint lines trace each provider's constellation.

Drag the time machine slider. Toggle providers. Click a star for the source and confidence badge. Copy a share link that restores your filters.

No frameworks, no build step, just one HTML file and a JSON data file anyone can contribute to.

What's the most interesting AI release you've seen this month?

[Repo link] [Demo link]

---

## (b) 3 alternative hooks

1. "I stopped scrolling when I saw AI releases as constellations instead of cards."
2. "Card grids are for dashboards. Starfields are for exploration."
3. "What if every AI release was a star you could click?"

---

## (c) 15-second screen-recording shot list

0–3s: Open on the starfield, dark theme, stars pulsing by recency
3–6s: Drag the time-machine slider left, stars fade out as older releases drop off
6–9s: Press `/`, type a model name, command palette jumps to it
9–12s: Click a star, detail card slides in with source link and confidence badge
12–15s: Click "Copy share link", paste the URL, filters restore on reload

---

## (d) X/Twitter thread (5 posts)

1/ Most AI dashboards are card grids. I built one that's a constellation. AI Pulse plots every recent AI release as a star — date on x, provider on y, brightness by recency. https://dikshant-exe.github.io/-AI-Pulse-Model-Constellation/

2/ Drag the time-machine slider and watch history rewind. Toggle providers to isolate their constellations. Click any star for the source + confidence badge. No frameworks, no build step — one HTML file and a JSON anyone can PR to.

3/ Keyboard-only navigation: arrows move between stars, Enter opens, Esc closes. Press `/` to open the command palette and jump to any model. Copy a share link that restores your exact filters.

4/ The data lives in data/releases.json — 40+ releases from the last 30 days, every one sourced. Open-weight models, reasoning models, voice models, healthcare variants. If it's not sourced, it's not in.

5/ Built by @dikshant-exe. Contribute a release via PR. What model should we add next? https://github.com/dikshant-exe/-AI-Pulse-Model-Constellation

---

## (e) Show HN title and first comment

**Title:** AI Pulse: Model Constellation — every recent AI release as a starfield

**First comment:** Hi, I built this to explore AI releases as a constellation instead of a card grid. Date maps to x-axis, provider to y-axis, brightness to recency. Data is in a public JSON file so anyone can contribute releases via PR. All entries are sourced and confidence-tagged. Happy to answer questions about the build (vanilla JS, canvas, no build step).

---

## (f) 5 reply templates for likely comments

1. "Thanks! It's vanilla JS + canvas, one HTML file. The data lives in data/releases.json — open to PRs."
2. "Great question. Confidence is 'verified' only when I could cross-check the source; everything else is tagged unverified and excluded from headline stats."
3. "Yes — click 'Copy share link' and the URL hash stores your provider picks, search, and date range. It restores on reload."
4. "Absolutely. Open a PR adding an entry to data/releases.json following the schema in the README."
5. "GitHub Pages, auto-deployed via the pages.yml workflow on push to main."

---

## (g) Week 1 posting schedule

- **Day 1 (Tuesday):** LinkedIn post with 15-second video embedded natively; repo link in first comment
- **Day 2 (Wednesday):** X thread posted in the morning; reply to early comments within the hour
- **Day 3 (Thursday):** Show HN submission
- **Day 4 (Friday):** "What I learned building it" breakdown post
- **Day 5 (Monday):** Engage with all comments, merge good PRs publicly, thank contributors
- **Day 7 (Sunday):** Plan "v1.1 shipped" update from feedback

---

## Repo description & topics

**Description:** AI Pulse — Model Constellation. Every recent AI release as a starfield. Date → x, provider → y, brightness by recency. Vanilla JS, canvas, no build step.

**Topics:** ai, llm, dataviz, canvas, vanilla-js, static-site, model-constellation, github-pages

---

## Social-preview image brief (1280×640)

Dark starfield background with a bright central cluster of connected stars. Title "AI Pulse: Model Constellation" in Space Grotesk at top-left. Subtitle "Every AI release as a star" below. Small provider-color dots scattered across. Author handle @dikshant-exe bottom-right. Export as PNG, 1280×640.
