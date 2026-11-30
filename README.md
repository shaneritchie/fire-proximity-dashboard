# Fire Proximity Dashboard

**Live dashboard:** https://shaneritchie.github.io/fire-proximity-dashboard/

Shows wildfires from NIFC's WFIGS incident records and how close each one started to a chosen landowner's land (for example Sierra Pacific Industries). The year-end summary workbook can be built from it at any point in the year.

## What it does
- **Load fires**: pulls fires for any year (Jan 1 through a chosen date) where an agency (default USFS) is the point-of-origin landowner or the protecting agency. It uses the Year to Date service for the current year and the full-history service for past years.
- **Load owner layer** and pick owners: choose one owner, several, or **All owners**. Each selected owner gets its own colour on the map. `NEAR_DIST` is the distance to the nearest selected owner's land (`NEAR_OWNER` says which one), and the **By owner** table and sheet give each owner's counts and acres burned.
- **Perimeters** (on by default): loads NIFC fire perimeters, which you can toggle on the map, and reports acres burned on the target owner's land (and every other owner).
- **Open saved summary (.xlsx)**: views an existing year-end workbook without reloading fires.
- **Export year-end workbook (.xlsx)**: Summary, `LandownerCategory=<agency>`, `ProtectingAgency=<agency>` and `All Data` sheets, in the same layout as the annual SPI summary.

## Owner data is not in this repository
The timber-owner boundaries are internal and are **not** published here. Anyone with access loads them in the browser with **Load owner layer** (GeoJSON in WGS84 or a zipped shapefile with an owner-name field). The file is read only in that person's browser and is never uploaded. It is remembered in that browser until **Forget owner layer** is pressed.

## Method
- Distances are planar in California Albers (EPSG:3310) from the NIFC point of origin to the nearest owner polygon.
- Dates are UTC, as NIFC stores them.
- Checked against the 2026-11-05 SPI/USFS summary: the same 6 fires on SPI land and 120 within 1 mile; distances within 0.008 mi for fires inside 5 miles.

Fire data: [WFIGS Incident Locations Year to Date](https://services3.arcgis.com/T4QMspbfLg3qTGWY/arcgis/rest/services/WFIGS_Incident_Locations_YearToDate/FeatureServer/0) and [WFIGS Incident Locations](https://services3.arcgis.com/T4QMspbfLg3qTGWY/arcgis/rest/services/WFIGS_Incident_Locations/FeatureServer/0).
