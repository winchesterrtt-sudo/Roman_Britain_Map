# Roman Britannia, AD 125 – zoomable map

A zoomable web version of Mark Vickery's A2 print map of the Roman province of Britannia in AD 125,
early in the reign of Hadrian. It is shown on https://www.winchesterrtt.com/roman-map-of-britannia, which
embeds this folder's `index.html` from GitHub Pages (repository winchesterrtt-sudo/Roman_Britain_Map).

## What is on the map

From the original backing data of over 960 individual sites, the 125CE and Britannia filtered map shows the following:

- 698 settlements by type: 1 provincial capital (Londinium), 29 tribal capitals, 17 cities, 358 towns,
  131 villages, 19 mansiones, 140 forts and 3 legionary fortresses (Isca, Deva, Eburacum).
- Hadrian's Wall and its milecastles.
- Roman roads, with the major trunk routes numbered after Margary.
- Tribal territories and the peoples beyond the frontier.
- Province and Empire boundaries in AD 125.
- Sea routes (ORBIS) and the bases of the Classis Britannica, the British fleet (Gesoriacum, Dubris,
  Portus Lemanis).
- Latin names for rivers and seas, on shaded relief and bathymetry.
- Extent: the Isles of Scilly and the Channel coast of Gaul north to the Forth–Clyde line.
- Projection: Lambert conformal conic, standard parallels 50°N and 56°N.

Due to space limitations we have only added settlement names where we have a reasonable certainty it was the correct name in antiquity.

## Files

| File | What it is |
|---|---|
| `index.html` | The viewer page (OpenSeadragon 4.1.1, loaded from jsDelivr). Add `?embed=1` to the address for the Squarespace iframe: this hides the title bar, and plain scrolling then scrolls the page (Ctrl/⌘ + scroll zooms). |
| `tiles/map.dzi`, `tiles/map_files/` | Deep Zoom tiles (WebP, 512 px, levels 0–13) of the map at 300 dpi (4961 × 7016 px), 201 tiles, about 5 MB. |
| `tiles/info.json` | Size and tile settings written by the tiling script. |
| `roman-britannia-map-ad-125.jpg` | Preview image for the Squarespace page (a crop around Hadrian's Wall, not the whole map). |
| `Roman_Britannia_page_text.md` | SEO title and description, page heading, page text, embed code and alt text for Squarespace. |
| `README.md`, `readme.txt` | This description. |

## Rebuilding the tiles

From `C:\Users\vicke\Documents\Rome\EMEA_Roman_Basemaps`:

```
.venv\Scripts\python.exe scripts\web_tiles.py Britannia_125CE\Britannia_125CE.<date>.pdf Britannia_125CE\WebFiles
```

If the image size changes, update `MAP = { width, height }` in `index.html` from `tiles/info.json`.

## Sources and credits

- Coastline, rivers and inland water: Ancient World Mapping Center, University of North Carolina at
  Chapel Hill (github.com/AWMC/geodata), derived from the Barrington Atlas of the Greek and Roman World,
  with AWMC modifications to OpenStreetMap data © OpenStreetMap contributors, licensed under the Open
  Database License (ODbL) 1.0.
- Relief and bathymetry: GEBCO 2026 Grid, GEBCO Compilation Group.
- Roman roads for Britannia, and some settlement locations and identifications: Digital Britannia © Mike Haken 2026, Roman Roads Research Association
  (RRRA), CC BY-NC 4.0, https://roadsofromanbritain.org/digital-britannia/ (engineered roads layer and settlement table).
  The licence is non-commercial: Digital Britannia, or anything derived from it, must not be used in a
  website, app or print publication that charges a fee without Mike Haken's prior written consent.
  This map uses it, so the same limit applies to the map (for example, selling prints).
- Other roads: Itiner-e (de Soto, Pažout, Brughmans et al. 2025), CC BY 4.0, https://itiner-e.org;
  simplified and clipped to the map extent.
- Major route numbers: I.D. Margary, *Roman Roads in Britain*.
- Station names: Antonine Itinerary (ed. O. Cuntz, Itineraria Romana I, 1929).
- Settlement coordinates: Pleiades gazetteer (pleiades.stoa.org), CC BY 3.0, derived from the Barrington
  Atlas of the Greek and Roman World (Talbert, ed., 2000).
- Sea routes and sailing times: ORBIS, the Stanford Geospatial Network Model of the Roman World
  (Meeks, Scheidel, Weiland and Arcenas 2014), CC BY 3.0, https://purl.stanford.edu/mn425tz9757;
  route geometry from github.com/emeeks/orbis_v2 (Elijah Meeks, MIT licence). Models conditions
  around AD 200.
- Tribal territories: the author's reconstruction from settlements attested to each tribe and natural
  boundaries, using OS Open Rivers: contains OS data © Crown copyright and database right 2026, licensed
  under the Open Government Licence v3.0.
- Zoom viewer: OpenSeadragon (BSD licence).

Map © 2026 Mark Vickery.
