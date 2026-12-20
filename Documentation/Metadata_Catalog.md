# Metadata Catalog

**Project Title:** Healthcare Access Analysis for Mumbai Wards, with Data Validation  
**Spatial Domain:** Brihanmumbai Municipal Corporation (BMC), Mumbai, Maharashtra, India  
**Primary Projected CRS:** WGS 84 / UTM Zone 43N (`EPSG:32643`)  
**Raster CRS:** WGS 84 Geographic (`EPSG:4326`)

> **Provenance note:** Exact source URLs, Overpass query timestamps, and download dates are not embedded in the project files (`gpkg_metadata` XML templates in QGIS are blank). File modification timestamps (`2026-12-19` to `2026-12-20`) reflect local processing time rather than confirmed upstream publication/acquisition dates.

---

## 1. Raw & Clipped Source Datasets

| Dataset Name | File Path | Source | Format | Geometry / Type | CRS | Features / Dimensions | Spatial Extent | Resolution | Acquisition Date | Processing Status | License | Known Limitations |
|---|---|---|---|---|---|---:|---|---|---|---|---|---|
| BMC Administrative Wards (Raw) | `Raw_Data\BMC_admin_wards.geojson` | Publicly available GitHub repository (exact URL not recorded in project files) | GeoJSON | MultiPolygon | `EPSG:4326` | 24 | `[72.7763, 18.8940, 72.9797, 19.2702]` | N/A | Not recorded (file saved 2026-12-19 17:14) | Raw source | Verify upstream GitHub repo license (not embedded) | Authoritative currency vs. current BMC GIS wards not independently verified |
| WorldPop India 2020 Population (Full) | `Raw_Data\ind_ppp_2020_UNadj_constrained.tif` | WorldPop — India 2020 constrained, UN-adjusted (`ppp`) | GeoTIFF (`Float32`, NoData `-99999.0`) | Raster (1 band) | `EPSG:4326` | 35,075 × 34,497 px | `[68.1854, 6.7538, 97.4146, 35.5013]` | `0.00083333°` (~100 m / 3 arc-sec) | Not recorded (dataset year: 2020; file saved 2026-12-19 17:48) | Raw source | CC BY 4.0 (WorldPop standard; confirm download page) | Modelled top-down/constrained estimate, not direct census enumeration; 2020 baseline may differ from current population |
| WorldPop Mumbai 2020 Population (Clipped) | `Raw_Data\Mumbai_2020_population.tif` | Derived by clipping `ind_ppp_2020_UNadj_constrained.tif` | GeoTIFF (`Float32`, NoData `-99999.0`) | Raster (1 band) | `EPSG:4326` | 245 × 452 px (46,449 valid px; 41.94%) | `[72.7762, 18.8938, 72.9804, 19.2704]` | `0.00083333°` (~100 m / 3 arc-sec) | Derived 2026-12-19 17:56 | Clipped derivative (stored in `Raw_Data\`) | CC BY 4.0 (inherited from WorldPop) | Bounding-box clip sums to 14,405,920.0 (includes 1,022,614 outside BMC wards); ward-clipped zonal sum is 13,383,305.96 |
| Mumbai Raster Stats Sidecar | `Raw_Data\Mumbai_2020_population.tif.aux.xml` | GDAL / QGIS PAM statistics | XML | Metadata sidecar | N/A | Band 1 summary | N/A | N/A | 2026-12-20 02:52 | Supporting metadata | Derived | Reflects all 46,449 valid pixels in clipped bbox (min 4.76, max 549.11, mean 310.14, std 117.76) |

---

## 2. Core Processed Vector Datasets (`Processed_Data\`)

### 2.1 Administrative Boundaries & Study Area

| Dataset Name | File Path | Source | Format | Geometry | CRS | Features | Spatial Extent (`EPSG:32643`, m) | Processing Status | License | Known Limitations |
|---|---|---|---|---|---|---:|---|---|---|---|
| Reprojected BMC Wards | `Processed_Data\Mumbai_Ward_UTM43.gpkg` | `BMC_admin_wards.geojson` | GeoPackage | MultiPolygon | `EPSG:32643` | 24 | `[266229, 2090522, 287548, 2132117]` | Processed & validated | Inherited from BMC GeoJSON | 1 negligible overlap (`4.7963e-8 m²`, H/E–K/E) and 3 interior holes (`0.0335 m²` via union; see QA report) |
| Mumbai Boundary (Dissolved) | `Processed_Data\Mumbai_Boundary.gpkg` | Dissolve of `Mumbai_Ward_UTM43.gpkg` | GeoPackage | MultiPolygon | `EPSG:32643` | 1 | `[266229, 2090522, 287548, 2132117]` | Processed (458.28 km²) | Inherited | Inherits boundary artifacts of source wards |
| Mumbai 2 km Study Buffer | `Processed_Data\Mumbai_2km_Buffer.gpkg` | 2,000 m buffer of `Mumbai_Boundary.gpkg` | GeoPackage | MultiPolygon | `EPSG:32643` | 1 | `[264230, 2088523, 289547, 2134117]` | Processed (731.94 km²) | Inherited | Planar Euclidean buffer; includes water/adjacent jurisdictions |

### 2.2 QuickOSM Healthcare Inputs & Conversions

All 12 layers derive from OpenStreetMap via QuickOSM (exact Overpass query bounds and timestamp not stored in project files; license: **ODbL 1.0**, `© OpenStreetMap contributors`).

| Dataset Name | File Path | Format | Geometry | CRS | Features | Fields | Processing Status | Known Limitations |
|---|---|---|---|---|---:|---:|---|---|
| `amenity=clinic` Points | `Processed_Data\ac_point.gpkg` | GeoPackage | Point | `EPSG:32643` | 628 | 75 | Reprojected OSM extract | Unverified crowdsourced data; includes 3 unresolved child/untagged nodes |
| `amenity=clinic` Polygons | `Processed_Data\ac_polygon.gpkg` | GeoPackage | MultiPolygon | `EPSG:32643` | 10 | 24 | Reprojected OSM extract | Converted to points in `ac_converted.gpkg` |
| `amenity=clinic` Converted | `Processed_Data\ac_converted.gpkg` | GeoPackage | Point | `EPSG:32643` | 10 | 24 | Point on Surface | Campus footprint collapsed to single point |
| `amenity=hospital` Points | `Processed_Data\ah_point.gpkg` | GeoPackage | Point | `EPSG:32643` | 1,355 | 80 | Reprojected OSM extract | Unverified; includes 16 gate nodes + untagged nodes (21 unresolved in Mumbai) |
| `amenity=hospital` Polygons | `Processed_Data\ah_polygon.gpkg` | GeoPackage | MultiPolygon | `EPSG:32643` | 185 | 64 | Reprojected OSM extract | Converted to points in `ah_converted.gpkg` |
| `amenity=hospital` Converted | `Processed_Data\ah_converted.gpkg` | GeoPackage | Point | `EPSG:32643` | 185 | 64 | Point on Surface | Large hospital campuses represented by 1 point |
| `healthcare=clinic` Points | `Processed_Data\hc_point.gpkg` | GeoPackage | Point | `EPSG:32643` | 273 | 73 | Reprojected OSM extract | Overlaps heavily with `ac_point` |
| `healthcare=clinic` Polygons | `Processed_Data\hc_polygon.gpkg` | GeoPackage | MultiPolygon | `EPSG:32643` | 9 | 24 | Reprojected OSM extract | Overlaps heavily with `ac_polygon` |
| `healthcare=clinic` Converted | `Processed_Data\hc_converted.gpkg` | GeoPackage | Point | `EPSG:32643` | 9 | 24 | Point on Surface | Campus footprint collapsed to single point |
| `healthcare=hospital` Points | `Processed_Data\hh_point.gpkg` | GeoPackage | Point | `EPSG:32643` | 488 | 67 | Reprojected OSM extract | Overlaps heavily with `ah_point` |
| `healthcare=hospital` Polygons | `Processed_Data\hh_polygon.gpkg` | GeoPackage | MultiPolygon | `EPSG:32643` | 153 | 67 | Reprojected OSM extract | Overlaps heavily with `ah_polygon` |
| `healthcare=hospital` Converted | `Processed_Data\hh_converted.gpkg` | GeoPackage | Point | `EPSG:32643` | 153 | 67 | Point on Surface | Large hospital campuses represented by 1 point |

### 2.3 Cleaned, Classified & Audit Healthcare Point Datasets

| Dataset Name | File Path | Geometry | CRS | Features | Fields | Processing Status | License | Known Limitations |
|---|---|---|---|---|---:|---|---|---|
| Merged OSM Healthcare | `Processed_Data\Mumbai_Layer_Merged.gpkg` | Point | `EPSG:32643` | 3,101 | 131 | Merged 8 point layers (2,744 nodes, 356 ways, 1 relation) | ODbL 1.0 | Contains 897 duplicate `full_id` rows |
| Unique OSM Healthcare | `Processed_Data\Healthcare_Unique_OSM.gpkg` | Point | `EPSG:32643` | 2,204 | 132 | Deduplicated on `full_id`; adds `facility_type` | ODbL 1.0 | Contains 3 veterinary facilities, 4 `Review`, 23 `Unclassified`, 85 unnamed |
| Human Healthcare Candidates | `Processed_Data\healthcare_human.gpkg` | Point | `EPSG:32643` | 2,201 | 136 | 3 veterinary excluded; 2 `Review` reclassified to `Hospital`; `dup_status` added | ODbL 1.0 | Contains 21 flagged `Probable Duplicate` records |
| Duplicate Audit (50 m) | `Processed_Data\Healthcare_Duplicate_Audit.gpkg` | Point | `EPSG:32643` | 26 | 4 | Final 50 m / normalized-name review pairs (0.296–25.205 m) | ODbL 1.0 | 21 pairs excluded (≤ 6.739 m); 5 retained (10.314–25.205 m) |
| Cleaned Healthcare Candidates | `Processed_Data\Healthcare_Cleaned.gpkg` | Point | `EPSG:32643` | 2,180 | 136 | Spatial duplicates excluded (2,201 − 21 = 2,180) | ODbL 1.0 | Includes areas outside Mumbai; 85 unnamed; 3 OSM mis-tagged cosmetics nodes |
| Mumbai Healthcare Inside | `Processed_Data\Mumbai_Healthcare_Inside.gpkg` | Point | `EPSG:32643` | 1,401 | 136 | Clipped to `Mumbai_Boundary.gpkg` (1,280 nodes, 121 ways) | ODbL 1.0 | 53 unnamed; 24 unresolved; 3 `Cruelty Free Cosmetics` mis-tagged records |
| Mumbai Accessibility Study Points | `Processed_Data\Mumbai_Healthcare_access.gpkg` | Point | `EPSG:32643` | 1,504 | 136 | Clipped to `Mumbai_2km_Buffer.gpkg` (103 outside Mumbai) | ODbL 1.0 | Includes 24 unresolved records (all inside derived buffers) |
| Mumbai Hospitals | `Processed_Data\Mumbai_Hospital.gpkg` | Point | `EPSG:32643` | 920 | 136 | Filtered `facility_type = 'Hospital'` | ODbL 1.0 | Includes 2 mis-tagged `cruelty free cosmetics` nodes; 30 unnamed |
| Mumbai Clinics | `Processed_Data\Mumbai_Clinic.gpkg` | Point | `EPSG:32643` | 457 | 136 | Filtered `facility_type = 'Clinic'` | ODbL 1.0 | Includes 1 mis-tagged `Cruelty Free Cosmetics` node; 17 unnamed |
| Mumbai Classified (Misnamed) | `Processed_Data\Mumbai_Unclassified.gpkg` | Point | `EPSG:32643` | 1,377 | 136 | Contains all 920 Hospitals + 457 Clinics | ODbL 1.0 | File name misleadingly suggests unclassified records |
| Mumbai Unresolved | `Processed_Data\Mumbai_Unresolved.gpkg` | Point | `EPSG:32643` | 24 | 136 | 22 `Unclassified` (16 gates + 6 blank) + 2 `Review` | ODbL 1.0 | Kept for transparency; included in accessibility buffers |

### 2.4 Diagnostic & Intermediate Duplicate-Detection Layers

| File Path | Geometry | Features | Status / Role |
|---|---|---:|---|
| `Processed_Data\Healthcare_50M_Buffer.gpkg` | MultiPolygon | 1 | Intermediate 50 m buffer (superseded by spatial index check) |
| `Processed_Data\Healthcare_Spatial_Duplicates.gpkg` | Point | 2,201 | Nearest-neighbor attribute join audit (`near_full_id`, `near_facility_name`, etc.) |
| `Processed_Data\Healtcare_Distance_Matrix.gpkg` | MultiPoint | 22,012 | Pairwise distance matrix (typo in filename) |
| `Processed_Data\Healthcare_proximity_candidate.gpkg` | MultiPoint | 21,583 | Filtered distance matrix output |
| `Processed_Data\Healthcare_50M_Verified.gpkg` | MultiPoint | 21,154 | Intermediate proximity verification layer |
| `Processed_Data\Healthcare_verified_duplicate.gpkg` | MultiPoint | 20 | Bidirectional same-name pairs (51.86–777.04 m) |
| `Processed_Data\Healthcare_Duplicate_Pairs.gpkg` | MultiPoint | 10 | Deduplicated pairs (51.86–777.04 m) |
| `Processed_Data\Healthcare_nearby.gpkg` | Point | 0 | Empty intermediate layer |
| `Processed_Data\Healthcare_Pair_A.gpkg` | MultiPoint | 0 | Empty intermediate layer |
| `Processed_Data\Healthcare_Pair_AB.gpkg` | MultiPoint | 0 | Empty intermediate layer |
| `Processed_Data\Healthcare_Final_Duplicate_Candidate.gpkg` | MultiPoint | 0 | Empty intermediate layer |
| `Processed_Data\Mumbai_Unclassified_Verified.gpkg` | Point | 0 | Empty intermediate layer |

### 2.5 Buffers, Intersections, Ward Tables & Final Deliverable

| Dataset Name | File Path | Geometry | CRS | Features | Fields | Area / Key Notes |
|---|---|---|---|---|---:|---|
| 500 m Dissolved Buffer | `Processed_Data\Healthcare_Buffer_500M.gpkg` | MultiPolygon | `EPSG:32643` | 1 | 136 | 246.36 km²; built from 1,504 access points (includes 24 unresolved) |
| 1 km Dissolved Buffer | `Processed_Data\Healthcare_Buffer_1km.gpkg` | MultiPolygon | `EPSG:32643` | 1 | 136 | 381.23 km²; built from 1,504 access points |
| 2 km Dissolved Buffer | `Processed_Data\Healthcare_Buffer_2k.gpkg` | MultiPolygon | `EPSG:32643` | 1 | 136 | 563.66 km²; built from 1,504 access points |
| Ward Coverage 500 m | `Processed_Data\Ward_Coverage_500m.gpkg` | MultiPolygon | `EPSG:32643` | 24 | 140 | Ward × 500 m buffer intersection (carries `buf_*` schema) |
| Ward Coverage 1 km | `Processed_Data\Ward_Coverage_1km.gpkg` | MultiPolygon | `EPSG:32643` | 24 | 140 | Ward × 1 km buffer intersection |
| Ward Coverage 2 km | `Processed_Data\Ward_Coverage_2km.gpkg` | MultiPolygon | `EPSG:32643` | 24 | 140 | Ward × 2 km buffer intersection |
| Ward Pop Coverage 500 m | `Processed_Data\Ward_pop_Coverage_500.gpkg` | MultiPolygon | `EPSG:32643` | 24 | 141 | Adds `p500_sum` (exact match to final GPKG) |
| Ward Pop Coverage 1 km | `Processed_Data\Ward_pop_Coverage_1km.gpkg` | MultiPolygon | `EPSG:32643` | 24 | 141 | Adds `p1000_sum` (exact match to final GPKG) |
| Ward Pop Coverage 2 km | `Processed_Data\Ward_pop_Coverage_2km.gpkg` | MultiPolygon | `EPSG:32643` | 24 | 141 | Adds `p2000_sum` (exact match to final GPKG) |
| Failed Manual Joins (×3) | `Processed_Data\Ward_Analysis_{500M,1km,2km}.gpkg` | MultiPolygon | `EPSG:32643` | 0 each | 14 | Empty artifacts from failed manual table joins |
| Ward Facility Count | `Processed_Data\Mumbai_Ward_Healthcare.gpkg` | MultiPolygon | `EPSG:32643` | 24 | 3 | `gid`, `name`, `total_fac` |
| Ward Hospital Count | `Processed_Data\Mumbai_Ward_Hospital.gpkg` | MultiPolygon | `EPSG:32643` | 24 | 4 | Adds `hosp_count` |
| Ward Facility Stats | `Processed_Data\Mumbai_Ward_Facility_Stats.gpkg` | MultiPolygon | `EPSG:32643` | 24 | 6 | Adds `clinic_count`, `other_count` |
| Ward Population & Indicators | `Processed_Data\Mumbai_Ward_Population.gpkg` | MultiPolygon | `EPSG:32643` | 24 | 14 | Adds `_sum`, `area_km2`, `pop_density`, `fac_10k`, `hosp_10k`, `clinic_10k`, `fac_density`, `access_rank` |
| **Final Analytical Dataset** | `Processed_Data\Mumbai_Final_Healthcare_Analysis.gpkg` | MultiPolygon | `EPSG:32643` | **24** | **17** | Joins `p500_sum`, `p1000_sum`, `p2000_sum`; 0 nulls; 0 formula discrepancies; `hosp_10k` stored as `String` |

---

## 3. Attribution & Licensing Summary

| Source | Required Attribution | License | Verification Status |
|---|---|---|---|
| OpenStreetMap | `© OpenStreetMap contributors` | ODbL 1.0 | Verified standard OSM license |
| WorldPop | `WorldPop (www.worldpop.org - School of Geography and Environmental Science, University of Southampton)` | CC BY 4.0 | Standard WorldPop 2020 license; confirm original download terms |
| BMC Administrative Wards | Credit upstream GitHub repository & BMC | Not recorded in project files | **Action required:** document exact GitHub repository URL and license before public redistribution |
