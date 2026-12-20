# Project File Inventory

**Project Title:** Healthcare Access Analysis for Mumbai Wards, with Data Validation  
**Root Directory:** `C:\Mumbai_Healthcare_Access`  
**Audit Date:** 2026-12-20  
**Inspection Mode:** Read-only recursive audit (no existing datasets, maps, or project files modified, moved, renamed, or deleted)

---

## 1. Directory Summary

| Directory / Root | File Count | Total Size (bytes) | Total Size (MB) | Role |
|---|---:|---:|---:|---|
| `Raw_Data\` | 4 | 490,256,919 | 467.55 | Source boundary GeoJSON, WorldPop India GeoTIFF, clipped Mumbai GeoTIFF and `.aux.xml` statistics sidecar |
| `Processed_Data\` | 55 | 35,909,632 | 34.25 | All intermediate, diagnostic, audit, accessibility, and final GeoPackage layers (`EPSG:32643`) |
| `Maps\` | 4 | 1,728,792 | 1.65 | Exported PDF print layouts (`Map_01` through `Map_04`) |
| `QA_Report\` | 8 | 23,818 | 0.02 | Generated read-only QA audit CSV/JSON evidence & index (`README.md`) |
| `QGIS_Report\` | 8 | 561,299 | 0.54 | Generated QGIS environment info, layer metadata CSV, schema CSV, index, & 4 × 300 dpi PNG map previews |
| Project root (`symbology-style.db`) | 1 | 888,832 | 0.85 | Default QGIS/PyQGIS symbology SQLite cache generated at `2026-12-20 12:23:07` during read-only PyQGIS inspection (not an analysis input or output) |
| **Total (pre-documentation)** | **64** | **528,784,175** | **504.29** | — |

> **Note on newly created files:** This documentation suite adds `README.md` in the project root and 9 Markdown files under `Documentation\`. None of the 63 original project files were altered.

---

## 2. Raw Data (`Raw_Data\`)

| File Path | Size (bytes) | Modified | Format | Feature / Grid Info | Role |
|---|---:|---|---|---|---|
| `Raw_Data\BMC_admin_wards.geojson` | 994,699 | 2026-12-19 17:14:17 | GeoJSON | 24 MultiPolygons, `EPSG:4326` | Raw BMC administrative ward boundaries |
| `Raw_Data\ind_ppp_2020_UNadj_constrained.tif` | 488,818,147 | 2026-12-19 17:48:06 | GeoTIFF (Float32) | 35,075 × 34,497 px, `EPSG:4326` | WorldPop 2020 India constrained UN-adjusted population counts |
| `Raw_Data\Mumbai_2020_population.tif` | 443,688 | 2026-12-19 17:56:50 | GeoTIFF (Float32) | 245 × 452 px, `EPSG:4326` | Clipped Mumbai extent population raster (processed product stored in `Raw_Data\`) |
| `Raw_Data\Mumbai_2020_population.tif.aux.xml` | 385 | 2026-12-20 02:52:01 | XML (PAM) | Band 1 summary statistics | GDAL auxiliary raster statistics sidecar |

---

## 3. Processed Data (`Processed_Data\`) — 55 GeoPackages

All 55 GeoPackage files use **WGS 84 / UTM Zone 43N (`EPSG:32643`)** and have **0 invalid geometries**.

### 3.1 Ward Boundaries & Administrative Extents

| File Path | Size (bytes) | Modified | Geometry | Features | Role |
|---|---:|---|---|---:|---|
| `Processed_Data\Mumbai_Ward_UTM43.gpkg` | 483,328 | 2026-12-19 18:23:00 | MultiPolygon | 24 | Reprojected BMC ward boundaries |
| `Processed_Data\Mumbai_Boundary.gpkg` | 196,608 | 2026-12-19 23:53:51 | MultiPolygon | 1 | Dissolved Mumbai administrative extent (458.28 km²) |
| `Processed_Data\Mumbai_2km_Buffer.gpkg` | 118,784 | 2026-12-19 23:57:39 | MultiPolygon | 1 | Dissolved 2 km external study buffer (731.94 km²) |

### 3.2 Reprojected QuickOSM Extracts & Polygon-to-Point Conversions

| File Path | Size (bytes) | Modified | Geometry | Features | Role |
|---|---:|---|---|---:|---|
| `Processed_Data\ac_point.gpkg` | 307,200 | 2026-12-19 18:30:36 | Point | 628 | `amenity=clinic` points (QuickOSM) |
| `Processed_Data\ac_polygon.gpkg` | 98,304 | 2026-12-19 18:31:59 | MultiPolygon | 10 | `amenity=clinic` polygons |
| `Processed_Data\ac_converted.gpkg` | 98,304 | 2026-12-19 19:49:00 | Point | 10 | Point-on-Surface conversion of `ac_polygon` |
| `Processed_Data\ah_point.gpkg` | 544,768 | 2026-12-19 18:36:02 | Point | 1,355 | `amenity=hospital` points (QuickOSM) |
| `Processed_Data\ah_polygon.gpkg` | 188,416 | 2026-12-19 18:46:48 | MultiPolygon | 185 | `amenity=hospital` polygons |
| `Processed_Data\ah_converted.gpkg` | 155,648 | 2026-12-19 19:49:01 | Point | 185 | Point-on-Surface conversion of `ah_polygon` |
| `Processed_Data\hc_point.gpkg` | 192,512 | 2026-12-19 18:37:24 | Point | 273 | `healthcare=clinic` points (QuickOSM) |
| `Processed_Data\hc_polygon.gpkg` | 98,304 | 2026-12-19 18:38:13 | MultiPolygon | 9 | `healthcare=clinic` polygons |
| `Processed_Data\hc_converted.gpkg` | 98,304 | 2026-12-19 19:49:00 | Point | 9 | Point-on-Surface conversion of `hc_polygon` |
| `Processed_Data\hh_point.gpkg` | 262,144 | 2026-12-19 18:41:04 | Point | 488 | `healthcare=hospital` points (QuickOSM) |
| `Processed_Data\hh_polygon.gpkg` | 176,128 | 2026-12-19 18:42:05 | MultiPolygon | 153 | `healthcare=hospital` polygons |
| `Processed_Data\hh_converted.gpkg` | 147,456 | 2026-12-19 19:49:00 | Point | 153 | Point-on-Surface conversion of `hh_polygon` |

### 3.3 Merging, Deduplication, Cleaning & Spatial QA Evidence

| File Path | Size (bytes) | Modified | Geometry | Features | Role |
|---|---:|---|---|---:|---|
| `Processed_Data\Mumbai_Layer_Merged.gpkg` | 1,515,520 | 2026-12-19 20:01:57 | Point | 3,101 | Merged healthcare points (8 input layers) |
| `Processed_Data\Healthcare_Unique_OSM.gpkg` | 1,208,320 | 2026-12-19 21:05:02 | Point | 2,204 | After `full_id` deduplication (897 removed) |
| `Processed_Data\healthcare_human.gpkg` | 1,368,064 | 2026-12-20 02:52:01 | Point | 2,201 | Veterinary records excluded (3); `dup_status` flagged |
| `Processed_Data\Healthcare_50M_Buffer.gpkg` | 2,420,736 | 2026-12-19 22:19:29 | MultiPolygon | 1 | Intermediate 50 m buffer (QA/dedup testing) |
| `Processed_Data\Healthcare_nearby.gpkg` | 102,400 | 2026-12-19 22:22:52 | Point | 0 | **Empty** intermediate dedup layer |
| `Processed_Data\Healthcare_Spatial_Duplicates.gpkg` | 1,441,792 | 2026-12-19 22:25:14 | Point | 2,201 | Nearest-neighbor spatial duplicate attributes joined |
| `Processed_Data\Healtcare_Distance_Matrix.gpkg` | 4,321,280 | 2026-12-19 22:31:32 | MultiPoint | 22,012 | Pairwise distance matrix (note filename typo: `Healtcare`) |
| `Processed_Data\Healthcare_proximity_candidate.gpkg` | 4,259,840 | 2026-12-19 22:32:45 | MultiPoint | 21,583 | Filtered distance matrix candidates |
| `Processed_Data\Healthcare_Pair_A.gpkg` | 98,304 | 2026-12-19 22:56:57 | MultiPoint | 0 | **Empty** intermediate pair-filtering layer |
| `Processed_Data\Healthcare_Pair_AB.gpkg` | 98,304 | 2026-12-19 22:58:20 | MultiPoint | 0 | **Empty** intermediate pair-filtering layer |
| `Processed_Data\Healthcare_Final_Duplicate_Candidate.gpkg` | 102,400 | 2026-12-19 23:01:41 | MultiPoint | 0 | **Empty** intermediate pair-filtering layer |
| `Processed_Data\Healthcare_50M_Verified.gpkg` | 4,165,632 | 2026-12-19 23:13:59 | MultiPoint | 21,154 | Intermediate 50 m distance verification output |
| `Processed_Data\Healthcare_verified_duplicate.gpkg` | 98,304 | 2026-12-19 23:17:16 | MultiPoint | 20 | Intermediate duplicate pair table (distances 51.86–777.04 m) |
| `Processed_Data\Healthcare_Duplicate_Pairs.gpkg` | 98,304 | 2026-12-19 23:24:10 | MultiPoint | 10 | Unique same-name distant pairs (51.86–777.04 m) |
| `Processed_Data\Healthcare_Duplicate_Audit.gpkg` | 106,496 | 2026-12-19 23:44:18 | Point | 26 | Final 50 m / normalized-name duplicate audit (21 excluded, 5 retained) |
| `Processed_Data\Healthcare_Cleaned.gpkg` | 1,249,280 | 2026-12-19 23:51:52 | Point | 2,180 | Final deduplicated human healthcare dataset |

### 3.4 Spatial Filtering & Healthcare Classification

| File Path | Size (bytes) | Modified | Geometry | Features | Role |
|---|---:|---|---|---:|---|
| `Processed_Data\Mumbai_Healthcare_Inside.gpkg` | 958,464 | 2026-12-19 23:55:38 | Point | 1,401 | Healthcare candidates inside BMC wards |
| `Processed_Data\Mumbai_Healthcare_access.gpkg` | 1,011,712 | 2026-12-20 00:00:00 | Point | 1,504 | Healthcare candidates inside Mumbai + 2 km external buffer |
| `Processed_Data\Mumbai_Hospital.gpkg` | 606,208 | 2026-12-20 00:09:12 | Point | 920 | Classified Hospitals inside Mumbai |
| `Processed_Data\Mumbai_Clinic.gpkg` | 339,968 | 2026-12-20 00:10:07 | Point | 457 | Classified Clinics inside Mumbai |
| `Processed_Data\Mumbai_Unclassified.gpkg` | 835,584 | 2026-12-20 00:11:06 | Point | 1,377 | Misleadingly named: contains all 1,377 *classified* facilities (920 + 457) |
| `Processed_Data\Mumbai_Unclassified_Verified.gpkg` | 102,400 | 2026-12-20 00:18:45 | Point | 0 | **Empty** intermediate classification audit layer |
| `Processed_Data\Mumbai_Unresolved.gpkg` | 110,592 | 2026-12-20 00:22:24 | Point | 24 | Unresolved records inside Mumbai (22 `Unclassified` + 2 `Review`) |

### 3.5 Accessibility Buffers, Intersections, Zonal Stats & Final Output

| File Path | Size (bytes) | Modified | Geometry | Features | Role |
|---|---:|---|---|---:|---|
| `Processed_Data\Mumbai_Ward_Healthcare.gpkg` | 483,328 | 2026-12-20 00:04:15 | MultiPolygon | 24 | Wards + total facility count (`total_fac`) |
| `Processed_Data\Mumbai_Ward_Hospital.gpkg` | 483,328 | 2026-12-20 00:24:26 | MultiPolygon | 24 | Wards + `total_fac`, `hosp_count` |
| `Processed_Data\Mumbai_Ward_Facility_Stats.gpkg` | 512,000 | 2026-12-20 02:14:46 | MultiPolygon | 24 | Wards + `total_fac`, `hosp_count`, `clinic_count`, `other_count` |
| `Processed_Data\Mumbai_Ward_Population.gpkg` | 512,000 | 2026-12-20 02:15:13 | MultiPolygon | 24 | Wards + facility stats, population (`_sum`), availability indicators (14 fields) |
| `Processed_Data\Healthcare_Buffer_500M.gpkg` | 258,048 | 2026-12-20 01:17:24 | MultiPolygon | 1 | Dissolved 500 m buffer around 1,504 access candidates |
| `Processed_Data\Healthcare_Buffer_1km.gpkg` | 147,456 | 2026-12-20 01:18:34 | MultiPolygon | 1 | Dissolved 1 km buffer around 1,504 access candidates |
| `Processed_Data\Healthcare_Buffer_2k.gpkg` | 118,784 | 2026-12-20 01:19:50 | MultiPolygon | 1 | Dissolved 2 km buffer around 1,504 access candidates |
| `Processed_Data\Ward_Coverage_500m.gpkg` | 471,040 | 2026-12-20 01:29:54 | MultiPolygon | 24 | Intersection of wards and 500 m dissolved buffer |
| `Processed_Data\Ward_Coverage_1km.gpkg` | 462,848 | 2026-12-20 01:32:27 | MultiPolygon | 24 | Intersection of wards and 1 km dissolved buffer |
| `Processed_Data\Ward_Coverage_2km.gpkg` | 475,136 | 2026-12-20 01:34:48 | MultiPolygon | 24 | Intersection of wards and 2 km dissolved buffer |
| `Processed_Data\Ward_pop_Coverage_500.gpkg` | 475,136 | 2026-12-20 01:36:42 | MultiPolygon | 24 | Zonal sum within 500 m buffer (`p500_sum`) |
| `Processed_Data\Ward_pop_Coverage_1km.gpkg` | 454,656 | 2026-12-20 01:37:24 | MultiPolygon | 24 | Zonal sum within 1 km buffer (`p1000_sum`) |
| `Processed_Data\Ward_pop_Coverage_2km.gpkg` | 479,232 | 2026-12-20 01:37:57 | MultiPolygon | 24 | Zonal sum within 2 km buffer (`p2000_sum`) |
| `Processed_Data\Ward_Analysis_500M.gpkg` | 98,304 | 2026-12-20 01:49:32 | MultiPolygon | 0 | **Empty** — failed manual join artifact |
| `Processed_Data\Ward_Analysis_1km.gpkg` | 98,304 | 2026-12-20 01:53:00 | MultiPolygon | 0 | **Empty** — failed manual join artifact |
| `Processed_Data\Ward_Analysis_2km.gpkg` | 98,304 | 2026-12-20 01:55:02 | MultiPolygon | 0 | **Empty** — failed manual join artifact |
| `Processed_Data\Mumbai_Final_Healthcare_Analysis.gpkg` | 495,616 | 2026-12-20 02:03:39 | MultiPolygon | 24 | **Final integrated analytical dataset** (17 stored fields) |

---

## 4. Cartographic Outputs (`Maps\`)

| File Path | Size (bytes) | Modified | Format | Title on Layout |
|---|---:|---|---|---|
| `Maps\Map_01_Healthcare_Distribution.pdf` | 450,605 | 2026-12-20 11:23:59 | PDF | Healthcare Facility Administration — Mumbai Administrative Wards |
| `Maps\Map_02_Healthcare_Availability.pdf` | 474,664 | 2026-12-20 11:31:17 | PDF | Population-Adjusted Healthcare Distribution Across Mumbai Wards |
| `Maps\Map_03_Healthcare_Accessibility.pdf` | 422,006 | 2026-12-20 11:45:28 | PDF | Estimated Population Within 2 km of Healthcare Facilities |
| `Maps\Map_04_Underserved_Wards.pdf` | 381,517 | 2026-12-20 11:51:13 | PDF | Healthcare Accessibility Priority Analysis |

---

## 5. Missing Deliverables, Artifacts & Broken Reference Checks

| Expected Item | Status | Impact & Notes |
|---|---|---|
| QGIS project file (`.qgz` / `.qgs`) | **MISSING** | Print layouts, virtual fields (`cov_500`, `cov_1000`, `cov_2000`, `unserved_2km`, `unserved_pct`, `priority_rank`), and exact symbology rules cannot be inspected directly. |
| Standalone Python/PyQGIS scripts (`.py`) | **MISSING** | Scripts used for spatial duplicate detection and fixing failed manual joins are not stored in the project directory; logic had to be verified from output GeoPackages. |
| Raw QuickOSM exports (`.geojson` / `.osm` / `.gpkg` in `EPSG:4326`) | **MISSING** | Earliest preserved OSM files are the 8 reprojected EPSG:32643 layers in `Processed_Data\`. Original Overpass query timestamps and URLs are unrecorded. |
| QA evidence files in `QA_Report\` | **POPULATED** | 8 programmatically generated evidence files added on 2026-12-20 (`qa_summary_matrix.csv`, `ward_verification_table.csv`, `topology_audit.csv`/`.json`, `duplicate_audit_26_pairs.csv`, `unresolved_and_anomalies.csv`, `raster_population_check.csv`, `README.md`). Original GUI screenshots remain absent. |
| QGIS report exports in `QGIS_Report\` | **POPULATED** | 4 report files + 4 × 300 dpi PNG map previews (`Map_Previews\`) added on 2026-12-20. Original `.qgz` project file and QuickOSM logs remain absent. |
| PNG raster map exports | **POPULATED** | 300 dpi PNG previews rendered from `Maps\*.pdf` into `QGIS_Report\Map_Previews\`. |
| Acquisition / provenance metadata logs | **MISSING** | Exact BMC ward GitHub repository URL and download dates are not stored in project files. |
| Empty GeoPackage layers (`n = 0`) | **8 FOUND** | `Healthcare_nearby.gpkg`, `Healthcare_Pair_A.gpkg`, `Healthcare_Pair_AB.gpkg`, `Healthcare_Final_Duplicate_Candidate.gpkg`, `Mumbai_Unclassified_Verified.gpkg`, `Ward_Analysis_500M.gpkg`, `Ward_Analysis_1km.gpkg`, `Ward_Analysis_2km.gpkg`. Retained for auditability. |
| Naming inconsistencies | **3 FOUND** | `Healtcare_Distance_Matrix.gpkg` (typo), `Mumbai_Unclassified.gpkg` (contains 1,377 *classified* points, not unclassified), and `Ward_pop_Coverage_500.gpkg` (omits `m` suffix used by `1km`/`2km`). Also `Mumbai_2020_population.tif` is stored inside `Raw_Data\` despite being a clipped derivative. |
| Stray cache file | **1 FOUND** | `symbology-style.db` in root was generated by PyQGIS at `2026-12-20 12:23:07` during read-only inspection. Not part of the analysis datasets. |
| Broken internal links (in newly created docs) | **0** | All links in `README.md` and `Documentation\*.md` resolve to verified existing files. |

---

## 6. Generated Documentation Files (Phase 4 Outputs)

- `README.md`
- `Documentation\Project_Report.md`
- `Documentation\Data_Quality_Assurance_Report.md`
- `Documentation\Data_Dictionary.md`
- `Documentation\Reproducible_Workflow.md`
- `Documentation\Metadata_Catalog.md`
- `Documentation\Results_Summary.md`
- `Documentation\Portfolio_Summary.md`
- `Documentation\Workflow_Diagram.md`
- `Documentation\Project_File_Inventory.md` (this file)
