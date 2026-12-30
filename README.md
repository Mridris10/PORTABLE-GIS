# GIS Idris — GIS Workstation

GIS Idris is a browser-based GIS workstation intended to make practical geospatial work accessible on Android phones, tablets and desktop computers, with a focus on students in Nigeria.

## Baseline

The original Netlify deployment is a single-page HTML application using Leaflet and Leaflet Draw with additional GIS functionality. The source file is 168,634 bytes and is being prepared for source-control upload. Do not replace it with a rewritten application until its workflows have been inventoried and tested.

## Development principles

- Preserve existing workflows and add regression tests before refactoring.
- Design mobile-first with touch-friendly controls and a map-first workspace.
- Support offline project access where browser storage permits; explain which tools require connectivity.
- Use open geospatial formats and document data provenance, licences and attribution.
- Avoid exposing API keys or credentials in client-side code.
- Provide beginner-friendly guided workflows alongside advanced tools.
- Test on Android Chrome, iOS Safari and desktop browsers.

## Roadmap

See `docs/DEVELOPMENT_ROADMAP.md`.

## Baseline audit

See `docs/BASELINE_AUDIT.md`.

## Nigerian data sources

See `docs/DATA_SOURCES_NIGERIA.md`.

## Local run

Serve the project directory with a static server, for example `python -m http.server 8000`, then open `http://localhost:8000`.

## Important

Do not claim complete ArcGIS parity. Implement and verify individual capabilities incrementally. Verify coordinate transformations against trusted control data before any survey-grade use.