# Changelog

## 2026-12 — Palette and numbering

- Applied the hsafi.com colour palette across the module (CSS, inline styles and all canvas widgets): teal for good / mid-band, coral for bad / low-band, orchid for congestion / high-band, peach for caution. Darker same-hue inks are used only for small text, where the pastel tones would be hard to read.
- Removed leading zeros from section numbers (0–9) and widget labels (Widget 1–9).
- No changes to any model, calculation or widget behaviour.

## 2026-07 — Twin sandbox (digital-twin workflow widget)

- **Added the Twin sandbox widget** as new section 21 (`#s29`), inserted immediately after the Digital twin networks section containing W08.
- **Deployed vs candidate comparison**: a frozen deployed baseline next to the editable candidate scenario, with improvement/degradation deltas computed on raw model values and shown at display precision.
- **Deploy / reset loop**: *Deploy candidate* promotes the candidate to the new baseline (deltas zero out); *Reset candidate* restores defaults without touching the baseline.
- **Monte-Carlo what-if trials**: 200 seeded, deterministic trials perturbing demand (lognormal jitter) and site failures around the candidate; reports coverage-hole and severe-congestion probabilities, p90/worst utilisation, and mean failed sites. Results are marked stale if the candidate changes.
- **Scenario presets**: *Dense urban event*, *Rural stretch*, *Resilience test* — each edits the candidate only; the deployed baseline stays frozen.
- Model core lives in a single `DTWIN` namespace with named, commented parameters; self-tests are exposed as `DTWIN.selfTest()` (manual, not run on page load).
- Navigation and section eyebrow numbering 21–28 shifted to 22–29; **no section anchors changed**.
- **W08 logic unchanged** — the new widget complements it (W08: what a twin monitors; Twin sandbox: what a twin is for).

## Earlier — module robustness pass

- Guarded per-widget initialisation (one failure can no longer disable the page) and shared slider binding.
- Hi-DPI responsive canvases; animation loops gated by visibility and `prefers-reduced-motion`.
- Fixes: round-robin scheduler turn logic, digital-twin fail check, energy "all-on max" baseline.
- Extracted documented parameter blocks in the coverage, beamforming, scheduler, and energy models.
- Per-widget reset and preset scenario buttons.
