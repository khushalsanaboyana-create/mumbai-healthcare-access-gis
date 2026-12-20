# Data Dictionary

**Primary Analytical Dataset:** `Processed_Data\Mumbai_Final_Healthcare_Analysis.gpkg`  
**Layer Name:** `mumbai_final_healthcare_analysis`  
**Geometry Type:** `MULTIPOLYGON` (24 features, 1 per BMC administrative ward)  
**Coordinate Reference System:** WGS 84 / UTM Zone 43N (`EPSG:32643`)  
**Null Count Across All 17 Stored Fields:** `0`

> **Important Schema Audit Finding:**  
> `Mumbai_Final_Healthcare_Analysis.gpkg` physically stores **17 attribute fields**. Six additional analytical fields commonly referenced in project outputs (`cov_500`, `cov_1000`, `cov_2000`, `unserved_2km`, `unserved_pct`, and `priority_rank`) are **not physically stored** in this GeoPackage or in any other `.gpkg` in `Processed_Data\`. They are deterministically derived from `_sum`, `p500_sum`, `p1000_sum`, and `p2000_sum` (and appear to have been calculated dynamically via virtual fields or layout expressions in the unsaved QGIS project). Section 2 documents them clearly as *derived/virtual fields*.
>
> **Data Type Anomaly:** `hosp_10k` is physically stored as `String` (e.g., `'0.72'`) rather than `Real`, while `fac_10k` and `clinic_10k` are `Real`. In addition, `total_fac`, `hosp_count`, and `clinic_count` are stored as `Real` (e.g., `31.0`), whereas `other_count` is `Integer`. No dataset was modified to alter these types.

---

## 1. Physically Stored Fields in `Mumbai_Final_Healthcare_Analysis.gpkg` (17 Fields)

| # | Field Name | Stored Data Type | Description | Unit | Calculation Formula / Derivation | Source | Validation Rules | Example Value (`M/E` / `A`) |
|---:|---|---|---|---|---|---|---|---|
| 1 | `gid` | `Integer` | Unique administrative ward identifier (join key) | ID (integer) | Retained from source GeoJSON | `Raw_Data\BMC_admin_wards.geojson` | Not null; unique across 24 rows; range 1–24 | `16` (`M/E`), `1` (`A`) |
| 2 | `name` | `String` | Official BMC administrative ward code/name | Text code | Retained from source GeoJSON | `Raw_Data\BMC_admin_wards.geojson` | Not null; unique across 24 rows | `'M/E'`, `'A'` |
| 3 | `total_fac` | `Real` *(integer semantics)* | Total cleaned OSM healthcare candidates inside ward (including `Hospital`, `Clinic`, `Review`, `Unclassified`) | Facilities | Point-in-polygon count of `Mumbai_Healthcare_Inside.gpkg` | `Mumbai_Ward_Facility_Stats.gpkg` | Not null; ≥ 0; equals `hosp_count + clinic_count + other_count`; sum = `1,401` | `38.0` (`M/E`), `31.0` (`A`) |
| 4 | `hosp_count` | `Real` *(integer semantics)* | Classified `Hospital` candidates inside ward | Facilities | Point-in-polygon count of `Mumbai_Hospital.gpkg` | `Mumbai_Ward_Facility_Stats.gpkg` | Not null; ≥ 0; sum = `920` | `21.0` (`M/E`), `22.0` (`A`) |
| 5 | `clinic_count` | `Real` *(integer semantics)* | Classified `Clinic` candidates inside ward | Facilities | Point-in-polygon count of `Mumbai_Clinic.gpkg` | `Mumbai_Ward_Facility_Stats.gpkg` | Not null; ≥ 0; sum = `457` | `16.0` (`M/E`), `9.0` (`A`) |
| 6 | `other_count` | `Integer` | Unresolved healthcare candidates inside ward (`Unclassified` + `Review`) | Facilities | Point-in-polygon count of `Mumbai_Unresolved.gpkg` | `Mumbai_Ward_Facility_Stats.gpkg` | Not null; ≥ 0; sum = `24` (22 `Unclassified` + 2 `Review`) | `1` (`M/E`), `0` (`A`) |
| 7 | `_sum` | `Real` | Estimated total ward population from WorldPop 2020 raster | Residents | Zonal Statistics (`SUM`) of `Mumbai_2020_population.tif` within ward | WorldPop 2020 (`EPSG:4326`) | Not null; > 0; sum = `13,383,305.96` | `904480.2923` (`M/E`), `307236.7731` (`A`) |
| 8 | `area_km2` | `Real` | Planar polygon area of administrative ward in `EPSG:32643` | km² | `round(area($geometry) / 1e6, 3)` | `Mumbai_Ward_UTM43.gpkg` | Not null; > 0; sum = `458.284` (geom: `458.2849`) | `33.082` (`M/E`), `11.209` (`A`) |
| 9 | `pop_density` | `Real` | Estimated gross ward population density | residents/km² | `round(_sum / area_km2, 2)` | Calculated from `_sum`, `area_km2` | Not null; > 0; matches formula ±0.01 | `27340.56` (`M/E`), `27409.83` (`A`) |
| 10 | `fac_10k` | `Real` | Total healthcare candidates per 10,000 estimated residents | facilities / 10,000 residents | `round((total_fac / _sum) * 10000, 2)` | Calculated from `total_fac`, `_sum` | Not null; > 0; range `0.42`–`2.09`; matches formula ±0.01 | `0.42` (`M/E`), `1.01` (`A`) |
| 11 | `hosp_10k` | `String` ⚠️ | Classified hospitals per 10,000 estimated residents (**stored as text**) | facilities / 10,000 residents | `round((hosp_count / _sum) * 10000, 2)` | Calculated from `hosp_count`, `_sum` | Not null; parses cleanly as float; matches formula ±0.01 | `'0.23'` (`M/E`), `'0.72'` (`A`) |
| 12 | `clinic_10k` | `Real` | Classified clinics per 10,000 estimated residents | facilities / 10,000 residents | `round((clinic_count / _sum) * 10000, 2)` | Calculated from `clinic_count`, `_sum` | Not null; ≥ 0; matches formula ±0.01 | `0.18` (`M/E`), `0.29` (`A`) |
| 13 | `fac_density` | `Real` | Spatial density of healthcare candidates per square kilometre | facilities/km² | `round(total_fac / area_km2, 2)` | Calculated from `total_fac`, `area_km2` | Not null; > 0; matches formula ±0.01 | `1.15` (`M/E`), `2.77` (`A`) |
| 14 | `access_rank` | `Integer` | Ordinal rank of `fac_10k` in ascending order (`1` = lowest availability) | Rank (1–24) | `RANK(fac_10k ASC)` across 24 wards | Calculated from `fac_10k` | Not null; unique integers 1–24; `1 = M/E`, `24 = H/W` | `1` (`M/E`), `12` (`A`) |
| 15 | `p500_sum` | `Real` | Estimated ward population inside dissolved 500 m healthcare buffer | Residents | Zonal Statistics (`SUM`) on `Ward_Coverage_500m.gpkg` | `Ward_pop_Coverage_500.gpkg` (joined on `gid`) | Not null; `0 ≤ p500_sum ≤ p1000_sum`; sum = `9,686,409.62` | `493232.1994` (`M/E`), `233680.92` (`A`) |
| 16 | `p1000_sum` | `Real` | Estimated ward population inside dissolved 1 km healthcare buffer | Residents | Zonal Statistics (`SUM`) on `Ward_Coverage_1km.gpkg` | `Ward_pop_Coverage_1km.gpkg` (joined on `gid`) | Not null; `p500_sum ≤ p1000_sum ≤ p2000_sum`; sum = `12,288,743.34` | `697874.4504` (`M/E`), `306206.6283` (`A`) |
| 17 | `p2000_sum` | `Real` | Estimated ward population inside dissolved 2 km healthcare buffer | Residents | Zonal Statistics (`SUM`) on `Ward_Coverage_2km.gpkg` | `Ward_pop_Coverage_2km.gpkg` (joined on `gid`) | Not null; `p1000_sum ≤ p2000_sum ≤ _sum`; sum = `13,000,364.39` | `810637.4289` (`M/E`), `307236.7731` (`A`) |

---

## 2. Derived / Virtual Fields (Not Physically Stored in Final GeoPackage)

These six fields are documented in the project workflow and rendered on `Maps\Map_03_Healthcare_Accessibility.pdf` / `Maps\Map_04_Underserved_Wards.pdf`, but do not exist as columns inside `Mumbai_Final_Healthcare_Analysis.gpkg`.

| Field Name | Expected Type | Description | Unit | Formula | Validation Rules | Example Value (`M/W` / `M/E`) |
|---|---|---|---|---|---|---|
| `cov_500` | `Real` | Percentage of ward population within 500 m | `%` | `(p500_sum / _sum) * 100` | `0 ≤ cov_500 ≤ cov_1000 ≤ 100` | `56.37%` (`M/W`), `54.53%` (`M/E`) |
| `cov_1000` | `Real` | Percentage of ward population within 1 km | `%` | `(p1000_sum / _sum) * 100` | `cov_500 ≤ cov_1000 ≤ cov_2000 ≤ 100` | `77.17%` (`M/W`), `77.16%` (`M/E`) |
| `cov_2000` | `Real` | Percentage of ward population within 2 km | `%` | `(p2000_sum / _sum) * 100` | `cov_1000 ≤ cov_2000 ≤ 100` | `88.06%` (`M/W`), `89.62%` (`M/E`) |
| `unserved_2km` | `Real` | Estimated ward population located > 2 km from any candidate | Residents | `_sum - p2000_sum` | `≥ 0`; sum = `382,941.57` | `97,407.79` (`M/W`), `93,842.86` (`M/E`) |
| `unserved_pct` | `Real` | Percentage of ward population located > 2 km from any candidate | `%` | `((_sum - p2000_sum) / _sum) * 100` | `0 ≤ unserved_pct ≤ 100`; equals `100 - cov_2000` | `11.94%` (`M/W`), `10.38%` (`M/E`) |
| `priority_rank` | `Integer` | Analytical priority rank based on `unserved_2km` descending (tie-break rule undocumented for the 16 wards with `0` beyond 2 km) | Rank (1–24) | `RANK(unserved_2km DESC)` | `1 = M/W`, `2 = P/N`, `3 = M/E`, `4 = R/C`, `5 = N` | `1` (`M/W`), `3` (`M/E`) |

---

## 3. Stored-vs-Recomputed Consistency Audit

Every stored indicator across all 24 wards was independently recomputed in Python/PyQGIS from the base fields (`_sum`, `area_km2`, `total_fac`, `hosp_count`, `clinic_count`, `other_count`, `p500_sum`, `p1000_sum`, `p2000_sum`) and cross-checked against spatial point-in-polygon counts and `Ward_pop_Coverage_*.gpkg`:

| Validation Check | Tolerance | Discrepancies Found | Result |
|---|---:|---:|---|
| `area_km2` vs. polygon geometry area / 10⁶ | ±0.01 km² | 0 | PASS |
| `pop_density` vs. `_sum / area_km2` | ±0.05 /km² | 0 | PASS |
| `fac_10k` vs. `(total_fac / _sum) × 10,000` | ±0.01 | 0 | PASS |
| `float(hosp_10k)` vs. `(hosp_count / _sum) × 10,000` | ±0.01 | 0 | PASS (type warning: stored as `String`) |
| `clinic_10k` vs. `(clinic_count / _sum) × 10,000` | ±0.01 | 0 | PASS |
| `fac_density` vs. `total_fac / area_km2` | ±0.01 | 0 | PASS |
| `total_fac == hosp_count + clinic_count + other_count` | exact | 0 | PASS |
| Point-in-polygon counts vs. stored counts (`Mumbai_Healthcare_Inside`, `Hospital`, `Clinic`, `Unresolved`) | exact | 0 | PASS |
| `access_rank` order vs. ascending `fac_10k` | exact | 0 | PASS |
| `p500_sum`, `p1000_sum`, `p2000_sum` vs. `Ward_pop_Coverage_*.gpkg` | ±0.001 | 0 | PASS |
| Monotonicity: `p500_sum ≤ p1000_sum ≤ p2000_sum ≤ _sum` | ±1e-6 | 0 | PASS |

---

## 4. Key Custom Fields in Intermediate Healthcare Point Layers

| Field Name | First Appears In | Type | Description | Distinct Values (Example / Count) |
|---|---|---|---|---|
| `full_id` | QuickOSM inputs | `String` | Unique OSM element identifier (`n`=node, `w`=way, `r`=relation + ID) | Deduplication key (`3,101 → 2,204` unique) |
| `osm_id` / `osm_type` | QuickOSM inputs | `String` | Raw OSM numeric ID and element type | `node`, `way`, `relation` |
| `amenity` / `healthcare` | QuickOSM inputs | `String` | Primary OSM classification tags | `hospital`, `clinic`, `centre`, `laboratory`, `None` |
| `path` | `Mumbai_Layer_Merged.gpkg` | `String` | Source GeoPackage path injected by QGIS Merge Vector Layers | 8 source paths (`ac_point`, `ah_point`, `hc_point`, `hh_point`, `*_converted`) |
| `facility_type` | `Healthcare_Unique_OSM.gpkg` | `String` | Project-assigned facility classification | Inside Mumbai: `Hospital` (920), `Clinic` (457), `Unclassified` (22), `Review` (2) |
| `facility_name` | `healthcare_human.gpkg` | `String` | Display name with fallback to alternate tags or `'Unnamed Facility'` | 30 unnamed fell back to `'Unnamed Facility'`; 23 recovered from alternate OSM tags |
| `name_norms` / `name_norm` | `healthcare_human.gpkg` | `String` | Lowercased, stripped alphanumeric normalized name for duplicate matching | e.g., `'santruptihospital'` |
| `dup_status` | `healthcare_human.gpkg` | `String` | Manual/audit duplicate review disposition | `'Retain'` (2,180), `'Probable Duplicate'` (21) |
| `near_full_id`, `near_facility_type`, `near_facility_name`, `near_name_norm` | `Healthcare_Spatial_Duplicates.gpkg` | `String` | Attributes of nearest neighboring healthcare candidate | Used during 50 m proximity audit |
| `id_a`, `id_b`, `name`, `distance_m` | `Healthcare_Duplicate_Audit.gpkg` | `String` / `Real` | Candidate duplicate pair IDs, display name, and Euclidean separation (m) | 26 pairs (`0.296 m`–`25.205 m`) |
