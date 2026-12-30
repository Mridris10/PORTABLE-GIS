# GIS Idris — Portable Vector GIS Workstation

GIS Idris is a browser-based, mobile-friendly **vector GIS workstation** designed to make practical GIS work more accessible to students and practitioners, including users working primarily from Android phones and tablets.

## Scope

This release focuses on vector GIS and cartography. **Raster processing is intentionally out of scope**: raster analysis, GeoTIFF workflows, NDVI, NDWI, DEM terrain processing and raster classification are not part of this application release.

## Existing capabilities

- Interactive Leaflet map with basemap selection and coordinate display.
- Vector data import: GeoJSON, KML, GPX, CSV point coordinates and zipped Shapefiles.
- Layer management, styling, visibility and ordering.
- Point, line and polygon drawing; distance and area measurement.
- Attribute table editing, adding fields, attribute queries and field calculator.
- Vector geoprocessing and spatial analysis tools available in the application.
- OpenStreetMap feature extraction and Nigeria administrative boundary loading.
- Map composition with title, legend, north arrow, scale bar, grid and print/export.
- Save and reopen GIS Idris project files.

## Mobile and installation

The application includes a responsive phone layout, a web app manifest and a service worker. Previously loaded app files and external GIS libraries can be cached by the browser. Map tiles and remote data services still require an internet connection; offline operation is therefore partial, not a guarantee of full offline GIS processing on first launch.

## Deployment

The repository includes a GitHub Actions workflow at `.github/workflows/deploy.yml`. It publishes the repository root to GitHub Pages whenever changes are pushed to `main`.

To enable deployment if GitHub has not enabled Pages automatically:
1. Open **Settings → Pages** in the repository.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. Open the **Actions** tab and check the latest **Deploy GIS Idris to GitHub Pages** run.
4. When the run succeeds, open the Pages URL shown in the workflow's deployment environment.

## Data and service attribution

- OpenStreetMap data is © OpenStreetMap contributors and is subject to the Open Database License. Keep attribution visible when using OSM data.
- Esri basemap tiles are subject to Esri's applicable terms and attribution requirements.
- Other external data providers may have separate access, licensing and attribution conditions. Check each dataset before reuse.

## Important use note

Coordinate transformations and geoprocessing outputs should be checked against known control data and representative test datasets before use in legal, cadastral or other survey-grade work. This educational workstation is not a substitute for professional quality control.
