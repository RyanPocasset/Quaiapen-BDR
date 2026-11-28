# Quaiapen BDR Habitat Map

Interactive habitat map for the Quaiapen BDR property, South Kingstown, Rhode Island (Plat 5 Lot 1; RIGIS parcel SK 5:1, 41.3 ac). It supports the baseline documentation report (BDR) for a RI Forest Legacy Program conservation easement and combines 2022 USGS 3DEP lidar, RIGIS leaf-off imagery (March 2026) and a 17 November 2026 site visit by the Pocasset Pokanoket Land Trust.

Static site, no build step. Leaflet 1.9.4 loads from cdnjs; everything else is in this folder.

## Publish with GitHub Pages

1. Create a repository (for example `QuaiapenBDR`) and copy the contents of this folder to the repository root, so `index.html` and `.nojekyll` sit at the top level.
2. In the repository: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
3. After the first build (a minute or two) the map is at `https://<user>.github.io/<repository>/`.
4. To put it in an ArcGIS StoryMap, add an **Embed** block and paste that URL.

**Visibility.** A Pages site is public to anyone with the URL, even when the repository is private. Only GitHub Enterprise Cloud can publish a Pages site privately (visible to people with read access to the repository). Check with the landowner and DEM before turning Pages on. The page carries `<meta name="robots" content="noindex">` to keep it out of search engines; delete that line in `index.html` if you want it indexed.

## Settings

- **Photo stations.** Near the top of the script in `index.html`: `const CONFIG = { showPhotoStations: true };`. Set it to `false` to drop the photo-station layer, its checkbox and its GeoJSON link. That only hides them: the photo records still ship in `data.json`, `data/photo_stations.geojson` and `thumbs/`. To remove them entirely, also run

  ```
  python3 -c "import json; d=json.load(open('data.json')); d['photos']=[]; json.dump(d, open('data.json','w'), separators=(',',':'))"
  ```

  delete `data/photo_stations.geojson`, and delete every file in `thumbs/` except `5060.jpg`, `5080.jpg`, `5102.jpg`, `5115.jpg`, `5124.jpg` and `5128.jpg` (the feature popups use those).

## Contents

| Path | What it is |
|---|---|
| `index.html` | The map page |
| `data.json` | Map geometry for the page, in metres offset from a UTM origin (`origin` = NAD83 / UTM zone 19N easting, northing of the grid's lower-left corner) |
| `img/` | Base and overlay rasters on the same 720 × 920 m grid: `leafoff_2026.jpg` (0.5 m), `terrain.jpg`, `hydro.png`, `canopy_type.png`, `understory.png`, `chm.png`, `bdi.png` (1 m). Each has a world file (`.jgw`/`.pgw`), a `.prj` and an `.aux.xml` in NAD83 / UTM zone 19N (EPSG:26919), so it opens georeferenced in QGIS or ArcGIS |
| `data/parcel.geojson` | RIGIS tax parcel SK 5:1 |
| `data/hydrology_classes.geojson` | Peat swamp, swamp margin, mesic upland and dry outwash upland inside the parcel, with acres |
| `data/tall_conifers.geojson` | Lidar conifer crowns 28 m or taller inside the parcel, with height |
| `data/features.geojson` | Tall American holly, animal sign (bear marking trees, bobcat scrape, coyote scat), cow bone, dumped debris |
| `data/nwi_wetlands.geojson` | NWI 2014 wetland polygons around the parcel |
| `data/photo_stations.geojson` | Photo positions with caption, time and position uncertainty |
| `thumbs/`, `bear/` | Photo thumbnails and annotated bear-mark photos used in popups |

GeoJSON is WGS84 (EPSG:4326).

## Withheld from this public build

- One sensitive-species record: its location and photos.
- Photos with people in them.
- Cultural-resource information, which is held under PPLT and Tribal governance.

## Status and easement notes

- RIWAP 2015 status: the 2015 RI SGCN list. RIWAP 2025 status: DEM's RIWAP database, read 18 Nov 2026 (the 2025 plan was approved by USFWS on 24 June 2026).
- The easement summary on the page follows DEM's 2024 Forest Legacy deed template. The recorded deed and the approved Forest Stewardship Plan govern.

## Methods in brief

- **Hydrology classes**: RIGIS soils drainage class and NWI 2014 decide wet versus upland; lidar depth to water adds swamp-margin cells only within 25 m of mapped wetland.
- **Conifer vs deciduous**: crowns segmented from the lidar canopy height model and classed by colour in the March 2026 leaf-off imagery.
- **Understory density**: share of low lidar returns stopped by vegetation 0.5–3 m tall.
- **Basal density index**: lidar returns in the trunk zone; an uncalibrated relative index, not basal area.
- **Photo positions**: phone GPS where the fix was good (±25 m or better), otherwise interpolated in time between good fixes; uncertainty is in each record.

## Sources

- Lidar: USGS 3DEP, RI Statewide 2022 (QL1) — https://s3-us-west-2.amazonaws.com/usgs-lidar-public/RI_Statewide_1_D22/ept.json
- Imagery: RIGIS leaf-off 3-inch RGB (March 2026) and 6-inch CIR (April 2020)
- RIGIS: tax parcels, NWI 2014, soils (SSURGO), land cover/land use 2020, E-911 roads, stone walls
- RIWAP 2015 SGCN list — https://dem.ri.gov/programs/bnatres/fishwild/swap/sgcncomm.pdf
- RIWAP database — https://dem.ri.gov/riwap-database
- RI Forest Legacy deed template — https://dem.ri.gov/sites/g/files/xkgbur861/files/2024-06/forest-legacy-deed-to-conservation-easement.pdf
- RINHS natural communities list — https://rinhs.org/wp-content/uploads/2023/05/RI-Nat-Comms-MASTER.xlsx

Map: Pocasset Pokanoket Land Trust, 2026. Built with Leaflet (BSD-2-Clause).
