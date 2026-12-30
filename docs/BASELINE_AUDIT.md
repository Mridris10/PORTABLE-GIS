# Baseline Audit — 30 December 2026

## Source received

The supplied Netlify deployment archive contained one file: `index.html` (168,634 bytes). Preserve this source unchanged while preparing the first refactor.

## Observed implementation

- Single-page HTML/CSS/JavaScript application.
- Leaflet 1.9.4 and Leaflet Draw 1.0.4 referenced from unpkg CDN URLs.
- Responsive CSS includes a small-screen layout breakpoint.
- Interface includes map, layers, data, layout, selection, insertion and tools workflows.
- In-app help describes vector imports, coordinate tools, measurement, Turf.js geoprocessing, project save/open, layout/print, spatial pattern tools and OSM extraction.
- Status text identifies WGS84 storage and A4 portrait layout as startup defaults.

## Risks and work to verify

- Audit every external script and stylesheet URL, version and licence.
- Verify imports, exports and project persistence using test datasets.
- Test mobile interactions, keyboard accessibility and screen-reader labels.
- Validate coordinate transformations against known control data. Do not use Minna-belt parameters for official survey work without independent verification.
- Review OpenStreetMap attribution and service usage policies.
- Determine which raster operations are implemented versus only described.

## Recommendation

Do not replace the current app wholesale. First inventory features and add regression tests, then extract modules incrementally while keeping the current deployment usable.