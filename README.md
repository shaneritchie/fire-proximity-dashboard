# Fire Proximity & Land Impacts

**Live dashboard:** https://shaneritchie.github.io/fire-proximity-dashboard/

Shows wildfires from NIFC's WFIGS incident records and how close each one started to a chosen landowner's land (for example Sierra Pacific Industries). The year-end summary workbook can be built from it at any point in the year.

## Running it each year
Nothing is installed. The page runs from this repository on GitHub Pages and pulls fires, perimeters, the basemap and its code libraries live when it opens. The only file you supply is the landowner layer.

1. Open https://shaneritchie.github.io/fire-proximity-dashboard/.
2. Press **Load owner layer** and choose the landowner GeoJSON. The browser remembers it, so this is only needed on a new computer or browser, or when the file changes.
3. Set **Year** and **Through**, then press **Load fires**.
4. Pick owners with the **Owners** button (SPI only, several, or All owners).
5. Press **Export year-end workbook (.xlsx)**.

**In January:** set Year to the previous year. The page switches to NIFC's full-history services for past years automatically.

**When the landowner layer is updated:** export the new geodatabase to GeoJSON in WGS84 from ArcGIS Pro (or zip it as a shapefile), keeping an owner-name field such as `Timberland_Owner`, and load that file instead. Last year's file still loads, but distances then reflect last year's ownership.

### If it stops working
- **Fires or perimeters will not load:** NIFC may have renamed or retired a service. The service addresses are near the top of the script in `index.html` (`YTD`, `HIST`, `PYTD`, `PHIST`); update them to the new WFIGS services.
- **Link is dead:** the repository must stay public with Pages enabled (Settings → Pages → Deploy from branch `main`, folder `/root`).
- **Page or map blank on an agency computer:** the network may block GitHub Pages, the Esri basemap or the code-library sites (cdnjs, jsdelivr, unpkg). Try another network.

## What it does
- **Load fires**: pulls fires for any year (Jan 1 through a chosen date) where an agency (default USFS) is the point-of-origin landowner or the protecting agency. It uses the Year to Date service for the current year and the full-history service for past years.
- **Load owner layer** and pick owners: choose one owner, several, or **All owners**. Each selected owner gets its own colour on the map. `NEAR_DIST` is the distance to the nearest selected owner's land (`NEAR_OWNER` says which one), and the **Fire activity by landowner** table and the **Fire activity by landowner** sheet give each owner's counts and acres burned.
- **Perimeters** (on by default): loads NIFC fire perimeters, which you can toggle on the map, and reports acres burned on the target owner's land (and every other owner).
- **Land impacted**: fires and perimeter acres burned by land status (USFS, BLM, NPS, USFWS, BIA/Tribal, DOD, BOR, other federal, State, local, selected timber owners, other private) and by National Forest, using the BLM Surface Management Agency layer and Forest Service administrative forest boundaries. Downloaded with the fires the first time (about 15–30 seconds) and kept in the browser for 90 days.
- **Open saved summary (.xlsx)**: views an existing year-end workbook without reloading fires.
- **Export year-end workbook (.xlsx)**: Summary, `LandownerCategory=<agency>`, `ProtectingAgency=<agency>` and `All Data` sheets, in the same layout as the annual SPI summary.

## Owner data is not in this repository
The timber-owner boundaries are internal and are **not** published here. Anyone with access loads them in the browser with **Load owner layer** (GeoJSON in WGS84 or a zipped shapefile with an owner-name field). The file is read only in that person's browser and is never uploaded. It is remembered in that browser until **Forget owner layer** is pressed.

## Method
- Distances are planar in California Albers (EPSG:3310) from the NIFC point of origin to the nearest owner polygon.
- Dates are UTC, as NIFC stores them.
- Checked against the 2026-11-05 SPI/USFS summary: the same 6 fires on SPI land and 120 within 1 mile; distances within 0.008 mi for fires inside 5 miles.

Fire data: [WFIGS Incident Locations Year to Date](https://services3.arcgis.com/T4QMspbfLg3qTGWY/arcgis/rest/services/WFIGS_Incident_Locations_YearToDate/FeatureServer/0) and [WFIGS Incident Locations](https://services3.arcgis.com/T4QMspbfLg3qTGWY/arcgis/rest/services/WFIGS_Incident_Locations/FeatureServer/0).
