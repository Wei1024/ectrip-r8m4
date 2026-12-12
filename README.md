# 東海岸之旅 · 12/25–12/29

Interactive itinerary site. Plain static files, no build step.

- `index.html`: interactive version (map, live weather, checklist)
- `simple.html`: the original plain version, good for printing

## Edit the trip

All trip data lives near the top of the `<script>` in `index.html`:

- `P`: places (name, Google Maps query, `[lat, lng]`, short description)
- `DAYS`: each day's items, route (`path`), hotel and weather location
- `PACK`: the packing checklist

## Deploy to GitHub Pages

```bash
git init && git add . && git commit -m "East coast trip site"
gh repo create <repo-name> --public --source . --push
gh api repos/{owner}/<repo-name>/pages -X POST -f "source[branch]=main" -f "source[path]=/"
```

The site appears at `https://<your-username>.github.io/<repo-name>/` after a minute.
Note: free GitHub Pages sites are public (the page has `noindex`, so search engines skip it, but anyone with the link can open it).

## Third-party services (all free, no keys)

- Map: Leaflet + OpenStreetMap tiles (falls back to Esri if OSM tiles fail)
- Weather: Open-Meteo forecast, available about 16 days ahead
