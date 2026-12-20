# Portfolio Case Study — Healthcare Access Analysis for Mumbai Wards

**Project Type:** Independent Geospatial Analysis, Spatial Data Quality Assurance & Cartography Project  
**Tools:** QGIS 3.44.15-Solothurn · Python 3.12 / PyQGIS · GDAL 3.13.3 · GEOS 3.15.0 · PROJ 9.8 · QuickOSM · GeoPackage  
**Scope:** Brihanmumbai Municipal Corporation (BMC) — 24 Administrative Wards, ~13.38 Million Modelled Residents (WorldPop 2020)

> *Note: This is an independent portfolio project demonstrating practical GIS engineering, spatial QA, and analytical communication skills. It was not commissioned by any government agency or healthcare authority.*

---

## 1. The Challenge

Raw crowdsourced geospatial data (OpenStreetMap) is rich but notoriously messy—mixing nodes and polygons, duplicating records across tag queries, including non-human (veterinary) clinics, leaving names blank, and occasionally containing mis-tagged entries. Combined with high-resolution modelled population rasters (`EPSG:4326`) and multi-part administrative boundaries, producing reliable ward-level healthcare accessibility indicators required **disciplined CRS management, rigorous deduplication, topology auditing, cross-boundary modelling, and honest limitation reporting**.

---

## 2. Technical Approach

1. **CRS Architecture:** Projected all vector layers to **WGS 84 / UTM Zone 43N (`EPSG:32643`)** for accurate planar area and metric buffer calculations while deliberately retaining the **WorldPop 2020 raster in `EPSG:4326`** to prevent count distortion from resampling.
2. **Data Cleaning & Deduplication Pipeline:** Converted 357 OSM polygons to points (*Point on Surface*), merged 8 layers (`3,101` records), removed **897 duplicate OSM `full_id` records**, excluded **3 veterinary facilities**, normalized facility names, and ran a **50-metre spatial duplicate audit** identifying **26 candidate pairs**—removing **21 probable duplicates** (`0.296–6.739 m`) and retaining **5 distinct pairs** (`10.314–25.205 m`).
3. **Edge-Effect Mitigation:** Built a **2 km external study buffer** around Mumbai (`731.94 km²`), bringing **103 neighboring healthcare candidates** into the accessibility surface (`1,504` total) so border wards were not artificially penalized.
4. **Accessibility & Zonal Modelling:** Generated dissolved **500 m, 1 km, and 2 km** Euclidean buffers, intersected them with 24 BMC wards, computed WorldPop 2020 **Zonal Statistics (`SUM`)**, and integrated all ward tables using unique `gid` keys.
5. **Independent QA & Cartography:** Audited all 56 vector layers (0 invalid geometries), checked pairwise topology (`4.7963 × 10⁻⁸ m²` overlap; 3 tiny sliver holes), verified 0 formula discrepancies and 0 point-in-polygon mismatches, produced **4 PDF print layouts**, and flagged upstream OSM anomalies and cartographic improvements transparently.

---

## 3. Core GIS Skills Demonstrated

- **Spatial ETL & Data Wrangling:** Multi-layer QuickOSM extraction, GeoJSON/GeoTIFF/GeoPackage integration, polygon-to-point conversion, schema normalization, and attribute cleaning.
- **Coordinate Reference Systems:** Dual-CRS workflow balancing metric planar accuracy (`EPSG:32643`) against raster count preservation (`EPSG:4326`).
- **Spatial Data Quality Assurance:** Geometry validity checks, topology overlap/gap analysis, OSM ID and spatial-proximity deduplication, semantic filtering, audit-trail preservation, and error registers.
- **PyQGIS & Troubleshooting:** Diagnosing empty manual table joins (`Ward_Analysis_*`) and resolving them with deterministic `gid`-keyed integration; spatial-index duplicate screening.
- **Geospatial Analysis:** Edge-effect buffering, dissolved multi-ring buffers, polygon intersection, WorldPop zonal statistics, indicator engineering, and multi-criteria ward comparison.
- **Technical Documentation & Cartography:** Print layout review, Data Dictionary, Metadata Catalog, Reproducible Workflow, Mermaid architecture diagrams, and calibrated, non-overclaimed interpretation.

---

## 4. Problems Encountered & Resolved

| Problem | Root Cause | Resolution |
|---|---|---|
| **897 duplicate records after merging OSM layers** | Facilities tagged with *both* `amenity=*` and `healthcare=*` appeared in multiple QuickOSM extracts | Deduplicated systematically on OSM `full_id` (`3,101 → 2,204`) |
| **Dual node/polygon representations of the same hospital** | Contributors mapped both a building footprint (`way`) and an entrance/POI (`node`) with slight name differences | Normalized names (`name_norm`), applied 50 m proximity audit (`26` pairs), excluded `21` duplicates (`≤ 6.74 m`), retained `5` distinct/distant pairs |
| **Manual table joins producing empty outputs** | `Ward_Analysis_{500M,1km,2km}.gpkg` yielded `0` rows during GUI manual joins | Switched to programmatic unique-key (`gid`) joining, achieving **24/24** exact matches (`0` nulls) |
| **Edge effects at city borders** | Clipping facilities strictly to BMC boundaries ignored hospitals just across Thane/Navi Mumbai borders | Added 2 km external buffer (`+103` candidates) prior to generating accessibility buffers |
| **Misleading OSM records & cartographic quirks caught in QA** | 3 `Cruelty Free Cosmetics` nodes, 16 hospital gate nodes, `hosp_10k` string type, and upward label shifts on `Map_03`/`Map_04` | Logged honestly in QA Error Register without silently altering datasets |

---

## 5. Headline Quantitative Findings

- **3,101 → 2,180** cleaned regional candidates (**1,401** inside Mumbai: `920` Hospitals, `457` Clinics, `22` Unclassified, `2` Review; **1,504** in the 2 km study area).
- **Estimated 2020 population:** **13,383,306** across 24 wards (`458.28 km²`).
- **Straight-line proximity coverage:** **72.38%** within 500 m · **91.82%** within 1 km · **97.14%** within 2 km · **2.86% (382,942)** beyond 2 km.
- **Top 5 geographical priority wards (beyond 2 km):** `M/W` (97,408; 11.94%), `P/N` (93,994; 10.57%), `M/E` (93,843; 10.38%), `R/C` (54,862; 8.33%), `N` (20,610; 2.75%).
- **Key pattern:** **`M/E` ward** is a standout candidate for further investigation—combining the **lowest** availability (`0.42` per 10,000 residents) with the **3rd largest** population beyond 2 km (`93,843`; `10.38%`).

---

## 6. Data Validation Highlights

- **0** geometry errors across **56** vector layers
- **24/24** ward joins verified with **0** null fields and **0** formula discrepancies
- **0** point-in-polygon recount mismatches across all 24 wards (`1,401` total)
- Negligible ward boundary anomalies (`4.7963 × 10⁻⁸ m²` overlap; 3 tiny sliver holes) preserved intact rather than distorting source boundaries
- Explicit separation of **internal consistency** from **positional accuracy**, **completeness**, and **real-world clinical validation**

---

## 7. Final Deliverables

- **Final Analytical Dataset:** `Processed_Data\Mumbai_Final_Healthcare_Analysis.gpkg` (24 wards, 17 stored fields)
- **4 Exported PDF Maps:** `Maps\Map_01_Healthcare_Distribution.pdf` · `Map_02_Healthcare_Availability.pdf` · `Map_03_Healthcare_Accessibility.pdf` · `Map_04_Underserved_Wards.pdf`
- **Documentation Suite (`README.md` + `Documentation\`):** Technical Report, QA Report, Data Dictionary, Reproducible Workflow, Metadata Catalog, Results Summary, Portfolio Summary, Mermaid Workflow Diagrams, and Complete File Inventory

---

## 8. Resume-Ready Project Bullet Points

> **Healthcare Access Analysis for Mumbai Wards, with Data Validation** | *QGIS 3.44, PyQGIS, GDAL/GEOS/PROJ, QuickOSM, WorldPop, GeoPackage*
> - Engineered a reproducible dual-CRS (`EPSG:32643` vectors, `EPSG:4326` raster) geospatial pipeline integrating OpenStreetMap healthcare data and WorldPop 2020 estimates (~13.38M modelled residents) across 24 BMC administrative wards (`458.28 km²`).
> - Executed end-to-end spatial data QA—removing 897 duplicate OSM IDs, 3 veterinary records, and 21 spatial duplicate pairs via a 50 m proximity and normalized-name audit (`3,101 → 2,180` cleaned records; `1,401` inside Mumbai; `0` geometry errors across 56 layers).
> - Modelled cross-boundary straight-line accessibility (2 km external buffer adding 103 neighboring facilities; dissolved 500 m / 1 km / 2 km buffers) and joined WorldPop zonal sums on unique ward IDs (`24/24` validated, `0` nulls, `0` calculation discrepancies), identifying `M/E` ward as a priority investigation candidate (`0.42` candidates/10k; `93,843` residents beyond 2 km).
> - Produced 4 thematic PDF maps and a full technical documentation suite (QA report, data dictionary, metadata catalog, and reproducible workflow) explicitly documenting OSM tagging anomalies, cartographic improvements, and methodological limits.

---

## 9. LinkedIn Project Post (Ready to Edit & Publish)

> I just wrapped up an independent geospatial analysis and spatial data QA project: **Healthcare Access Analysis for Mumbai Wards, with Data Validation** using QGIS 3.44, PyQGIS, GDAL, OpenStreetMap (QuickOSM), and WorldPop 2020.
>
> Rather than jumping straight to choropleth maps, I focused on the part that actually makes GIS analysis trustworthy—**data validation**:
> - Preserved WorldPop 2020 in `EPSG:4326` (avoiding resampling distortion) while running metric buffers and area calculations in `EPSG:32643`.
> - Cleaned **3,101** merged OSM records down to **2,180** deduplicated human healthcare candidates (**1,401** inside Mumbai; **1,504** within a 2 km cross-boundary buffer to reduce edge effects).
> - Audited **26** nearby name-matched pairs within 50 m, excluding **21** probable duplicates (≤ 6.74 m) and keeping **5** distinct/distant records (10.3–25.2 m).
> - Fixed failed manual table joins using unique ward IDs (`gid`) to achieve **24/24** verified joins, **0** geometry errors across 56 layers, and **0** formula discrepancies.
>
> **Headline geographical proximity results** *(OSM candidates vs. modelled WorldPop 2020—not a measure of actual hospital capacity or deprivation)*:
> - **97.14%** (~13.00M) within 2 km | **91.82%** within 1 km | **72.38%** within 500 m
> - **2.86%** (~383K) beyond 2 km, concentrated in **M/W** (97,408), **P/N** (93,994), **M/E** (93,843), **R/C** (54,862), and **N** (20,610)
> - **M/E ward** stood out for further investigation: lowest per-capita availability (**0.42** candidates/10,000) *and* 3rd largest population beyond 2 km (**10.38%**).
>
> Equally important: the QA audit flagged **3 mis-tagged OSM cosmetics nodes**, **16 hospital gate nodes**, schema typing issues, and cartographic label tweaks—documented transparently alongside a full Data Dictionary, QA Report, and Reproducible Workflow.
>
> Next step: upgrading straight-line buffers to road-network isochrones and overlaying built-up land-use masks!
>
> `#GIS` `#Geospatial` `#QGIS` `#PyQGIS` `#SpatialDataQuality` `#HealthcareAccess` `#OpenStreetMap` `#WorldPop` `#Mumbai` `#Cartography`
