# GIS Idris — Portable GIS Workstation

A browser-based GIS workstation being developed mobile-first for Nigerian students, with support for Android phones, tablets and desktop browsers.

## Current baseline

The original Netlify application is preserved as `index.html`. It is a single-page HTML/CSS/JavaScript application using Leaflet and related geospatial libraries loaded from CDNs.

## Development principles

- Preserve current workflows before refactoring.
- Build a touch-friendly, map-first mobile interface.
- Make appropriate tools available offline and clearly identify network-dependent functions.
- Support open geospatial formats and record dataset provenance/licences.
- Keep credentials and secret keys out of client-side code.
- Validate coordinate transformations before survey-grade use.

## Project documents

- `docs/BASELINE_AUDIT.md` — current application assessment.
- `docs/DEVELOPMENT_ROADMAP.md` — phased development plan.
- `docs/DATA_SOURCES_NIGERIA.md` — candidate Nigerian and global open-data sources.

## Run locally

Serve this directory with a static web server, for example:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.
