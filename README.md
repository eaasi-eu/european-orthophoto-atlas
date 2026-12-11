# European Orthophoto Atlas · EAASI (beta)

Interactive map of national aerial imagery and orthophoto programmes in Europe, published by the
European Association of Aerial Surveying Industries (EAASI).

Live site: https://orthophoto-atlas.eaasi.eu
Sister atlas: [European LiDAR Atlas](https://lidar-atlas.eaasi.eu)

## About the data

The country profiles were compiled from open sources only (agency portals, INSPIRE metadata,
EuroSDR material and public tenders), not provided by the national mapping agencies.
EAASI checked them against official sources in December 2026. Values marked *Not confirmed*
still lack an official source.

Do you have more up-to-date information or data to add, or have you found an error?
Write to info@eaasi.eu.

## Files

- `index.html`: the viewer (d3 + topojson, no build step)
- `data.json`: country profiles and review status
- `i18n.js`: interface texts in EN, ES, PT, FR, IT, DE, NL
- `lang/*.json`: translations of the country profiles
- `europe.topo.json`: boundaries (Natural Earth)
- `CNAME`: custom domain for GitHub Pages

Add `?lang=es` (or `pt`, `fr`, `it`, `de`, `nl`) to the URL to open the atlas in another language.

#EAASI #weareEAASI · www.eaasi.eu
