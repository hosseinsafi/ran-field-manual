# RAN / Radio / Baseband — An Interactive Field Manual

A single-file interactive learning module on mobile networks: 4G → 5G → 5G-Advanced → 6G, with a focus on the RAN — radio, baseband, spectrum, scheduling, mobility, Open RAN, AI-RAN, energy, and digital twin networks.

**Live:** https://hsafi.com/ran-field-manual/

Everything lives in one self-contained `index.html`: prose, diagrams, and eleven interactive canvas widgets, with no build step and no runtime dependency beyond Google Fonts (the page degrades gracefully offline to system fonts).

## What it teaches

The module walks from end-to-end architecture down to the physical layer and back up to operations: how coverage and capacity trade off, why beamforming and massive MIMO work, how link adaptation and schedulers behave, why handover parameters matter, what Open RAN and AI-RAN change, where the energy goes, and how operators use KPIs and digital twins to run networks safely. Each concept pairs short technical prose with an interactive model whose assumptions are stated explicitly.

## Key interactive widgets

| # | Widget | Idea |
|---|--------|------|
| W01 | Architecture & O-RAN explorers | Click-through network element maps |
| W02 | Coverage vs capacity | Band, sites, bandwidth, power, demand → SINR map and verdict |
| W03 | Beamforming | Array size, steering, interferers, tilt → gain/SINR/throughput |
| W04 | Link adaptation | SINR, mobility, rank → MCS/BLER/throughput |
| W05 | Scheduler | PF / round-robin / max-C/I with URLLC pre-emption, live |
| W06 | Handover | Speed, hysteresis, TTT → ping-pong vs late-HO failures |
| W08 | Digital twin monitor | Live twin map: traffic scenarios, site failure, small cells |
| W09 | Energy | Carriers, antenna config, sleep depth → power and savings |
| W10 | Evolution map | Clickable 4G→6G technology timeline |
| **W-Twin** | **Twin sandbox** | **The digital-twin workflow: deployed baseline → candidate scenario → forecast deltas → deploy or discard, plus seeded 200-trial Monte-Carlo what-ifs and scenario presets** |

All widget models are deliberately simple, transparent, and parameterised in named, commented blocks — educational physics, not planning tools.

## Run locally

Open `index.html` in any modern browser. No server or build step is required. If you prefer serving it (e.g. for consistent font loading):

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Publish with GitHub Pages

1. Push this repository to GitHub.
2. Repository **Settings → Pages → Source**: select *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. The module will be served at `https://<user>.github.io/<repo>/` (index.html is picked up automatically).

## Project structure

```
index.html    the entire module — final, self-contained deliverable
README.md     this file
CHANGELOG.md  change history
```

## Limitations and educational scope

Every model here is a transparent sketch built from a handful of textbook formulas: log-distance path loss with log-normal shadowing, truncated-Shannon spectral efficiency, fair-share scheduling, independent site failures. There is no ray tracing, no uplink modelling in the widgets, no calibration against live network counters, and no vendor-specific behaviour. Displayed numbers are rounded and directional by design. Nothing in this module should be used for RF planning, dimensioning, or operational decisions — its purpose is to make the *reasoning* of RAN engineering visible and explorable.

## Suggested future improvements

- Accessibility pass: keyboard/ARIA support for the SVG explorers, canvas aria-labels, non-colour risk encoding.
- Mobile navigation polish (collapsible section list).
- An uplink widget to match the module's "uplink is the limiting direction" section.
- Generate section/nav numbering from document order to remove manual renumbering.
- Optional: scan-angle beam broadening and per-band element gain in the beamforming model.
