# Data Quality Assurance Report

**Project Title:** Healthcare Access Analysis for Mumbai Wards, with Data Validation  
**Audit Date:** 2026-12-20  
**Target Environment:** QGIS 3.44.15-Solothurn | GDAL 3.13.3 | GEOS 3.15.0-CAPI-1.21.0 | PROJ 9.8 | Python 3.12.15 *(project notes record Python 3.12.14 / PROJ 9.8.1)*  
**Primary Dataset Audited:** `Processed_Data\Mumbai_Final_Healthcare_Analysis.gpkg` (plus all 54 supporting GeoPackages, 1 raw GeoJSON, 2 GeoTIFFs, and 4 PDF map exports)

---

## 1. Executive QA Summary

The spatial dataset pipeline demonstrates strong **internal data consistency**: all 56 vector datasets contain zero invalid geometries, all 24 wards retain unique identifiers (`gid` and `name`), all 1,401 mapped healthcare candidates inside Mumbai reconcile exactly to ward-level counts and facility classes (`920 + 457 + 22 + 2 = 1,401`), all 24/24 population coverage joins match their source layers without null values, and every stored ratio matches independent recalculation.

However, the forensic audit also documented **accepted source limitations, minor schema/cartographic defects, and previously unflagged upstream OSM anomalies**:
1. **Topology anomalies** in original BMC ward boundaries are microscopically small (`4.7963 × 10⁻⁸ m²` overlap between `H/E` and `K/E`; 3 interior holes re-verified at `0.0335 m²` combined area vs. `~2.2221 m²` stated in prior execution notes — discrepancy transparently recorded).
2. **24 unresolved healthcare records** remain inside Mumbai (`2` conflicting-tag `Review` records + `22` untagged `Unclassified` records, **16 of which are hospital/campus gate nodes**), and all 24 are included in the 500 m / 1 km / 2 km accessibility buffers.
3. **3 apparent OSM mis-tagged/spam nodes** (`Cruelty Free Cosmetics` / `cruelty free cosmetics`) are present inside `Mumbai_Healthcare_Inside.gpkg` (2 tagged `hospital`, 1 tagged `clinic`).
4. **Schema typing issue:** `hosp_10k` is stored as `String` rather than `Real`; 6 derived fields (`cov_500`, `cov_1000`, `cov_2000`, `unserved_2km`, `unserved_pct`, `priority_rank`) are not physically persisted in `Mumbai_Final_Healthcare_Analysis.gpkg`.
5. **Cartographic issues:** `Map_03` and `Map_04` exhibit upward multiline label shifts (e.g., `R/S` floats inside `R/C`), suppressed labels in small wards, missing legend units, and copy-pasted notes.
6. **Missing reproducibility artifacts:** `.qgz` project file, standalone `.py` scripts, raw QuickOSM downloads, and `QA_Report\` / `QGIS_Report\` contents are absent from `C:\Mumbai_Healthcare_Access`.

**Overall Internal Technical QA Verdict:** **PASS WITH WARNINGS & ACCEPTED LIMITATIONS** (internally consistent and suitable for exploratory geospatial portfolio analysis; **not** independently field-verified for operational healthcare planning).

---

## 2. Validation Objectives & Quality Dimensions

This QA audit explicitly distinguishes four dimensions of spatial data quality:

| Dimension | Definition | Scope Verified Here |
|---|---|---|
| **Internal Data Consistency** | Logical, mathematical, referential, topological, and schema agreement across project datasets | **Fully verified** via GDAL/OGR, PyQGIS, and SQLite audit |
| **Positional Accuracy** | Agreement between mapped coordinates and true ground locations (RMSE against ground control/cadastral survey) | **Not verified** (no authoritative ground-truth coordinates available) |
| **Completeness** | Degree to which all real-world hospitals/clinics and residents are represented | **Accepted limitation** (OSM is crowdsourced; WorldPop is modelled) |
| **Independent Real-World Validation** | Field verification, licensing confirmation, bed/staffing capacity, and official BMC/state health registry reconciliation | **Not performed** (out of scope for desk-based geospatial project) |

---

## 3. Master QA Validation Matrix

| Check ID | Dataset | Validation Method | Expected Result | Actual Result | Status | Corrective Action | Evidence |
|---|---|---|---|---|---|---|---|
| QA-01 | All 55 `.gpkg` files | GDAL/OGR SRS inspection | Projected metric CRS `EPSG:32643` | All 55 use `EPSG:32643` | PASS | None required | `Processed_Data\*.gpkg` |
| QA-02 | `ind_ppp_2020_UNadj_constrained.tif`, `Mumbai_2020_population.tif` | GDAL SRS & pixel size audit | Retained in `EPSG:4326` (no resampling) | Both `EPSG:4326`, pixel `0.00083333°` | PASS | None required | `Raw_Data\*.tif` |
| QA-03 | `BMC_admin_wards.geojson` | OGR CRS inspection | Geographic source CRS `EPSG:4326` | `EPSG:4326`, 24 MultiPolygons | PASS | Reprojected to `Mumbai_Ward_UTM43.gpkg` | `Raw_Data\BMC_admin_wards.geojson` |
| QA-04 | All 56 vector layers | OGR `IsValid()` & PyQGIS `isGeosValid()` | 0 invalid or null geometries | 0 invalid, 0 null across all 56 layers | PASS | None required | Direct OGR/PyQGIS audit |
| QA-05 | `Mumbai_Ward_UTM43.gpkg` | Pairwise intersection area check (`area > 0`) | 0 overlaps | 1 negligible overlap (`H/E`–`K/E`): `4.7963 × 10⁻⁸ m²` (PyQGIS) / `4.9011 × 10⁻⁸ m²` (OGR) | ACCEPTED LIMITATION | Original ward boundaries preserved unmodified | PyQGIS pairwise check |
| QA-06 | `Mumbai_Ward_UTM43.gpkg` & reprojected `BMC_admin_wards.geojson` | `unaryUnion` interior ring extraction | 0 gaps | 3 interior holes, combined `0.03350321 m²` (`K/W`–`K/E`: `0.032959`, `0.000545`; `H/E`–`K/E`: `2.468 × 10⁻⁸ m²`). Prior note stated `~2.2221 m²` | WARNING | Preserve original boundaries; document discrepancy between `0.0335 m²` and `~2.2221 m²` | PyQGIS `unaryUnion` check; `QA_Report\` empty |
| QA-07 | `Mumbai_Ward_UTM43.gpkg` | Uniqueness & completeness of ward IDs | 24 wards, 24 unique `gid`, 24 unique `name` | 24 wards, 24 unique `gid`, 24 unique `name` | PASS | None required | Attribute audit |
| QA-08 | `Mumbai_Layer_Merged.gpkg` → `Healthcare_Unique_OSM.gpkg` | Duplicate `full_id` count | Remove exact duplicate OSM IDs | 3,101 → 2,204 (897 `full_id` pairs, each multiplicity 2) | PASS | None required | `full_id` counter verification |
| QA-09 | `Healthcare_Unique_OSM.gpkg` → `healthcare_human.gpkg` | Record-diff check | Exclude veterinary facilities | 3 excluded: `n11691635521`, `n14100306507`, `n2370228416` | PASS | Excluded from human analysis | ID diff audit |
| QA-10 | `Healthcare_Unique_OSM.gpkg` → `healthcare_human.gpkg` | `facility_type` diff audit | Document reclassification changes | 2 `Review` reclassified to `Hospital`: `n7045255055` (*Mahavir Medical Research Centre*), `n7207893889` (*Tibbia Hospital*) | PASS | Documented explicitly | Attribute diff audit |
| QA-11 | `Healthcare_Duplicate_Audit.gpkg` & `Healthcare_Cleaned.gpkg` | Verify excluded vs. retained pairs | 50 m threshold manual review | 26 pairs (`0.296–25.205 m`): 21 excluded (`≤ 6.739 m`; 18 inside Mumbai, 3 outside); 5 retained (`10.314–25.205 m`) | PASS | Verified `2,201 − 21 = 2,180` | `Healthcare_Duplicate_Audit.gpkg` |
| QA-12 | `Mumbai_Healthcare_Inside.gpkg` | Spatial clip + class reconciliation | Mutually exclusive sum = `1,401` | `Hospital` (920) + `Clinic` (457) + `Unclassified` (22) + `Review` (2) = `1,401` (0 overlap, 0 missing) | PASS | None required | Set union/intersection check |
| QA-13 | `Mumbai_Unresolved.gpkg` | Tag & source inspection | Understand unresolved records | 2 `Review` (`amenity=clinic \| healthcare=hospital`), 16 hospital gate nodes, 6 blank nodes (`ah_point`: 21, `ac_point`: 3) | ACCEPTED LIMITATION | Retained for audit transparency; note impact on buffers | `Mumbai_Unresolved.gpkg` |
| QA-14 | `Mumbai_Healthcare_Inside.gpkg` | Semantic name check | No obvious non-healthcare OSM tags | 3 records named `Cruelty Free Cosmetics` / `cruelty free cosmetics` (`n9655289898`, `n14144253668`, `n14144253669`) | WARNING | Flagged in error register without modifying dataset | Name substring scan |
| QA-15 | `Mumbai_Healthcare_Inside.gpkg` | Missing `name` audit | Quantify unnamed records | 53 blank `name` (30 fallback `'Unnamed Facility'`; 23 recovered from alternate tags); 85 blank in `Healthcare_Cleaned` | ACCEPTED LIMITATION | Documented; does not affect spatial counts or buffers | Attribute null/blank check |
| QA-16 | `Mumbai_Healthcare_access.gpkg` & `Healthcare_Buffer_*.gpkg` | External 2 km buffer & inclusion test | Buffer includes nearby out-of-city facilities | 1,504 total (1,401 inside + 103 in 2 km buffer). All 24 unresolved points lie at distance `0.0 m` inside all 3 buffers | WARNING | Flagged misleading copy-pasted note on Maps 03 & 04 | Buffer distance test |
| QA-17 | `Mumbai_Final_Healthcare_Analysis.gpkg` | Null count across all 17 fields | 0 nulls | 0 nulls across all 24 × 17 cells | PASS | None required | Field null audit |
| QA-18 | `Mumbai_Final_Healthcare_Analysis.gpkg` | Schema data type audit | Numeric indicators stored as numeric types | `hosp_10k` stored as `String`; `total_fac`/`hosp_count`/`clinic_count` stored as `Real` | WARNING | Flagged for future schema cleanup (cast to `Real`/`Integer`) | OGR field definitions |
| QA-19 | `Mumbai_Final_Healthcare_Analysis.gpkg` | Recompute derived fields vs. stored | 0 discrepancies within rounding | 0 discrepancies across `area_km2`, `pop_density`, `fac_10k`, `hosp_10k`, `clinic_10k`, `fac_density`, `access_rank` | PASS | None required | Recomputed check |
| QA-20 | `Mumbai_Final_Healthcare_Analysis.gpkg` | Independent point-in-polygon recount | Exact match to stored counts | 0 mismatches across all 24 wards (`total_fac=1,401`, `hosp=920`, `clinic=457`, `other=24`) | PASS | None required | PyQGIS/OGR PIP check |
| QA-21 | `Mumbai_Final_Healthcare_Analysis.gpkg` vs. `Ward_pop_Coverage_*.gpkg` | Join integrity verification | 24/24 wards joined on `gid` | 0 mismatches for `p500_sum`, `p1000_sum`, `p2000_sum` | PASS | Replaced empty manual joins (`Ward_Analysis_*`) | `gid`-keyed value comparison |
| QA-22 | `Mumbai_Final_Healthcare_Analysis.gpkg` | Coverage monotonicity & bounds | `p500 ≤ p1000 ≤ p2000 ≤ _sum` | 0 violations across all 24 wards | PASS | None required | Inequality check |
| QA-23 | `Mumbai_2020_population.tif` vs. `_sum` | Raster sum reconciliation | Zonal sum matches pixel-center ward mask | Pixel-center mask (39,540 px): `13,383,306.00`; Zonal `_sum`: `13,383,305.96` (diff `-0.04` float rounding). Whole bbox (46,449 px): `14,405,920.00` | PASS | Documented boundary/bbox distinction | NumPy raster mask check |
| QA-24 | `Ward_Analysis_{500M,1km,2km}.gpkg` | Row count audit | Confirm failed manual join artifacts | All 3 files have `n = 0` rows | ACCEPTED LIMITATION | Superseded by `gid` join in final GPKG | OGR feature counts |
| QA-25 | `Maps\Map_01`–`Map_04` (PDFs) | Visual & 150 dpi zoomed cartographic QA | Clear titles, units, labels, notes, contrast | Minor/moderate defects: `Map_01` title wording; `Map_02` point clutter & no units; `Map_03` Red→Green count ramp & label shifts; `Map_04` upward label shift (`R/S` inside `R/C`), low contrast on crimson, copy-pasted notes | WARNING | Documented recommendations in Section 7 | PDF visual & 150 dpi crop audit |
| QA-26 | Scripts, `.qgz`, `QA_Report\`, `QGIS_Report\` | Reproducibility artifact presence | Source scripts, `.qgz`, and QA logs present | Missing `.qgz`, `.py` scripts, raw OSM exports; `QA_Report\` & `QGIS_Report\` empty | NOT VERIFIED | Documented as missing evidence | Recursive directory audit |
| QA-27 | Real-world facility accuracy & completeness | Field / official registry comparison | Ground-truth accuracy | Not performed | NOT VERIFIED | Explicitly disclose desk-based scope | Project scope |

---

## 4. Detailed Topology Validation Findings

### 4.1 Overlap Check (`Mumbai_Ward_UTM43.gpkg`)
- **Count:** `1` overlapping ward pair (`H/E` and `K/E`).
- **Area:** `4.796311 × 10⁻⁸ m²` via PyQGIS `QgsGeometry.intersection()` (`4.901085 × 10⁻⁸ m²` via OGR/GEOS). Matches project execution record (`~4.7963 × 10⁻⁸ m²`).
- **Centroid (`EPSG:32643`):** `(274,797.00 E, 2,111,465.81 N)`.

### 4.2 Gap Check (`Mumbai_Ward_UTM43.gpkg`)
- **Count:** `3` interior sliver holes detected by both PyQGIS `QgsGeometry.unaryUnion` and OGR/GEOS `Union` (identical result on freshly reprojected `BMC_admin_wards.geojson`).
- **Individual Hole Areas (re-verified in `EPSG:32643`):**

| Hole | Touching Wards | Vertex Count | Centroid (`EPSG:32643`) | Re-verified Area (m²) |
|---:|---|---:|---|---:|
| 1 | `K/W`, `K/E` | 5 | `(273,666.61, 2,116,756.03)` | `0.03295866` |
| 2 | `K/W`, `K/E` | 9 | `(273,734.44, 2,117,230.02)` | `0.00054453` |
| 3 | `H/E`, `K/E` | 9 | `(274,816.15, 2,111,482.30)` | `2.468005 × 10⁻⁸` |
| **Total** | — | — | — | **`0.03350321 m²`** |

- **Discrepancy Note:** Project execution notes report a combined gap area of **`~2.2221 m²`**. Because `QA_Report\` and `QGIS_Report\` are empty and the `.qgz` project file is absent, the exact source of `2.2221 m²` cannot be confirmed (potentially a different topology/check-geometries algorithm, tolerance setting, or ellipsoidal/pre-reprojection area). Even at `2.2221 m²`, the anomaly equals **0.0000005%** of Mumbai's `458.28 km²` total area (`~458,284,893 m²`).

### 4.3 Rationale for Preserving Original Boundaries
- Both anomalies are **sub-square-centimetre to sub-square-metre digitization/floating-point slivers** representing `< 10⁻⁶` of total area.
- Auto-snapping or topology-repairing official-style administrative polygons introduces uncontrolled vertex displacement and breaks traceability to the source GeoJSON.
- Neither anomaly affects point-in-polygon facility counts (0 mismatches verified) nor ~100 m WorldPop raster zonal sums (difference `-0.04` residents across 13.38 million).

---

## 5. Before-and-After Cleaning & Validation Metrics

| Pipeline Stage | Dataset | Record Count | Δ Records | Notes |
|---|---|---:|---:|---|
| 1. Merged OSM extracts | `Mumbai_Layer_Merged.gpkg` | 3,101 | — | 2,744 nodes, 356 ways, 1 relation |
| 2. OSM `full_id` deduplication | `Healthcare_Unique_OSM.gpkg` | 2,204 | −897 | Removed exact duplicate `full_id` rows (897 pairs) |
| 3. Veterinary exclusion & review | `healthcare_human.gpkg` | 2,201 | −3 | 3 pet/vet records removed; 2 `Review` → `Hospital` |
| 4. Spatial deduplication (50 m) | `Healthcare_Cleaned.gpkg` | 2,180 | −21 | 21 pairs (`0.296–6.739 m`) excluded; 5 (`10.314–25.205 m`) kept |
| 5. Study area (2 km ext. buffer) | `Mumbai_Healthcare_access.gpkg` | 1,504 | −676 | Outside study buffer removed (+103 outside city retained for buffers) |
| 6. Mumbai city boundary clip | `Mumbai_Healthcare_Inside.gpkg` | 1,401 | −103 | 920 `Hospital`, 457 `Clinic`, 22 `Unclassified`, 2 `Review` |

### 5.1 Spatial Duplicate Audit Breakdown (`Healthcare_Duplicate_Audit.gpkg`)
- **Excluded (21 pairs, `0.296–6.739 m`):** *Santrupti Hospital* (0.296 m), *Nayak Medicare - Chembur* (0.382 m), *Mamta Maternity Home* (0.482 m), *Nirmal Clinic* (1.498 m), *Aniket Nursing Home* (1.511 m), *Apex Hospital* (1.677 m), *Medicity Hospital* (2.001 m), *fauziya hospital* (2.248 m), *Chandra Hospital* (2.573 m), *Chandra Maternity Hospital* (2.852 m), *Radha Krishna Hospital* (2.860 m), *Bhabha Hospital* (2.979 m), *Prathamesh Hospital* (3.101 m), *Shiv Hospital* (3.293 m), *Goel Hospital* (3.801 m), *Alphine Life Solutions General Hospital* (4.312 m), *Sai Jyot Hospital* (4.409 m), *Dalvi Nursing Home* (4.591 m), *L.C.Manek's Polyclinic and Nursing Home* (5.022 m), *RCF Hospital* (5.202 m), *Dr Jignesh Manshibhai Gala Eye Clinic* (6.739 m).
  - *Spatial split:* 18 excluded points inside Mumbai, 3 outside Mumbai.
- **Retained (5 pairs, `10.314–25.205 m`):** *Ashwamedh Orthopaedic Hospital.* (10.314 m), *Bethany Hospital* (14.105 m), *Om Hospital* (17.676 m), *Dawood Multispeciality Nursing Home* (19.428 m), *Kataria Eye Clinic* (25.205 m).

---

## 6. Error Register & Accepted Limitations

| ID | Category | Description | Severity | Disposition |
|---|---|---|---|---|
| ERR-01 | Semantic / OSM Tagging | 3 nodes named `Cruelty Free Cosmetics` / `cruelty free cosmetics` tagged as `amenity=clinic` or `hospital` inside Mumbai (`n9655289898`, `n14144253668`, `n14144253669`) | Medium | Open — flagged without modifying data; remove & re-run counts in v2 |
| ERR-02 | Classification | 16 of 22 `Unclassified` records are hospital entrance/gate nodes (`Gate 1`–`7`, `Gate No 1`–`6`) with null `amenity`/`healthcare`; 6 are blank untagged nodes | Medium | Open — retained in `Mumbai_Unresolved.gpkg` and accessibility buffers |
| ERR-03 | Classification Conflict | 2 `Review` records have `amenity=clinic` and `healthcare=hospital`: *Disha Polyclinic and Nursing Home* (`n7043146611`), *Kamran Nursing Home* (`n7047180160`) | Low | Accepted — excluded from classified point maps, retained in totals & buffers |
| ERR-04 | Schema Typing | `hosp_10k` stored as `String`; count fields (`total_fac`, `hosp_count`, `clinic_count`) stored as `Real` | Low | Open — cast cleanly in analysis; fix schema in v2 |
| ERR-05 | Missing Persistence | 6 derived fields (`cov_500`, `cov_1000`, `cov_2000`, `unserved_2km`, `unserved_pct`, `priority_rank`) not physically written to final GeoPackage | Medium | Open — persist to GeoPackage in v2 |
| ERR-06 | Topology Reporting | Gap area re-verified at `0.0335 m²` vs. `~2.2221 m²` in prior execution notes | Low | Accepted — both negligible (< 0.000001% of study area) |
| ERR-07 | Cartography | `Map_03` / `Map_04` upward label shift causes ward codes (`R/S`, `P/S`, `S`, `R/C`) to appear inside neighboring wards; suppressed labels; dark text on crimson; missing legend units; copy-pasted Map 01 note | Medium | Open — re-export layouts after fixing labeling & legends |
| ERR-08 | File Hygiene | 8 empty intermediate `.gpkg` layers, filename typo (`Healtcare_Distance_Matrix.gpkg`), misleading name (`Mumbai_Unclassified.gpkg` holds 1,377 *classified* points), clipped TIFF in `Raw_Data\` | Low | Open — archive intermediates in future cleanup |
| ERR-09 | Missing Evidence | Absent `.qgz`, `.py` scripts, raw QuickOSM downloads, and empty `QA_Report\` / `QGIS_Report\` | Medium | Open — commit scripts & `.qgz` for full reproducibility |

---

## 7. Cartographic QA Summary (PDF Print Layouts)

| Map | File | Confirmed Strengths | Identified Issues |
|---|---|---|---|
| Map 01 | `Maps\Map_01_Healthcare_Distribution.pdf` | Clean vector rendering, scale bar, north arrow, `EPSG:32643`, OSM/BMC attribution, unresolved-records note | Title reads *"Administration"* instead of *"Distribution"*; singular *"Hospital (920)"* vs. plural *"Clinics (457)"*; oversized north arrow; no ward labels or basemap/graticule |
| Map 02 | `Maps\Map_02_Healthcare_Availability.pdf` | Clear 5-class diverging choropleth matching `fac_10k` (`0.42–2.09`), WorldPop attribution | Legend lacks units (`facilities per 10,000 residents`); 1,377 overlapping point symbols obscure polygons in central/southern Mumbai; no ward labels |
| Map 03 | `Maps\Map_03_Healthcare_Accessibility.pdf` | Accurate `p2000_sum` Equal Interval classification (`83,243–977,435`) and coverage `%` labels | Red→Green ramp on raw count misleads on small 100%-covered wards (`C`, `B` red vs. `M/E` dark green); upward label shift; 5 suppressed labels (`C`, `E`, `F/N`, `H/E`, `L`); legend lacks units; copy-pasted Map 01 note |
| Map 04 | `Maps\Map_04_Underserved_Wards.pdf` | Polygon fills accurately match `unserved_pct` (`0–0`, `0–0.95`, `0.95–8.33`, `8.33–11.94`) | Upward label shift places `R/S` inside `R/C`, `P/S` inside `P/N`, `R/N` outside border; poor dark-text contrast on crimson wards (`M/E`, `M/W`, `P/N`); 4 suppressed labels (`C`, `F/S`, `G/N`, `K/E`); overlapping legend bounds & missing `%`; copy-pasted Map 01 note |

---

## 8. Final QA Assessment

The core spatial calculations, joins, deduplication counts, raster population sums, and ward rankings in `Mumbai_Final_Healthcare_Analysis.gpkg` are **internally accurate, complete (0 nulls), and reproducible from the saved intermediate layers**. Before publishing externally as a decision-support deliverable, the project should resolve `ERR-01` (3 cosmetics nodes), `ERR-02` (16 gate nodes), `ERR-04`/`ERR-05` (schema typing & persistence), `ERR-07` (cartographic layout polish), and `ERR-09` (archive `.qgz` and `.py` scripts).
