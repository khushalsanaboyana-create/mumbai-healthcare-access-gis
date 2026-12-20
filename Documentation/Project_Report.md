# Healthcare Access Analysis for Mumbai Wards, with Data Validation

**Comprehensive Technical Report**

| Metadata Field | Value |
|---|---|
| **Project Title** | Healthcare Access Analysis for Mumbai Wards, with Data Validation |
| **Project Type** | Independent Geospatial Analysis, Spatial Data Quality Assurance & Cartography |
| **Study Area** | Brihanmumbai Municipal Corporation (BMC), Mumbai, Maharashtra, India (24 Administrative Wards) |
| **Primary Analytical Output** | `Processed_Data\Mumbai_Final_Healthcare_Analysis.gpkg` (`EPSG:32643`) |
| **Software Environment** | QGIS 3.44.15-Solothurn · Python 3.12.15 *(3.12.14 in notes)* · PyQGIS · GDAL 3.13.3 · GEOS 3.15.0 · PROJ 9.8 |
| **Documentation Date** | 2026-12-20 |

> **Scope & Interpretation Notice:** This is an independent desk-based geospatial portfolio study evaluating **geographical proximity** and **population-adjusted counts of OpenStreetMap (OSM) healthcare facility candidates** against modelled WorldPop 2020 population estimates. Results do **not** prove inadequate healthcare capacity, staffing shortages, affordability barriers, or actual healthcare deprivation.

---

## Table of Contents

1. Executive Summary
2. Introduction
3. Problem Statement
4. Research Objectives
5. Study Area
6. Data Sources and Metadata
7. Software and Technical Environment
8. Research Methodology
9. Coordinate Reference Systems
10. Spatial Data Preprocessing
11. Geometry and Topology Validation
12. Attribute Data Cleaning
13. Spatial Duplicate Detection
14. Ward-Level Healthcare Analysis
15. Population Estimation
16. Healthcare Accessibility Modelling
17. Results and Interpretation
18. Ward Priority Analysis
19. Cartographic Outputs
20. Data Quality Assurance
21. Limitations
22. Recommendations
23. Future Scope
24. Conclusion
25. References
26. Appendices

---

## 1. Executive Summary

Rapid urban growth and uneven land development in megacities create localized disparities in physical proximity to healthcare services. This technical study examines ward-level geographical availability and proximity to mapped healthcare facility candidates across all **24 administrative wards** of the Brihanmumbai Municipal Corporation (BMC), covering **458.28 km²** and an estimated **13,383,306 residents** (WorldPop 2020 constrained, UN-adjusted).

A rigorous, audit-first geospatial workflow was implemented to transform raw, crowdsourced OpenStreetMap (OSM) extracts into a validated analytical dataset:
- **3,101** merged OSM healthcare records were deduplicated by unique OSM identifier (`full_id`) to **2,204** (`−897`).
- **3** veterinary facilities were excluded and **2** conflicting-tag `Review` records were resolved to `Hospital`, leaving **2,201** human healthcare candidates.
- A **50-metre spatial proximity and normalized-name audit** flagged **26 candidate pairs**, excluding **21 probable duplicates** (`0.296–6.739 m`) and retaining **5 distinct/distant pairs** (`10.314–25.205 m`), yielding **2,180** cleaned regional candidates.
- Spatial clipping produced **1,401** healthcare candidates within Mumbai (`920` Hospitals, `457` Clinics, `22` Unclassified, `2` Review) and **1,504** within a **2 km external study buffer** (`+103` bordering facilities to mitigate boundary effects).

**Headline Proximity Results (Straight-Line Euclidean Buffers):**
- Within **500 m**: **9,686,410** residents (**72.38%**)
- Within **1 km**: **12,288,743** residents (**91.82%**)
- Within **2 km**: **13,000,364** residents (**97.14%**)
- Beyond **2 km**: **382,942** residents (**2.86%**)

The estimated population beyond 2 km is heavily concentrated in five wards—**`M/W`** (`97,408`; `11.94%`), **`P/N`** (`93,994`; `10.57%`), **`M/E`** (`93,843`; `10.38%`), **`R/C`** (`54,862`; `8.33%`), and **`N`** (`20,610`; `2.75%`)—accounting for **94.20%** of the citywide population outside the 2 km buffer. **`M/E` ward** stands out as a priority candidate for further empirical investigation because it simultaneously exhibits the city's **lowest population-adjusted availability (`0.42` candidates per 10,000 residents)** and the **third-largest population beyond 2 km (`93,843`; `10.38%`)**.

Independent forensic QA verified **0 geometry errors** across all 56 vector datasets, **24/24 exact `gid` joins**, **0 null attributes**, and **0 formula or point-in-polygon mismatches**. It also transparently documented accepted limitations and newly flagged anomalies—including **3 apparent OSM mis-tagged `Cruelty Free Cosmetics` nodes**, **16 hospital gate nodes** inside `Mumbai_Unresolved.gpkg`, minor schema typing (`hosp_10k` stored as `String`), a topology gap area reporting difference (`0.0335 m²` re-verified vs. `~2.2221 m²` prior note), and cartographic label offsets on `Map_03` and `Map_04`.

---

## 2. Introduction

Equitable urban healthcare planning relies on accurate, transparent spatial evidence linking population distribution to facility locations. In developing megacities where authoritative, up-to-date, geocoded national facility registries may be fragmented or inaccessible, open geospatial datasets such as **OpenStreetMap (OSM)** and gridded population products such as **WorldPop** provide valuable starting points for exploratory accessibility assessment.

However, unvalidated open data frequently introduces systematic bias—through overlapping tag queries, duplicate node/polygon representations of hospital campuses, non-human (veterinary) clinics, missing names, inconsistent classification tags, and edge effects along administrative boundaries. A defensible GIS analysis therefore places **spatial data validation, CRS discipline, and transparent uncertainty reporting** at the center of the workflow rather than treating them as afterthoughts.

This report documents the full methodology, data provenance, cleaning statistics, spatial accessibility modelling, ward-level findings, cartographic evaluation, and quality assurance audit for an independent study of Mumbai's 24 administrative wards.

---

## 3. Problem Statement

Mumbai's high population density (~29,203 modelled residents/km² across 458.28 km²), elongated island-peninsula geography, and varied suburban development patterns produce pronounced spatial variation in proximity to healthcare facilities. Planners and analysts seeking to screen wards for further field investigation face three core challenges:

1. **Crowdsourced Data Quality:** Raw OSM healthcare extracts contain duplicate IDs, dual geometry representations (building footprints and point nodes), non-human facilities, missing names, conflicting tags, and occasional mis-tagging.
2. **Spatial Boundary & Scale Effects:** Calculating distance strictly from facilities inside city limits penalizes border wards served by nearby facilities in Thane or Navi Mumbai, while reprojecting count-based population rasters introduces interpolation bias.
3. **Interpreting Proximity Correctly:** Raw distance buffers and facility counts do not measure facility bed capacity, staffing, affordability, transport networks, or quality of care—requiring disciplined analytical framing to prevent over-interpretation.

---

## 4. Research Objectives

1. Acquire, inspect, and standardize administrative ward boundaries, OSM healthcare facility extracts, and gridded WorldPop 2020 population estimates under a dual-CRS architecture.
2. Execute a documented, reproducible geometry, topology, attribute, semantic, and spatial-proximity validation workflow to produce a cleaned healthcare candidate dataset.
3. Mitigate boundary edge effects using a 2 km external study buffer surrounding BMC administrative limits.
4. Estimate ward-level healthcare candidate counts, facility density, and population-adjusted availability indicators (per 10,000 residents).
5. Model straight-line geographical proximity at 500 m, 1 km, and 2 km thresholds and quantify the estimated population inside and beyond each distance band.
6. Rank wards using transparent geographical-proximity and availability indicators, highlighting wards warranting further field investigation.
7. Conduct a comprehensive independent QA audit and produce professional cartographic outputs and technical documentation suitable for GIS specialist review.

---

## 5. Study Area

The study covers the entire administrative jurisdiction of the **Brihanmumbai Municipal Corporation (BMC)**, Mumbai, Maharashtra, India, comprising **24 administrative wards** (`A`, `B`, `C`, `D`, `E`, `F/N`, `F/S`, `G/N`, `G/S`, `H/E`, `H/W`, `K/E`, `K/W`, `L`, `M/E`, `M/W`, `N`, `P/N`, `P/S`, `R/C`, `R/N`, `R/S`, `S`, and `T`).

- **Geographic Bounding Box (`EPSG:4326`):** Longitude `72.7763°E` to `72.9797°E`, Latitude `18.8940°N` to `19.2702°N`.
- **Projected Extent (`EPSG:32643`, metres):** Easting `266,229 m` to `287,548 m`, Northing `2,090,522 m` to `2,132,117 m`.
- **Total Administrative Area:** `458.28 km²` (`458.2849 km²` planar geometry sum; `458.284 km²` sum of rounded `area_km2` field).
- **2 km External Accessibility Study Area (`Mumbai_2km_Buffer.gpkg`):** `731.94 km²` (`731.9359 km²`).
- **Ward Size Range:** Compact South Mumbai wards such as **`C`** (`1.913 km²`) and **`B`** (`2.658 km²`) contrast sharply with large suburban wards such as **`R/C`** (`48.028 km²`), **`P/N`** (`46.717 km²`), **`T`** (`42.875 km²`), and **`M/E`** (`33.082 km²`), which include substantial open, industrial, coastal, mangrove, or forested land.

---

## 6. Data Sources and Metadata

Three primary open geospatial data sources were used. A full dataset-by-dataset inventory appears in [`Metadata_Catalog.md`](Metadata_Catalog.md).

| Source | Dataset File(s) | Format | Native CRS | Spatial Detail | Provenance & Licensing Note |
|---|---|---|---|---|---|
| **OpenStreetMap (via QuickOSM)** | `ac_*`, `ah_*`, `hc_*`, `hh_*` `.gpkg` (earliest saved files in `Processed_Data\`) | GeoPackage (reprojected) | `EPSG:32643` *(source OSM: `EPSG:4326`)* | `amenity=hospital/clinic` and `healthcare=hospital/clinic` points & polygons | License: **ODbL 1.0** (`© OpenStreetMap contributors`). Exact Overpass query bbox & download timestamp not embedded in project files. |
| **BMC Administrative Wards** | `Raw_Data\BMC_admin_wards.geojson` | GeoJSON | `EPSG:4326` | 24 MultiPolygons (`gid`, `name`) | Obtained from a publicly available GitHub repository; **exact URL, commit, and license not recorded** in project metadata (verify before redistribution). |
| **WorldPop India 2020** | `Raw_Data\ind_ppp_2020_UNadj_constrained.tif` (`488.8 MB`) | GeoTIFF (`Float32`, NoData `-99999.0`) | `EPSG:4326` | 35,075 × 34,497 px; `0.00083333°` (~100 m / 3 arc-sec) | Constrained, UN-adjusted 2020 population count estimates (`ppp`). Standard WorldPop license: **CC BY 4.0** (confirm download page). |

**Clipped Population Derivative:** `Raw_Data\Mumbai_2020_population.tif` (`245 × 452` px; `46,449` valid pixels = `41.94%`; min `4.76`, max `549.11`, mean `310.14`, std `117.76` persons/pixel; total across entire rectangular bbox = `14,405,920.0`, including `1,022,614.0` outside BMC wards).

> **Metadata Gap:** File modification timestamps (`2026-12-19` to `2026-12-20`) reflect local processing dates, not upstream dataset creation dates. Embedded QGIS `gpkg_metadata` XML entries are blank templates.

---

## 7. Software and Technical Environment

| Component | Project-Reported Version | Verified Local Install (`C:\Program Files\QGIS 3.44.15`) | Role |
|---|---|---|---|
| **QGIS** | `3.44.15-Solothurn` | `3.44.15-Solothurn` | Desktop GIS, Processing framework, Topology Checker, Print Layouts |
| **Python** | `3.12.14` | `3.12.15` *(minor patch difference noted)* | PyQGIS scripting, QA automation |
| **PyQGIS** | Included with QGIS 3.44.15 | Included with QGIS 3.44.15 | Spatial indexing, duplicate detection, programmatic `gid` joins |
| **GDAL** | `3.13.3` | `3.13.3` | Raster/vector I/O, clipping, OGR format inspection |
| **GEOS** | `3.15.0` | `3.15.0-CAPI-1.21.0` | Geometry validity, buffering, dissolve, intersection |
| **PROJ** | `9.8.1` | `9.8` *(patch not exposed by `osgeo.osr`)* | Coordinate transformations (`EPSG:4326` ↔ `EPSG:32643`) |
| **QuickOSM** | QGIS plugin | — *(plugin not queried)* | Overpass API extraction of OSM healthcare layers |
| **Storage Formats** | GeoPackage, GeoJSON, GeoTIFF | Verified | OGC-compliant open geospatial containers |

---

## 8. Research Methodology

The project followed a 31-step structured geospatial workflow spanning planning, acquisition, CRS alignment, validation, cleaning, deduplication, spatial filtering, accessibility modelling, ranking, cartography, and final QA:

1. **Project planning and research objectives** — Define ward-level healthcare proximity and availability metrics plus QA gates.
2. **Spatial data acquisition** — Obtain BMC wards GeoJSON, WorldPop India 2020 raster, and four QuickOSM query pairs (`amenity` / `healthcare` × `hospital` / `clinic`).
3. **CRS inspection** — Confirm geographic `EPSG:4326` on raw vectors and WorldPop raster.
4. **Vector reprojection to `EPSG:32643`** — Transform wards and all 8 OSM layers to metric UTM Zone 43N.
5. **Geometry validity checking** — Verify zero invalid/null geometries across all layers.
6. **Ward topology validation** — Inspect overlaps and gaps on `Mumbai_Ward_UTM43.gpkg`.
7. **Overlap and gap investigation** — Quantify anomaly areas and preserve original administrative geometry.
8. **Polygon-to-point conversion** — Apply *Point on Surface* to 357 OSM healthcare polygons (`ac`: 10, `ah`: 185, `hc`: 9, `hh`: 153).
9. **Merging healthcare point datasets** — Merge 4 point + 4 converted layers into `Mumbai_Layer_Merged.gpkg` (`3,101` features).
10. **OSM identifier-based deduplication** — Remove `897` duplicate `full_id` rows → `2,204` unique records.
11. **Healthcare facility classification** — Assign `facility_type` (`Hospital`, `Clinic`, `Veterinary`, `Review`, `Unclassified`).
12. **Veterinary exclusion** — Remove `3` veterinary/pet records → `2,201` human healthcare candidates.
13. **Missing facility name handling** — Recover alternate OSM tags where available; assign `'Unnamed Facility'` fallback otherwise.
14. **Conflicting healthcare tag investigation** — Review `amenity` vs. `healthcare` discrepancies (`2` resolved to `Hospital`, `2` retained as `Review`).
15. **Facility name normalization** — Create lowercased, punctuation/whitespace-stripped `name_norm` for robust matching.
16. **Spatial indexing using PyQGIS** — Index points using `QgsSpatialIndex` for fast bounding-box candidate lookup.
17. **Spatial duplicate detection (50 m threshold)** — Pairwise Euclidean search for same-normalized-name points within 50 m.
18. **Manual duplicate candidate review** — Inspect all `26` candidate pairs; exclude `21` probable duplicates, retain `5`.
19. **Geographical filtering (Mumbai boundary)** — Clip `2,180` cleaned records to `Mumbai_Boundary.gpkg` → `1,401` inside Mumbai.
20. **2 km external study buffer** — Buffer Mumbai boundary by 2,000 m (`731.94 km²`) to reduce edge effects → `1,504` study candidates.
21. **Ward-level healthcare facility counting** — Count total, hospital, clinic, and unresolved points inside each of the 24 wards.
22. **WorldPop raster clipping** — Clip India GeoTIFF to Mumbai extent while keeping native `EPSG:4326`.
23. **Population estimation (Zonal Statistics)** — Compute raster pixel `SUM` inside each ward polygon (`_sum`).
24. **Availability indicator calculation** — Derive `area_km2`, `pop_density`, `fac_10k`, `hosp_10k`, `clinic_10k`, `fac_density`, and `access_rank`.
25. **Dissolved 500 m, 1 km, and 2 km buffers** — Buffer `Mumbai_Healthcare_access.gpkg` (1,504 points) and dissolve overlaps.
26. **Spatial intersection with wards** — Intersect each dissolved buffer with the 24 BMC wards.
27. **Population coverage estimation** — Run Zonal Statistics (`SUM`) inside each ward × buffer intersection (`p500_sum`, `p1000_sum`, `p2000_sum`).
28. **Attribute joining using `gid`** — Replace failed empty manual joins (`Ward_Analysis_*`) with deterministic `gid`-keyed joins.
29. **Accessibility and priority ranking** — Compute coverage `%`, population beyond 2 km, and rank wards.
30. **Choropleth mapping & print layouts** — Export 4 PDF thematic maps (`Maps\Map_01`–`Map_04`).
31. **Final spatial and attribute QA** — Verify geometry, topology, nulls, counts, formulas, raster sums, and map quality.

Visual Mermaid flowcharts of these pipelines appear in [`Workflow_Diagram.md`](Workflow_Diagram.md).

---

## 9. Coordinate Reference Systems

A **dual-CRS design** was deliberately adopted:

1. **Vector Analysis CRS — WGS 84 / UTM Zone 43N (`EPSG:32643`):**
   - Mumbai spans `72.78°E–72.98°E`, centrally positioned inside UTM Zone 43N (`72°E–78°E`, central meridian `75°E`).
   - Planar metric units (metres) allow accurate Euclidean distance searches (50 m duplicate threshold), buffer radii (500 m, 1 km, 2 km), and polygon area computation (km²) without spherical-degree distortion.
2. **Population Raster CRS — WGS 84 Geographic (`EPSG:4326`):**
   - WorldPop `ppp` pixels store **population counts per grid cell**, not continuous surface values.
   - Reprojecting a count raster triggers resampling (e.g., nearest neighbor or bilinear), which can duplicate, drop, or artificially smooth residents and alter total population sums.
   - Retaining `Mumbai_2020_population.tif` in `EPSG:4326` preserves original pixel counts (`13,383,305.96` zonal sum vs. `13,383,306.00` pixel-center ward mask — a `-0.04` float-rounding difference).

---

## 10. Spatial Data Preprocessing

### 10.1 QuickOSM Extracts & Polygon-to-Point Conversion
Eight reprojected OSM layers formed the input pool. Hospital and clinic polygons (`357` total) were converted to points using **Point on Surface** (`native:pointonsurface`) rather than geometric centroids, guaranteeing every representative point falls strictly inside its building or campus footprint even for L-shaped, U-shaped, or multi-part hospitals.

| Query Key & Value | Point Layer Count | Polygon Layer Count | Point-on-Surface Count | Total Merged Contribution |
|---|---:|---:|---:|---:|
| `amenity=clinic` | 628 | 10 | 10 | 638 |
| `amenity=hospital` | 1,355 | 185 | 185 | 1,540 |
| `healthcare=clinic` | 273 | 9 | 9 | 282 |
| `healthcare=hospital` | 488 | 153 | 153 | 641 |
| **Total** | **2,744** | **357** | **357** | **3,101** |

*Element type composition in `Mumbai_Layer_Merged.gpkg`:* `2,744` nodes, `356` ways, `1` relation (`3,101` total).

### 10.2 Raster Clipping
`ind_ppp_2020_UNadj_constrained.tif` (`488.8 MB`, all-India extent) was clipped to Mumbai's bounding box (`[72.7762, 72.9804, 18.8938, 19.2704]`), reducing file size by 99.9% to `443.7 KB` (`245 × 452` px) and accelerating repeated Zonal Statistics runs.

---

## 11. Geometry and Topology Validation

- **Geometry Validity:** All **56 vector datasets** (1 raw GeoJSON + 55 GeoPackages) passed both OGR `IsValid()` and PyQGIS `isGeosValid()` with **0 invalid geometries** and **0 null geometries**.
- **Ward Identifier Integrity:** `Mumbai_Ward_UTM43.gpkg` contains exactly **24 features**, **24 unique `gid` values** (1–24), and **24 unique `name` values**.
- **Pairwise Overlap Check:** Exactly **1** overlapping ward pair exists: **`H/E` and `K/E`**, with overlap area **`4.796311 × 10⁻⁸ m²`** (PyQGIS; `4.901085 × 10⁻⁸ m²` via OGR/GEOS) at `(274,797.00 E, 2,111,465.81 N)` — matching the execution record (`~4.7963 × 10⁻⁸ m²`).
- **Gap Check (Interior Holes):** Exactly **3** sliver holes were detected by both PyQGIS `unaryUnion` and OGR/GEOS `Union` on `Mumbai_Ward_UTM43.gpkg` (and identically on freshly reprojected `BMC_admin_wards.geojson`):
  - Hole 1 (`K/W`–`K/E`): `0.03295866 m²`
  - Hole 2 (`K/W`–`K/E`): `0.00054453 m²`
  - Hole 3 (`H/E`–`K/E`): `2.468005 × 10⁻⁸ m²`
  - **Combined re-verified gap area:** **`0.03350321 m²`** (prior execution notes report **`~2.2221 m²`**; origin unconfirmed because `QA_Report\` is empty and `.qgz` is absent).
- **Decision:** Original ward boundaries were **retained unmodified**. Both figures represent `< 0.000001%` of Mumbai's `458.28 km²` area and have zero measurable impact on point-in-polygon counts or ~100 m raster zonal population sums.

---

## 12. Attribute Data Cleaning

### 12.1 OSM `full_id` Deduplication
Because OSM mappers frequently tag a single facility with both `amenity=*` and `healthcare=*`, merging the 8 layers produced **897 exact duplicate pairs** (`multiplicity = 2` for 897 `full_id`s; `multiplicity = 1` for 1,307 `full_id`s). Deduplicating on `full_id` yielded **2,204** unique OSM records (`1,999` nodes, `204` ways, `1` relation).

### 12.2 Veterinary Facility Exclusion
Three non-human veterinary/pet facilities were identified and removed from `Healthcare_Unique_OSM.gpkg`:
1. `n11691635521` — *Cessna Lifeline Veterinary Hospital* (`amenity=hospital`, `healthcare=hospital`)
2. `n14100306507` — *Indira Pets Clinic & Care Center* (`amenity=clinic`, `healthcare=clinic`)
3. `n2370228416` — *Top Dog Pets Clinic* (`amenity=clinic`, `healthcare=None`)

### 12.3 Conflicting Healthcare Tag Resolution & Classification
Inside `Healthcare_Unique_OSM.gpkg`, **4** records initially received `Review` status. Between `Unique_OSM` and `healthcare_human`, **2** were reclassified to `Hospital`:
- `n7045255055` — *Mahavir Medical Research Centre* (`amenity=clinic`, `healthcare=hospital`) → `Hospital`
- `n7207893889` — *Tibbia Hospital* (`amenity=hospital`, `healthcare=clinic`) → `Hospital`

Within Mumbai (`1,401` records in `Mumbai_Healthcare_Inside.gpkg`), the final classification breakdown is:

| `facility_type` | Count | Tag Breakdown (`amenity` \| `healthcare`) |
|---|---:|---|
| **Hospital** | **920** | `hospital \| None` (555), `hospital \| hospital` (355), `None \| hospital` (7), `clinic \| hospital` (1), `hospital \| clinic` (1), `hospital \| laboratory` (1) |
| **Clinic** | **457** | `clinic \| None` (229), `clinic \| clinic` (208), `clinic \| centre` (18), `None \| clinic` (2) |
| **Unclassified** | **22** | `None \| None` (22 — **16 hospital gate nodes + 6 unnamed/untagged nodes**) |
| **Review** | **2** | `clinic \| hospital` (2 — *Disha Polyclinic and Nursing Home* `n7043146611`, *Kamran Nursing Home* `n7047180160`) |
| **Total Inside Mumbai** | **1,401** | `920 + 457 + 22 + 2 = 1,401` (`1,280` nodes, `121` ways) |

> **QA Discovery — Apparent Mis-Tagged OSM Records:** Three records inside `Mumbai_Healthcare_Inside.gpkg` are named `Cruelty Free Cosmetics` / `cruelty free cosmetics`: `n9655289898` (`amenity=clinic`, `healthcare=clinic`), `n14144253668` (`amenity=hospital`, `healthcare=hospital`), and `n14144253669` (`amenity=hospital`, `healthcare=hospital`). These appear to be upstream OSM tagging errors and are flagged in [`Data_Quality_Assurance_Report.md`](Data_Quality_Assurance_Report.md) without modifying source data.

### 12.4 Missing Facility Names & Name Normalization
- Missing `name` count: `85` in `Healthcare_Unique_OSM` / `healthcare_human` / `Healthcare_Cleaned`; `64` in `Mumbai_Healthcare_access` (`1,504`); **`53`** in `Mumbai_Healthcare_Inside` (`1,401` — `30` Hospitals, `17` Clinics, `6` Unclassified).
- Of the `53` unnamed records inside Mumbai, **`30`** received the fallback `'Unnamed Facility'` in `facility_name`, while **`23`** recovered names from alternate OSM fields (e.g., *Jaslok Hospital*, *Disha Hospital*, *Adarsh Hospital*, *SRL Diagnostics*, *Metropolis*).
- Facility names were normalized into `name_norm` (lowercased, alphanumeric-only, e.g., `'santruptihospital'`) to enable deterministic matching during spatial deduplication.

---

## 13. Spatial Duplicate Detection

Even after removing exact OSM `full_id` duplicates, a single physical hospital or clinic can appear twice in OSM (e.g., once as a mapped building `way` and once as a POI `node`, or mapped twice by different contributors with minor spelling variations).

A **50-metre proximity and normalized-name audit** using PyQGIS spatial indexing (`QgsSpatialIndex`) generated `Healthcare_Duplicate_Audit.gpkg` containing **26 candidate pairs** separated by `0.296 m` to `25.205 m`. Intermediate distance-matrix exploration layers (`Healtcare_Distance_Matrix.gpkg`, `Healthcare_proximity_candidate.gpkg`, `Healthcare_50M_Verified.gpkg`, `Healthcare_verified_duplicate.gpkg`, `Healthcare_Duplicate_Pairs.gpkg`) are also preserved; note that `Healthcare_Duplicate_Pairs.gpkg` captured `10` distant same-name pairs (`51.86–777.04 m`) outside the 50 m cutoff.

- **21 Probable Duplicates Excluded (`0.296 m` to `6.739 m`):** 18 inside Mumbai, 3 outside Mumbai. Example: *Santrupti Hospital* (`0.296 m`), *Nayak Medicare - Chembur* (`0.382 m`), *Mamta Maternity Home* (`0.482 m`), *Bhabha Hospital* (`2.979 m`).
- **5 Candidate Pairs Retained (`10.314 m` to `25.205 m`):** *Ashwamedh Orthopaedic Hospital.* (`10.314 m`), *Bethany Hospital* (`14.105 m`), *Om Hospital* (`17.676 m`), *Dawood Multispeciality Nursing Home* (`19.428 m`), *Kataria Eye Clinic* (`25.205 m`).

*Full 26-pair audit table appears in Appendix B.* Resulting cleaned regional layer: **`Healthcare_Cleaned.gpkg` (`2,180` points = `2,201 − 21`)**.

---

## 14. Ward-Level Healthcare Analysis

To mitigate border edge effects while keeping city-specific counts clean, two spatial clips were created from `Healthcare_Cleaned.gpkg`:
1. **`Mumbai_Healthcare_Inside.gpkg` (`1,401` points):** Strictly within `Mumbai_Boundary.gpkg` (`458.28 km²`) — used for ward-level facility counts and availability ratios.
2. **`Mumbai_Healthcare_access.gpkg` (`1,504` points):** Within `Mumbai_2km_Buffer.gpkg` (`731.94 km²`) — adding **`103`** facilities just outside BMC limits (`1,000` Hospitals, `480` Clinics, `22` Unclassified, `2` Review) for accessibility buffer modelling.

Iterative point-in-polygon counts produced `Mumbai_Ward_Facility_Stats.gpkg` (`total_fac`, `hosp_count`, `clinic_count`, `other_count`). Independent recount verification confirmed **0 mismatches** across all 24 wards and exact citywide reconciliation (`1,401 = 920 + 457 + 24`).

---

## 15. Population Estimation

Ward population was estimated by intersecting `Mumbai_Ward_Facility_Stats.gpkg` with `Mumbai_2020_population.tif` (`EPSG:4326`) via **Zonal Statistics (`SUM`)**:

$$P_w = \sum_{i \in w} p_i$$

where $p_i$ is the WorldPop 2020 constrained UN-adjusted population count in valid raster cell $i$ assigned to ward $w$.

- **Sum of all 24 wards (`_sum`):** **`13,383,305.96`** (`13,383,306` rounded).
- **Independent raster check:** All valid pixels in the clipped bbox sum to `14,405,920.00` (`46,449` px). Pixels whose centers fall inside the 24 BMC wards (`39,540` px) sum to **`13,383,306.00`** (difference vs. `_sum`: **`-0.04`** residents from Float32 summation rounding). The remaining `1,022,614.00` residents (`6,909` px) fall outside BMC administrative borders (e.g., Thane / Navi Mumbai areas inside the rectangular clip).

### Mathematical Indicator Definitions

- **Gross Population Density (`pop_density`, residents/km²):**
  $$D_w = \frac{P_w}{A_w}$$
- **Healthcare Availability per 10,000 Residents (`fac_10k`, `hosp_10k`, `clinic_10k`):**
  $$R_w = \frac{F_w}{P_w} \times 10{,}000$$
- **Spatial Facility Density (`fac_density`, facilities/km²):**
  $$S_w = \frac{F_w}{A_w}$$

where $A_w$ is planar ward area in km² (`EPSG:32643`) and $F_w$ is the relevant facility candidate count.

---

## 16. Healthcare Accessibility Modelling

Three planar Euclidean distance thresholds were evaluated using **dissolved buffers** around all `1,504` points in `Mumbai_Healthcare_access.gpkg`:

- `Healthcare_Buffer_500M.gpkg`: `500 m` dissolved buffer (`246.36 km²`)
- `Healthcare_Buffer_1km.gpkg`: `1,000 m` dissolved buffer (`381.23 km²`)
- `Healthcare_Buffer_2k.gpkg`: `2,000 m` dissolved buffer (`563.66 km²`)

Dissolving prevents double-counting residents who lie inside overlapping buffers of multiple facilities. Each dissolved buffer was intersected with `Mumbai_Ward_UTM43.gpkg` (`Ward_Coverage_{500m,1km,2km}.gpkg`), and WorldPop 2020 Zonal Statistics (`SUM`) extracted `p500_sum`, `p1000_sum`, and `p2000_sum` (`Ward_pop_Coverage_{500,1km,2km}.gpkg`).

**Resolving Failed Manual Joins:** Manual GUI attribute joins generated three empty datasets (`Ward_Analysis_500M.gpkg`, `Ward_Analysis_1km.gpkg`, `Ward_Analysis_2km.gpkg`, each `0` features). Replacing them with deterministic `gid`-keyed PyQGIS joins achieved **24/24 exact matches** in `Mumbai_Final_Healthcare_Analysis.gpkg`.

**Coverage & Gap Formulas (derived per ward $w$ and distance $d \in \{500, 1000, 2000\}$ m):**

$$\text{cov}_{d,w} = \frac{P_{d,w}}{P_w} \times 100 \qquad U_{2\text{km},w} = P_w - P_{2000,w} \qquad u_{2\text{km},w} = \frac{U_{2\text{km},w}}{P_w} \times 100$$

> **Buffer Composition Verification:** Distance testing verified that all `24` points in `Mumbai_Unresolved.gpkg` lie at distance `0.0 m` inside all three dissolved buffers (`500 m`, `1 km`, `2 km`). Thus, the accessibility buffers incorporate all `1,504` study candidates, **including** the `24` unresolved records.

---

## 17. Results and Interpretation

### 17.1 Citywide Accessibility Summary

| Distance Threshold | Estimated Population Covered | Share of Total Population | Notes |
|---|---:|---:|---|
| **Within 500 metres** | **9,686,410** (`9,686,409.62`) | **72.38%** | High local walking-distance proximity in dense core |
| **Within 1 kilometre** | **12,288,743** (`12,288,743.34`) | **91.82%** | 9 of 10 residents within 1 km straight-line |
| **Within 2 kilometres** | **13,000,364** (`13,000,364.39`) | **97.14%** | 16 of 24 wards reach 100.00% coverage |
| **Beyond 2 kilometres** | **382,942** (`382,941.57`) | **2.86%** | Concentrated in 8 wards (top 5 = 94.20%) |
| **Total (24 Wards)** | **13,383,306** (`13,383,305.96`) | **100.00%** | Modelled WorldPop 2020 estimate |

### 17.2 Complete 24-Ward Analytical Table

*All values verified directly against `Processed_Data\Mumbai_Final_Healthcare_Analysis.gpkg` (`cov_*`, `unserved_*` computed deterministically from `_sum` and `p*_sum`).*

| Ward | `gid` | Total Fac | Hosp | Clinic | Other | Est. Pop (`_sum`) | Area (km²) | Pop Dens (/km²) | `fac_10k` | `hosp_10k` | `clinic_10k` | `fac_dens` | Access Rank | Cov 500m | Cov 1km | Cov 2km | Beyond 2km | % > 2km |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **A** | 1 | 31 | 22 | 9 | 0 | 307,237 | 11.209 | 27,409.8 | 1.01 | 0.72 | 0.29 | 2.77 | 12 | 76.06% | 99.66% | 100.00% | 0 | 0.00% |
| **B** | 2 | 9 | 9 | 0 | 0 | 104,558 | 2.658 | 39,337.2 | 0.86 | 0.86 | 0.00 | 3.39 | 10 | 75.89% | 99.60% | 100.00% | 0 | 0.00% |
| **C** | 3 | 4 | 3 | 1 | 0 | 83,243 | 1.913 | 43,514.3 | 0.48 | 0.36 | 0.12 | 2.09 | 2 | 92.99% | 100.00% | 100.00% | 0 | 0.00% |
| **D** | 4 | 59 | 33 | 25 | 1 | 288,013 | 8.223 | 35,025.3 | 2.05 | 1.15 | 0.87 | 7.17 | 23 | 88.78% | 99.69% | 100.00% | 0 | 0.00% |
| **E** | 5 | 33 | 28 | 5 | 0 | 312,703 | 7.274 | 42,989.2 | 1.06 | 0.90 | 0.16 | 4.54 | 15 | 90.91% | 100.00% | 100.00% | 0 | 0.00% |
| **F/N** | 8 | 52 | 28 | 24 | 0 | 549,552 | 12.284 | 44,737.2 | 0.95 | 0.51 | 0.44 | 4.23 | 11 | 66.88% | 90.99% | 100.00% | 0 | 0.00% |
| **F/S** | 6 | 30 | 20 | 10 | 0 | 415,913 | 9.788 | 42,492.2 | 0.72 | 0.48 | 0.24 | 3.06 | 7 | 71.64% | 95.65% | 100.00% | 0 | 0.00% |
| **G/N** | 9 | 69 | 39 | 23 | 7 | 352,599 | 8.764 | 40,232.7 | 1.96 | 1.11 | 0.65 | 7.87 | 22 | 94.85% | 100.00% | 100.00% | 0 | 0.00% |
| **G/S** | 7 | 23 | 17 | 5 | 1 | 352,442 | 9.294 | 37,921.5 | 0.65 | 0.48 | 0.14 | 2.47 | 3 | 70.13% | 98.73% | 100.00% | 0 | 0.00% |
| **H/E** | 18 | 34 | 20 | 14 | 0 | 513,665 | 12.419 | 41,361.3 | 0.66 | 0.39 | 0.27 | 2.74 | 4 | 71.43% | 99.88% | 100.00% | 0 | 0.00% |
| **H/W** | 23 | 74 | 36 | 27 | 11 | 354,366 | 9.029 | 39,247.6 | 2.09 | 1.02 | 0.76 | 8.20 | 24 | 84.84% | 98.44% | 100.00% | 0 | 0.00% |
| **K/E** | 19 | 102 | 63 | 39 | 0 | 977,435 | 23.964 | 40,787.7 | 1.04 | 0.64 | 0.40 | 4.26 | 14 | 74.08% | 93.32% | 100.00% | 0 | 0.00% |
| **K/W** | 14 | 141 | 76 | 65 | 0 | 894,910 | 24.553 | 36,448.1 | 1.58 | 0.85 | 0.73 | 5.74 | 20 | 84.16% | 96.10% | 99.05% | 8,466 | 0.95% |
| **L** | 24 | 51 | 45 | 6 | 0 | 731,863 | 15.681 | 46,672.0 | 0.70 | 0.61 | 0.08 | 3.25 | 5 | 71.35% | 100.00% | 100.00% | 0 | 0.00% |
| **M/E** | 16 | 38 | 21 | 16 | 1 | 904,480 | 33.082 | 27,340.6 | 0.42 | 0.23 | 0.18 | 1.15 | 1 | 54.53% | 77.16% | 89.62% | 93,843 | 10.38% |
| **M/W** | 17 | 67 | 51 | 14 | 2 | 815,759 | 17.404 | 46,872.0 | 0.82 | 0.63 | 0.17 | 3.85 | 9 | 56.37% | 77.17% | 88.06% | 97,408 | 11.94% |
| **N** | 10 | 82 | 60 | 22 | 0 | 748,404 | 25.690 | 29,132.1 | 1.10 | 0.80 | 0.29 | 3.19 | 17 | 61.95% | 88.55% | 97.25% | 20,610 | 2.75% |
| **P/N** | 21 | 101 | 68 | 33 | 0 | 889,334 | 46.717 | 19,036.6 | 1.14 | 0.76 | 0.37 | 2.16 | 18 | 69.46% | 80.41% | 89.43% | 93,994 | 10.57% |
| **P/S** | 20 | 54 | 30 | 24 | 0 | 697,199 | 25.191 | 27,676.5 | 0.77 | 0.43 | 0.34 | 2.14 | 8 | 70.52% | 96.81% | 100.00% | 0 | 0.00% |
| **R/C** | 11 | 105 | 76 | 29 | 0 | 658,839 | 48.028 | 13,717.8 | 1.59 | 1.15 | 0.44 | 2.19 | 21 | 80.86% | 88.88% | 91.67% | 54,862 | 8.33% |
| **R/N** | 15 | 36 | 28 | 8 | 0 | 353,038 | 14.179 | 24,898.7 | 1.02 | 0.79 | 0.23 | 2.54 | 13 | 84.49% | 99.23% | 100.00% | 0 | 0.00% |
| **R/S** | 22 | 63 | 44 | 19 | 0 | 588,270 | 18.313 | 32,123.1 | 1.07 | 0.75 | 0.32 | 3.44 | 16 | 88.96% | 100.00% | 100.00% | 0 | 0.00% |
| **S** | 12 | 66 | 46 | 19 | 1 | 926,641 | 29.752 | 31,145.5 | 0.71 | 0.50 | 0.21 | 2.22 | 6 | 61.83% | 91.29% | 99.08% | 8,558 | 0.92% |
| **T** | 13 | 77 | 57 | 20 | 0 | 562,841 | 42.875 | 13,127.5 | 1.37 | 1.01 | 0.36 | 1.80 | 19 | 69.02% | 85.42% | 99.08% | 5,201 | 0.92% |
| **Total** | — | **1,401** | **920** | **457** | **24** | **13,383,306** | **458.284** | **29,203.1** | **1.05** | **0.69** | **0.34** | **3.06** | — | **72.38%** | **91.82%** | **97.14%** | **382,942** | **2.86%** |

---

## 18. Ward Priority Analysis

### 18.1 Top Five Geographical Priority Wards (Population Beyond 2 km)

| Priority Rank | Ward | Population Beyond 2 km | Percentage Beyond 2 km |
|---:|---|---:|---:|
| 1 | **M/W** | 97,408 | 11.94% |
| 2 | **P/N** | 93,994 | 10.57% |
| 3 | **M/E** | 93,843 | 10.38% |
| 4 | **R/C** | 54,862 | 8.33% |
| 5 | **N** | 20,610 | 2.75% |

### 18.2 Five Lowest Healthcare Availability Wards (`fac_10k`)

| Access Rank | Ward | Facilities | Facilities per 10,000 Residents |
|---:|---|---:|---:|
| 1 | **M/E** | 38 | 0.42 |
| 2 | **C** | 4 | 0.48 |
| 3 | **G/S** | 23 | 0.65 |
| 4 | **H/E** | 34 | 0.66 |
| 5 | **L** | 51 | 0.70 |

### 18.3 Dual-Indicator Focus: `M/E` Ward
**`M/E` ward** is uniquely prominent across both analytical dimensions:
- **Lowest population-adjusted availability** (`0.42` candidates/10k; `access_rank = 1`), lowest hospital availability (`0.23`/10k), and lowest spatial density (`1.15` facilities/km²).
- **Third-largest population beyond 2 km** (`93,843`; `10.38%`) and lowest 500 m proximity (`54.53%`).

This convergence makes **`M/E` ward a strong candidate for further investigation**—specifically field verification, official BMC registry cross-checking, and built-up land-use masking—rather than definitive proof of inadequate healthcare capacity or actual deprivation.

Conversely, **`C`** (`0.48`/10k) and **`G/S`** (`0.65`/10k) exhibit low per-capita counts despite compact footprints and `100.00%` 2 km coverage, illustrating why **availability ratios and spatial proximity must always be interpreted together**.

---

## 19. Cartographic Outputs

Four print layouts were exported as PDFs in `Maps\` (no PNG exports are present). Each PDF was visually inspected, with `Map_03` and `Map_04` additionally rendered at 150 dpi and cropped to inspect ward labeling:

1. **[`Map_01_Healthcare_Distribution.pdf`](../Maps/Map_01_Healthcare_Distribution.pdf)** — *"Healthcare Facility Administration — Mumbai Administrative Wards"*
   - Displays `Hospital (920)`, `Clinics (457)`, and 24 wards with scale bar, north arrow, `EPSG:32643`, OSM/BMC attribution, and unresolved-record note.
   - *Critique:* Title reads *"Administration"* instead of *"Distribution"*; singular *"Hospital"* vs. plural *"Clinics"*; oversized north arrow; lacks ward labels, basemap, and coordinate grid.
2. **[`Map_02_Healthcare_Availability.pdf`](../Maps/Map_02_Healthcare_Availability.pdf)** — *"Population-Adjusted Healthcare Distribution Across Mumbai Wards"*
   - 5-class Red→Green choropleth (`0.42–0.71`, `0.71–0.88`, `0.88–1.06`, `1.06–1.45`, `1.45–2.09`) overlaid with 1,377 facility points.
   - *Critique:* Legend omits units (`facilities per 10,000 residents`); point clutter obscures dense central/southern wards; lacks ward labels.
3. **[`Map_03_Healthcare_Accessibility.pdf`](../Maps/Map_03_Healthcare_Accessibility.pdf)** — *"Estimated Population Within 2 km of Healthcare Facilities"*
   - 5-class Equal Interval choropleth of `p2000_sum` (`83,243–977,435`) with coverage `%` labels.
   - *Critique:* Red→Green ramp on raw population counts visually penalizes small 100%-covered wards (`C`, `B`) while coloring `M/E` (89.6% covered) dark green; upward multiline label shift pushes ward names (`R/S`, `P/S`, `S`, `R/C`) into adjacent polygons; 5 labels (`C`, `E`, `F/N`, `H/E`, `L`) suppressed; copy-pasted note from `Map_01`.
4. **[`Map_04_Underserved_Wards.pdf`](../Maps/Map_04_Underserved_Wards.pdf)** — *"Healthcare Accessibility Priority Analysis"*
   - 4-class choropleth of `unserved_pct` (`0–0`, `0–0.95`, `0.95–8.33`, `8.33–11.94`).
   - *Critique:* Polygon colors accurately match the data, **but** upward label shift places `R/S` inside red-orange `R/C`, `P/S` inside crimson `P/N`, and `R/N` outside the boundary; dark text on crimson wards (`M/E`, `M/W`, `P/N`) has low contrast; 4 labels (`C`, `F/S`, `G/N`, `K/E`) suppressed; overlapping legend bounds (`0–0` / `0–0.95`) lack `%`; copy-pasted note from `Map_01`.

---

## 20. Data Quality Assurance

Full QA matrix, error register (`ERR-01` to `ERR-09`), and check-by-check evidence are documented in [`Data_Quality_Assurance_Report.md`](Data_Quality_Assurance_Report.md). Summary verification metrics:

- Ward geometry errors: **`0`** (all 56 vector layers valid)
- Administrative wards / unique IDs: **`24` / `24`**
- Missing ward attributes in final GeoPackage: **`0`** nulls across 17 fields
- Ward coverage inconsistencies / monotonicity violations: **`0`**
- Aggregate ward facility count / PIP mismatches: **`1,401` / `0`**
- Successful `gid` population coverage joins: **`24 / 24`**
- Ward topology overlap: **`1`** negligible (`H/E`–`K/E`, **`4.7963 × 10⁻⁸ m²`**)
- Ward topology gaps: **`3`** sliver holes (**`0.0335 m²`** re-verified; **`~2.2221 m²`** in prior notes — discrepancy transparently noted)
- Unresolved healthcare classifications: **`24`** (`22` Unclassified + `2` Review)

---

## 21. Limitations

1. **OSM Completeness & Accuracy:** OpenStreetMap healthcare data is crowdsourced and may be incomplete, outdated, or mis-tagged (e.g., 3 `Cruelty Free Cosmetics` records identified in QA).
2. **No Independent Field Verification:** Healthcare candidates have not been verified on the ground or reconciled with official BMC / state health registries.
3. **Modelled Population Estimates:** WorldPop 2020 provides modelled counts rather than direct census enumeration.
4. **Temporal Mismatch:** WorldPop reflects a 2020 baseline, whereas OSM extracts reflect crowdsourced edits at the time of download.
5. **Straight-Line Distance Assumption:** Euclidean buffers do not represent road-network travel distances, traffic congestion, public transit, elevation, or barriers (rail lines, highways, creeks).
6. **Service Capacity & Quality Excluded:** Bed counts, physician staffing, specialty type, opening hours, emergency readiness, affordability, and care quality were not evaluated.
7. **Unresolved & Gate Records:** 24 unresolved records (including 16 hospital gate nodes and 2 conflicting-tag `Review` records) remain in ward totals and derived buffers.
8. **Raster Boundary-Cell Effects:** ~100 m WorldPop pixels intersecting ward or buffer boundaries may introduce minor inclusion/exclusion rounding at edges.
9. **Project-Defined Priority Categories:** Rankings reflect analytical thresholds created for this study—not official healthcare adequacy or deprivation standards.
10. **Missing Reproducibility Artifacts:** The original `.qgz`, `.py` scripts, raw QuickOSM downloads, and `QA_Report\` exports are not archived in `C:\Mumbai_Healthcare_Access`.

---

## 22. Recommendations

1. **Ground-Truth & Registry Reconciliation:** Cross-check `Mumbai_Healthcare_Inside.gpkg` (starting with `M/E`, `M/W`, `P/N`, and `R/C`) against official BMC health-post, dispensary, and hospital registries.
2. **Clean Flagged Data Issues:** Remove the 3 `Cruelty Free Cosmetics` nodes, classify or strip the 16 hospital gate nodes, cast `hosp_10k` to `Real`, and physically persist `cov_500`, `cov_1000`, `cov_2000`, `unserved_2km`, `unserved_pct`, and `priority_rank` into the final GeoPackage.
3. **Overlay Land-Use / Built-Up Masks:** Exclude non-residential areas (forests, Sanjay Gandhi National Park fringes, mangroves, salt pans, industrial ports) to evaluate true populated gaps.
4. **Cartographic Revisions:** Re-export all four PDF maps (plus 300 dpi PNG previews) after fixing upward label offsets, contrast on dark crimson, legend units, `Map_03` color semantics, `Map_01` title wording, and copy-pasted notes.
5. **Version-Control Reproducibility:** Commit the `.qgz` project file, standalone PyQGIS scripts, QuickOSM query parameters, and exported QA logs alongside the documentation.

---

## 23. Future Scope

- **Network-Based Accessibility:** Compute walking (5/10/15 min) and driving isochrones via OSM road networks, OpenRouteService, or QGIS Network Analysis.
- **2SFCA / E2SFCA Gravity Modelling:** Incorporate facility capacity (beds, doctors) and distance-decay functions to model supply-demand competition across ward boundaries.
- **Facility-Tier Stratification:** Separate primary clinics, maternity homes, tertiary hospitals, and emergency trauma centers.
- **Interactive Web Mapping:** Publish cleaned layers and ward dashboards via Leaflet, MapLibre, or QGIS2Web (with appropriate data licensing verification).

---

## 24. Conclusion

This study demonstrates how a disciplined, QA-first geospatial workflow transforms crowdsourced OpenStreetMap facility records and gridded WorldPop 2020 estimates into a transparent, internally consistent assessment of Mumbai ward healthcare proximity. While citywide straight-line proximity is high (**97.14%** within 2 km), **382,942** modelled residents fall beyond 2 km—concentrated in **`M/W`**, **`P/N`**, **`M/E`**, **`R/C`**, and **`N`**—and **`M/E` ward** emerges as the clearest candidate for further empirical investigation. Transparently documenting data anomalies, schema quirks, missing artifacts, and methodological boundaries ensures the analysis remains credible, auditable, and ready for portfolio review.

---

## 25. References

1. **OpenStreetMap Contributors.** OpenStreetMap database (`amenity=hospital`, `amenity=clinic`, `healthcare=hospital`, `healthcare=clinic`). Licensed under ODbL 1.0. https://www.openstreetmap.org/copyright
2. **WorldPop** (School of Geography and Environmental Science, University of Southampton). *India 2020 Constrained, UN-adjusted Population Counts (100 m / 3 arc-sec)*. https://www.worldpop.org/
3. **QGIS Development Team.** *QGIS Geographic Information System (3.44.15-Solothurn LTR) Documentation*. https://docs.qgis.org/
4. **GDAL/OGR Contributors.** *GDAL 3.13.3 Geospatial Data Abstraction Library*. https://gdal.org/
5. **Brihanmumbai Municipal Corporation (BMC) Administrative Ward Boundaries.** Publicly available GitHub GeoJSON dataset (`Raw_Data\BMC_admin_wards.geojson`; exact upstream URL not recorded in project files).

---

## 26. Appendices

### Appendix A: Complete Duplicate-Exclusion Audit (`Healthcare_Duplicate_Audit.gpkg`, 26 Pairs)

| # | Pair ID A | Pair ID B | Name | Distance (m) | Disposition |
|---:|---|---|---|---:|---|
| 1 | `n7663961463` | `n10172914429` | Santrupti Hospital | 0.296 | Excluded (`id_b`) |
| 2 | `n7043029973` | `n10172914448` | Nayak Medicare - Chembur | 0.382 | Excluded (`id_b`) |
| 3 | `w353812549` | `n10170631384` | Mamta Maternity Home | 0.482 | Excluded (`id_b`) |
| 4 | `w820944092` | `n7663961456` | Nirmal Clinic | 1.498 | Excluded (`id_b`) |
| 5 | `n7051668008` | `w353785599` | Aniket Nursing Home | 1.511 | Excluded (`id_a`) |
| 6 | `n7086629018` | `w758756974` | Apex Hospital | 1.677 | Excluded (`id_a`) |
| 7 | `n3761192666` | `w372557902` | Medicity Hospital | 2.001 | Excluded (`id_a`) |
| 8 | `n3532124717` | `n10172914421` | fauziya hospital | 2.248 | Excluded (`id_b`) |
| 9 | `n7663961476` | `n10172914445` | Chandra Hospital | 2.573 | Excluded (`id_b`) |
| 10 | `n7663961403` | `n10172914444` | Chandra Maternity Hospital | 2.852 | Excluded (`id_b`) |
| 11 | `n7663833104` | `w354802397` | Radha Krishna Hospital | 2.860 | Excluded (`id_a`) |
| 12 | `n9215480148` | `n10172914423` | Bhabha Hospital | 2.979 | Excluded (`id_b`) |
| 13 | `n7663961479` | `n10172914427` | Prathamesh Hospital | 3.101 | Excluded (`id_b`) |
| 14 | `n7663961444` | `n10172914446` | Shiv Hospital | 3.293 | Excluded (`id_b`) |
| 15 | `n7086532370` | `n13088720350` | Goel Hospital | 3.801 | Excluded (`id_b`) |
| 16 | `n7663961454` | `n10172914425` | Alphine Life Solutions General Hospital | 4.312 | Excluded (`id_b`) |
| 17 | `n7068429401` | `w358845091` | Sai Jyot Hospital | 4.409 | Excluded (`id_a`) |
| 18 | `n8797197801` | `n10172914426` | Dalvi Nursing Home | 4.591 | Excluded (`id_b`) |
| 19 | `n7042990849` | `n7066505802` | L.C.Manek's Polyclinic and Nursing Home | 5.022 | Excluded (`id_b`) |
| 20 | `n7663961446` | `n10172914447` | RCF Hospital | 5.202 | Excluded (`id_b`) |
| 21 | `w353191630` | `n12350609084` | Dr Jignesh Manshibhai Gala Eye Clinic | 6.739 | Excluded (`id_b`) |
| 22 | `n10657792006` | `w353996240` | Ashwamedh Orthopaedic Hospital. | 10.314 | Retained (both) |
| 23 | `n1855265659` | `w921285425` | Bethany Hospital | 14.105 | Retained (both) |
| 24 | `n7663684035` | `n10172728624` | Om Hospital | 17.676 | Retained (both) |
| 25 | `n7206288300` | `w1311520615` | Dawood Multispeciality Nursing Home | 19.428 | Retained (both) |
| 26 | `n7073949831` | `n13377774440` | Kataria Eye Clinic | 25.205 | Retained (both) |

### Appendix B: Unresolved Records Inside Mumbai (`Mumbai_Unresolved.gpkg`, 24 Points)

- **`Review` (2):** `n7043146611` (*Disha Polyclinic and Nursing Home*), `n7047180160` (*Kamran Nursing Home*) — both `amenity=clinic | healthcare=hospital`.
- **`Unclassified` — Gate Nodes (16, null tags):** `n2449734759` (*Gate 2*), `n2449734760` (*Gate 1*), `n2449734777` (*Gate 3*), `n10242737058` (*Gate 4*), `n10938909755` (*Gate 6*), `n10938909756` (*Gate 7*), `n10956814255` (*Gate No 3*), `n10956814256` (*Gate No 4*), `n13507156225` (*Gate 1*), `n13507156228` (*Gate 2*), `n13507156229` (*Gate 3*), `n13507156234` (*Gate 4*), `n13851318881` (*Gate No 5*), `n13851318885` (*Gate No 6*), `n13851318893` (*Gate No 2*), `n14380518684` (*Gate No 1*).
- **`Unclassified` — Blank Nodes (6, null name & tags):** `n13371139950`, `n6784511276`, `n10785298037`, `n11017453070`, `n13506627041`, `n14429484192`.
- *Source layers:* `ah_point.gpkg` (`21`), `ac_point.gpkg` (`3`).

### Appendix C: Companion Documentation Index

- [`README.md`](../README.md) — Repository overview
- [`Data_Quality_Assurance_Report.md`](Data_Quality_Assurance_Report.md) — Standalone QA audit & matrix
- [`Data_Dictionary.md`](Data_Dictionary.md) — Complete schema & formula reference
- [`Reproducible_Workflow.md`](Reproducible_Workflow.md) — Step-by-step QGIS/PyQGIS guide
- [`Metadata_Catalog.md`](Metadata_Catalog.md) — Source & processed dataset inventory
- [`Results_Summary.md`](Results_Summary.md) — Executive KPI & ranking summary
- [`Portfolio_Summary.md`](Portfolio_Summary.md) — Recruiter-friendly case study
- [`Workflow_Diagram.md`](Workflow_Diagram.md) — Mermaid architecture & pipeline diagrams
- [`Project_File_Inventory.md`](Project_File_Inventory.md) — Complete file inventory & gap audit
