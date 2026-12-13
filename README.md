# Minnesota State Park Explorer

An independent web GIS for exploring Minnesota state parks. Built with MapLibre GL JS, HTML, CSS, and JavaScript, with static GIS data planned for GeoJSON and PMTiles.

## Current status

This is the initial interface prototype. It currently uses clearly labeled demonstration park locations and amenity values. **The demonstration data is not authoritative and must be replaced with validated Minnesota State Parks data before public use.**

## Run locally

Because the app loads local data files, serve this folder over HTTP rather than opening `index.html` directly. For example, with Python:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Planned data migration

- `data/parks.geojson`: statewide park points and amenity attributes.
- `data/boundaries.pmtiles`: park boundary vector tiles.
- `data/parks.json`: park descriptions and detail content.
- `assets/images/parks/`: optimized park photographs.

The source of truth for GIS editing will remain the ArcGIS Pro geodatabase. Web-ready files will be exported from validated local copies.

## Deployment

Enable GitHub Pages in **Settings → Pages**, selecting **Deploy from a branch**, branch `main`, folder `/ (root)`.

## Technology

- [MapLibre GL JS](https://maplibre.org/maplibre-gl-js/docs/)
- GeoJSON for point data
- PMTiles for static vector tile archives (planned)
- GitHub Pages for static site hosting

## License

No license has been selected yet. Add one before inviting reuse or contributions.
