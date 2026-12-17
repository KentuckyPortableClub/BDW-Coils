# KY GIS Workbench (unlisted)

**URL once pushed:** https://kentuckyportableclub.github.io/BDW-Coils/tools/ky-maprep-gis.html
Deep link to a park: `…/ky-maprep-gis.html?ref=US-10172`

This page is a map workbench for the Kentucky POTA Mapping Rep. It works like a light version of ArcGIS Pro.
It is **unlisted**, not secret: nothing links to it and it carries `noindex`, but anyone who has the URL can open it.
Do not put secrets, private owner names or private drafts in it.

## Files (both go in `tools/`)
- `ky-maprep-gis.html`: the whole app (Leaflet 1.9.4 and Turf 7.1.0 load from CDN, so no build step)
- `ky-gis-layers.json`: the layer catalog (a copy of the handoff `layers.json`). Edit this file to add or remove layers.

## What it does
- **Layers:** switch on any of the KY live layers, the federal layers (PAD-US, NPS, FWS, USFS) and the KPC-curated GeoJSON. Each layer has an opacity slider and a status (loading / count / not answering).
- **Identify:** click the map to get attribute cards from every visible layer, with acres measured from each returned shape. Each card has buttons for Zoom, Edit as sketch, GeoJSON, KML and Pin vs this.
- **Measure / Area:** live miles, km and feet, or acres, square miles and hectares.
- **Sketch:** draw a proposed boundary with live acres and drag the corners to edit it. Export it as GeoJSON or KML, or copy the GeoJSON. You can start a sketch from any official polygon.
- **Pin check:** use a POTA pin, a dropped pin (PIN tool, or right-click / long-press) or a ref search. It reports inside or outside, plus distance to the edge, for every visible polygon within about 5 mi.
- **UPDATES** (top bar, with a red number when something changed) checks every layer: is it answering, how many shapes it has in Kentucky (with the change since the last check), and when it was last edited where the server reports that. It also shows the PAD-US version, the KPC GeoJSON file dates, and new or removed services on the KY state GIS server. **SHOW LAYERS → ADD TO MAP** tries a new layer for this visit, and **COPY CATALOG ENTRY** gives a ready-to-paste block for `ky-gis-layers.json`. A quiet check runs by itself when the last one is over 7 days old. Results are kept in each browser's own storage.
- **FIND NEW** (top bar) lists official public land in view that has **no POTA park on it yet**: state parks, WMAs, nature preserves, natural areas, state forests, Heritage Land tracts, wild-river corridors, Army Corps land and PAD-US (Fee only). A shape is dropped if any Kentucky POTA pin is inside it or within ¼ mi of its edge. The same land seen in two layers is merged ("Also in"). Lake WMAs stored as one huge shape are cut to the part in view. Filters cover closed, private, under 5 ac, city & county land, and, if ticked, names that match an existing POTA park (matches are shown with a warning by default). Private owner names are never shown, including in joint ownership text. Each lead has ZOOM, PIN + CHECK (switches on the lead's source layer and runs the pin check), GEOJSON and KML, and EXPORT ALL saves the list. Works at zoom 9+ (about one or two counties).
- **? HELP** opens a how-to page covering quick start, every tool, phone tips and caveats. `…/ky-maprep-gis.html#help` opens it directly, and first-time visitors get a hint to tap it.
- A credits strip lists the sources for the layers that are on. The About panel has the PAD-US note, the rules and the full source list.

## Rules built in
- The Grant County, **New Mexico** parcel service and Experience Builder `08912973707d446eb0e87212ffce1ee4` are blocked in code, even if someone adds them to the JSON.
- `ky-kpc-drawn.geojson` (OSM-traced) is drawn dashed and labeled "UNOFFICIAL · NOT EVIDENCE".
- On parcel layers (the catalog group, or any service/layer whose name says PVA or parcel, including ones added from UPDATES), owner name, address, city, state, zip, account and deed fields are dropped before display, and never used as a heading or file name.
- OSM is used for basemap tiles only.

## Acceptance tests (run 2026-11-06 in a browser at the kentuckyportableclub.github.io origin)
| Test | Result |
|---|---|
| Blackford Oaks WMA identify (KDFWR live) | ✅ `Blackford Oaks WMA`, measured 564.83 ac |
| Salato US-10172 on PAD-US | ✅ PAD `GIS_Acres` 250, measured 250.08 ac (the neighbouring KDFWR Game Farm polygon also shows) |
| Pin vs boundary | ✅ Carr Creek SP pin is INSIDE (222 ft to edge); a pin 3 mi north is OUTSIDE (1.32 mi) |
| Export | ✅ `.geojson` and `.kml` generated with name, acres and source (not yet opened in Google Earth) |
| Banned layer | ✅ not in the layer list |
| Credits | ✅ the strip updates per layer (KDFWR, USGS PAD-US, …) |
| CORS / services | ✅ KY GIS query + export, PAD-US query + export, NPS (11 in KY box), FWS (47), USFS EDW, api.pota.app (193 parks), KPC-Links GeoJSON |
| Updates checker (network) | ✅ count queries answer for KY, PAD-US, NPS and USFS (all in about 1 s). The KY service list (170 services) and sub-layer lists load, and Last-Modified is readable on the KPC files |
| Updates panel: first check baseline, second check diffs (CHANGED / NEW / GONE), badge survives quiet checks until opened | ✅ review 2026-11-06 |
| UPDATES → SHOW LAYERS → ADD TO MAP (point + polygon KY layers), COPY CATALOG ENTRY | ✅ review 2026-11-06 |
| Parcel privacy: no owner name/address in cards, pin-check headings or file names | ✅ review 2026-11-06 |
| HELP page, jump links, `#help` | ✅ review 2026-11-06 |
| Phone 375×812 layout | ✅ review 2026-11-06 |
| FIND NEW: Lexington–Louisville view at zoom 10 | ✅ 2.6 s, 364 leads after default filters, 27 nearby POTA parks treated as covered; name matches caught (Taylorsville Lake WMA → US-1271, Blue Licks → US-1274, KY River Palisades → US-3820); private owners withheld; EXPORT ALL wrote 364 features; PIN + CHECK on Raven Run → INSIDE 749 ac |
| FIND NEW review (Fable) | ✅ owner scrub verified on all 2,058 KY PAD-US rows; matcher audited on 2,161 names; CPU ≤ 75 ms at zoom 9. Page not re-rendered after the fix |
| Hidden | ⬜ check after the push: must not be linked from `index.html` |

## Dec 17 2026 update

- **KPC POTA parks (Kentucky key)** group: *POTA park outlines* (all 195 KY parks, incl. Crow Creek US-13674 and Muddygut US-13675, from KPC-Links `data/outlines/US-KY.geojson.gz` + `.p2` + `.p3`) and *POTA trail & river bands* (`data/bands/US-KY.bands.geojson.gz`), build 2026-12-15-100029. `.geojson.gz` files are unpacked in the browser with `DecompressionStream('gzip')`; a catalog entry's `parts` list is joined into one layer.
- Removed the Oct 10 `ky-overlaps.geojson` layer (Brandon: this GIS tool doesn't need overlaps).
- PAD-US moved: the old `PAD-US/PAD_US/MapServer` returns 404; the catalog now uses `PAD-US/PAD_US_4_1/MapServer/0` (same fields).
- 30 more live Kentucky state-server layers: restricted hunting areas, elk public hunting areas / regulated areas / hunting units, every Recreational Trails sublayer (Pine Mountain Trail, Little Shepherd, local, rails-to-trails, KDFWR horse and Blue Water trails, federal ATV / motorcycle / bicycle / horse / hiking), Frontier Trails, multi-use paths, USGS trails, USFS MVUM trails, boat ramps, small-boat access, horse trailheads, wildlife viewing, elk access points, state park points / trailheads / campgrounds, NHD waterbodies, state boundary and scenic byways.
- Every live URL in `ky-gis-layers.json` answered `?f=pjson` on Dec 17 2026.
