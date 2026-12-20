# Results Summary

**Project:** Healthcare Access Analysis for Mumbai Wards, with Data Validation  
**Study Area:** 24 BMC Administrative Wards (`458.28 km²`)  
**Primary Dataset:** `Processed_Data\Mumbai_Final_Healthcare_Analysis.gpkg`  
**CRS:** `EPSG:32643` (vectors) | `EPSG:4326` (WorldPop 2020 raster)

> **Interpretive Note:** All results measure **geographical proximity** and **population-adjusted counts of OpenStreetMap (OSM) healthcare candidates** relative to modelled WorldPop 2020 estimates. They do **not** establish proof of inadequate healthcare capacity, staffing, affordability, service quality, or actual healthcare deprivation.

---

## 1. Key Performance Indicators (KPIs)

| KPI | Verified Value | Source / Calculation |
|---|---:|---|
| Administrative wards analysed | **24** | `Mumbai_Ward_UTM43.gpkg` |
| Total ward area | **458.28 km²** | `EPSG:32643` planar area (`458.2849 km²` geom) |
| Estimated total population (2020, modelled) | **13,383,306** | Exact sum: `13,383,305.96` (`_sum`) |
| Gross citywide population density | **29,203 residents/km²** | `13,383,305.96 / 458.2849` |
| Original merged OSM healthcare records | **3,101** | `Mumbai_Layer_Merged.gpkg` |
| Cleaned healthcare candidates (region) | **2,180** | After −897 `full_id`, −3 vet, −21 spatial dup |
| Candidates within 2 km accessibility study area | **1,504** | `1,401` inside + `103` in 2 km external buffer |
| Candidates inside Mumbai wards | **1,401** | `920` Hospitals · `457` Clinics · `22` Unclassified · `2` Review |
| Population within 500 m (straight-line) | **9,686,410 (72.38%)** | Exact sum: `9,686,409.62` (`p500_sum`) |
| Population within 1 km (straight-line) | **12,288,743 (91.82%)** | Exact sum: `12,288,743.34` (`p1000_sum`) |
| Population within 2 km (straight-line) | **13,000,364 (97.14%)** | Exact sum: `13,000,364.39` (`p2000_sum`) |
| Estimated population beyond 2 km | **382,942 (2.86%)** | Exact sum: `382,941.57` (`_sum − p2000_sum`) |
| Wards with 100% estimated 2 km coverage | **16 of 24** | 8 wards have > 0 residents beyond 2 km |
| Citywide candidate availability | **1.05 per 10,000 residents** | `1,401 / 13,383,305.96 × 10,000` |
| Ward availability range (`fac_10k`) | **0.42 to 2.09** | Lowest: `M/E` (0.42) · Highest: `H/W` (2.09) |

---

## 2. Top Five Geographical Priority Wards (Beyond 2 km Buffer)

These five wards account for **360,716 residents (94.20%)** of the citywide estimated population located beyond 2 km of any mapped healthcare candidate.

| Rank | Ward | Est. Population | Within 500 m | Within 1 km | Within 2 km | Beyond 2 km | % Beyond 2 km |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | **M/W** | 815,759 | 56.37% | 77.17% | 88.06% | **97,408** | **11.94%** |
| 2 | **P/N** | 889,334 | 69.46% | 80.41% | 89.43% | **93,994** | **10.57%** |
| 3 | **M/E** | 904,480 | 54.53% | 77.16% | 89.62% | **93,843** | **10.38%** |
| 4 | **R/C** | 658,839 | 80.86% | 88.88% | 91.67% | **54,862** | **8.33%** |
| 5 | **N** | 748,404 | 61.95% | 88.55% | 97.25% | **20,610** | **2.75%** |

*Remaining 3 wards with non-zero population beyond 2 km:* **S** (8,558; 0.92%), **K/W** (8,466; 0.95%), and **T** (5,201; 0.92%). The other **16 wards** show 100.00% estimated coverage within 2 km.

---

## 3. Five Lowest Healthcare Availability Wards (`fac_10k`)

| Availability Rank | Ward | Total Candidates | Hospitals | Clinics | Unresolved | Est. Population | Facilities / 10,000 |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | **M/E** | 38 | 21 | 16 | 1 | 904,480 | **0.42** |
| 2 | **C** | 4 | 3 | 1 | 0 | 83,243 | **0.48** |
| 3 | **G/S** | 23 | 17 | 5 | 1 | 352,442 | **0.65** |
| 4 | **H/E** | 34 | 20 | 14 | 0 | 513,665 | **0.66** |
| 5 | **L** | 51 | 45 | 6 | 0 | 731,863 | **0.70** |

*Contrast — Five highest availability wards:* **H/W** (2.09; 74 fac), **D** (2.05; 59 fac), **G/N** (1.96; 69 fac), **R/C** (1.59; 105 fac), and **K/W** (1.58; 141 fac).

---

## 4. Key Findings

1. **High Aggregate Proximity, Uneven Local Distribution:** Approximately **97.14%** of Mumbai's modelled population lies within 2 km straight-line distance of a mapped healthcare candidate, and **72.38%** within 500 m. However, **382,942 residents (2.86%)** fall beyond 2 km, heavily concentrated in peripheral/eastern and north-western wards (`M/W`, `P/N`, `M/E`, `R/C`).
2. **M/E Ward Warrants Priority Investigation:** **M/E ward** stands out as the clearest candidate for further empirical investigation because it ranks simultaneously **#1 lowest** in population-adjusted availability (`0.42` facilities per 10,000 residents across `904,480` estimated residents) and **#3 highest** in absolute population beyond 2 km (`93,843` residents; `10.38%`), with the city's lowest 500 m coverage (`54.53%`) and lowest spatial facility density (`1.15` facilities/km²).
3. **Proximity vs. Availability Divergence:** Wards `C` (`0.48` per 10k) and `G/S` (`0.65` per 10k) rank low in per-capita counts yet achieve `100.00%` 2 km proximity (with `C` reaching `92.99%` within 500 m), reflecting compact geometry and dense adjacent-ward facilities. Conversely, `R/C` (`1.59` per 10k) and `P/N` (`1.14` per 10k) show high overall counts alongside substantial areas beyond 2 km—consistent with large spatial extents (`48.03 km²` and `46.72 km²`) containing peripheral/natural terrain.
4. **Value of Cross-Boundary Buffering:** Incorporating a 2 km external study buffer added **103 neighboring healthcare candidates** outside BMC borders (`1,401 → 1,504`), reducing edge-effect bias in border wards.
5. **Data Validation Directly Strengthens Trust:** Removing **897 duplicate OSM IDs**, **3 veterinary facilities**, and **21 spatial duplicate pairs** (all ≤ 6.74 m apart) prevented substantial overcounting. Forensic QA also flagged **3 apparent OSM mis-tagged cosmetics nodes** and **16 hospital gate nodes** for cleanup in a future iteration.

---

## 5. Recommendations

1. **Prioritize Field & Registry Validation in `M/E`, `M/W`, `P/N`, and `R/C`** before drawing policy or infrastructure conclusions.
2. **Overlay Land-Use / Built-Up Masks** in large wards (`P/N`, `R/C`, `T`, `M/E`, `M/W`) to distinguish genuinely populated gaps from parks, mangroves, industrial zones, or water bodies.
3. **Upgrade Proximity to Network-Based Accessibility** (walking/driving isochrones using road networks and barriers such as rail corridors and highways).
4. **Clean Flagged OSM Anomalies** (3 `Cruelty Free Cosmetics` records, 16 gate nodes, 2 `Review` conflicts) and reconcile against official BMC / national facility registries.
5. **Refine Cartographic Layouts** (fix upward label shifts, add units to legends, replace raw-count Red→Green ramp on `Map_03`, and correct copy-pasted notes).

---

## 6. Methodological Limitations (Summary)

- OSM healthcare data may be incomplete, outdated, or mis-tagged and has not been field-verified.
- WorldPop 2020 estimates are modelled counts and may diverge from actual current ward populations.
- Straight-line Euclidean buffers ignore road networks, traffic, transit, elevation, and physical barriers.
- Facility capacity (beds, doctors), opening hours, affordability, and care quality were not evaluated.
- 24 unresolved records (2 `Review`, 22 `Unclassified`) remain in totals and accessibility buffers; 3 `Cruelty Free Cosmetics` nodes were detected in QA.
- Priority categories are project-defined analytical rankings, not official government healthcare adequacy standards.

---

## 7. Related Outputs

- Maps: [`Map_01_Healthcare_Distribution.pdf`](../Maps/Map_01_Healthcare_Distribution.pdf) · [`Map_02_Healthcare_Availability.pdf`](../Maps/Map_02_Healthcare_Availability.pdf) · [`Map_03_Healthcare_Accessibility.pdf`](../Maps/Map_03_Healthcare_Accessibility.pdf) · [`Map_04_Underserved_Wards.pdf`](../Maps/Map_04_Underserved_Wards.pdf)
- Full Technical Report: [`Project_Report.md`](Project_Report.md)
- QA Audit: [`Data_Quality_Assurance_Report.md`](Data_Quality_Assurance_Report.md)
