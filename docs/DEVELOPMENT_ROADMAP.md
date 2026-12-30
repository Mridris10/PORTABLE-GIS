# GIS Idris Development Roadmap

## Product goal

Build a mobile-first browser GIS workstation so Nigerian students can learn and complete practical geospatial workflows on Android phones, tablets or computers. Target useful parity with selected ArcGIS workflows, not complete ArcGIS equivalence.

## Phase 0 — Stabilise the baseline

- Preserve the original application.
- Catalogue controls, import/export paths and processing tools.
- Add smoke tests for startup, layer loading, project save/open, layouts and exports.
- Record external dependencies and licences.
- Establish supported devices and performance budgets.

## Phase 1 — Mobile-first UX

- Map-first screen with collapsible tool drawers and touch-friendly controls.
- Bottom navigation: Map, Data, Analysis, Layout, Learn.
- Responsive layer list and attribute table with search and horizontal scrolling.
- Guided workflows with plain-language explanations and undo/cancel.
- Test low-memory Android devices and narrow screens.

## Phase 2 — Vector GIS

- Geometry validation and repair feedback.
- Buffer, clip, intersect, union, dissolve, difference, merge and spatial join.
- Field calculator, expression selection, statistics and summaries.
- CRS identification/reprojection with warnings for unknown CRS.
- GeoJSON, KML, GPX, CSV and zipped Shapefile import/export.

## Phase 3 — Raster and remote sensing

- Raster metadata, band selection and visualisation.
- NDVI, NDWI and band arithmetic.
- DEM hillshade, slope, aspect and contour generation.
- Classification with training samples and accuracy reporting.
- Browser-side processing for modest data; optional server processing for large jobs.

## Phase 4 — Cartography and reporting

- Multiple map frames, inset maps, legends, north arrows, scale bars and coordinate grids.
- Label rules, graduated/unique-value symbology and colour ramps.
- PDF/PNG print layouts with scale and page-size controls.
- Student practical report templates with methods, maps and metadata.

## Phase 5 — Nigerian learning and data hub

- State/LGA/ward-oriented dataset discovery.
- Tutorials for CRS, digitising, georeferencing, spatial analysis, remote sensing and cartography.
- Practice datasets with source, date, licence and attribution.
- Nigeria-relevant exercises: flood exposure, accessibility, land use, population, agriculture and groundwater.

## Phase 6 — Offline and collaboration

- Installable PWA and service-worker caching.
- Local project storage with storage quota management.
- Offline-capable tools and queued sync.
- Optional account/cloud sync and shareable project packages.
- Conflict handling and privacy controls.

## Engineering guardrails

Keep existing workflows available during refactoring. Warn before loading large datasets. Never expose secret keys in frontend code. Document dependencies and data licences. Test Android Chrome, iOS Safari and desktop. Validate geodetic transformations before survey-grade claims.