<p align="center">
  <img src="assets/banner.svg" alt="Global War Atlas — every war, every era, one world" width="100%">
</p>

<h1 align="center">Global War Atlas</h1>

<p align="center"><b>Five thousand years of human conflict on one spinning globe — from ancient conquests to wars still raging today.</b></p>

<p align="center">
  <img alt="No build step" src="https://img.shields.io/badge/build-none-2ea44f">
  <img alt="globe.gl" src="https://img.shields.io/badge/render-globe.gl-d4b871">
  <img alt="5000 years" src="https://img.shields.io/badge/span-5000%20years-e05555">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue">
</p>

History class never let you *spin* it. **Global War Atlas** plots major armed conflicts across all of recorded history onto an interactive 3D globe — click a marker, read the story, scrub through five millennia, and watch where and when the world fought.

## A look inside

<p align="center">
  <img src="assets/screenshot.png" alt="The Global War Atlas 3D globe with conflict markers" width="100%">
</p>

<p align="center"><i>Spin the globe, click a marker, scrub the timeline.</i></p>

## What it does

- **Interactive 3D globe** with a marker for every catalogued conflict, colored by status (ongoing vs ended)
- **Detail panels** with sides, dates, outcome, casualties, territorial changes, and historical significance
- **Dual-handle timeline scrubber** from 3000 BCE to the present, with era jump buttons
- **Deep filters** — status, era, time range, country or empire, conflict type, duration, and troop scale
- **Day / Night / Topo** globe textures
- **Full-text search** across war names, countries, and empires

## Quick start

It's a static site, but it loads globe.gl and its map textures from a CDN, so it needs an internet connection.

```bash
git clone https://github.com/Climax53/global-war-atlas.git
cd global-war-atlas
# open index.html (needs internet for the globe.gl CDN)
```

## About the data

All conflict data is embedded in the page — no server, no account. It's compiled from public historical sources as an **educational reference and visualization**, not an authoritative record. Dates and figures for ancient conflicts are necessarily estimates; corrections via PR are very welcome.

## Built with

Vanilla JavaScript and [globe.gl](https://github.com/vasturiano/globe.gl) for the 3D globe. No build step.

## License

[MIT](LICENSE)

---

<p align="center"><sub>Made with care as part of <b>Reuben's</b> little toolbox.</sub></p>
