# Healthcare Access Analysis for Mumbai Wards, with Data Validation

An independent, QA-driven geospatial analysis evaluating **geographical proximity** and **population-adjusted availability** of OpenStreetMap (OSM) healthcare facility candidates relative to WorldPop 2020 population estimates across all **24 administrative wards** of the Brihanmumbai Municipal Corporation (BMC), Mumbai, India.

> **Important Note:** Results describe spatial proximity and counts of unverified OSM healthcare candidates against modelled 2020 population estimates. They do **not** establish proof of inadequate healthcare capacity, staffing, affordability, service quality, or actual healthcare deprivation.

---

## Key Findings at a Glance

| Metric | Value |
|---|---:|
| Administrative wards analysed | **24** (`458.28 km²`) |
| Estimated total population (WorldPop 2020, modelled) | **13,383,306** |
| Raw merged OSM records → cleaned regional candidates | **3,101 → 2,180** |
| Healthcare candidates inside Mumbai | **1,401** (`920` Hospitals · `457` Clinics · `22` Unclassified · `2` Review) |
| Candidates in 2 km accessibility study area | **1,504** (`+103` bordering facilities to mitigate edge effects) |
| Population within **500 m** (straight-line) | **9,686,410 (72.38%)** |
| Population within **1 km** (straight-line) | **12,288,743 (91.82%)** |
| Population within **2 km** (straight-line) | **13,000,364 (97.14%)** |
| Estimated population **beyond 2 km** | **382,942 (2.86%)** |

### Top Five Geographical Priority Wards (Population Beyond 2 km)

| Rank | Ward | Population Beyond 2 km | % of Ward Population |
|---:|---|---:|---:|
| 1 | **M/W** | 97,408 | 11.94% |
| 2 | **P/N** | 93,994 | 10.57% |
| 3 | **M/E** | 93,843 | 10.38% |
| 4 | **R/C** | 54,862 | 8.33% |
| 5 | **N** | 20,610 | 2.75% |

### Five Lowest Healthcare Availability Wards (`fac_10k`)

| Rank | Ward | Total Candidates | Facilities / 10,000 Residents |
|---:|---|---:|---:|
| 1 | **M/E** | 38 | 0.42 |
| 2 | **C** | 4 | 0.48 |
| 3 | **G/S** | 23 | 0.65 |
| 4 | **H/E** | 34 | 0.66 |
| 5 | **L** | 51 | 0.70 |

**Ward Highlight — `M/E` Ward:** `M/E` is a standout candidate for further field and registry investigation because it ranks simultaneously **#1 lowest** in population-adjusted candidate availability (`0.42` per 10,000 residents) and **#3 highest** in population beyond 2 km (`93,843`; `10.38%`).

---

## Problem Statement & Research Objectives

Raw crowdsourced healthcare data (OSM) frequently contains duplicate IDs, dual node/polygon representations of hospital campuses, veterinary clinics, missing names, and conflicting tags. This project demonstrates how disciplined **CRS design, spatial deduplication, topology auditing, edge-effect buffering, and transparent limitation reporting** convert noisy open data into a validated, reproducible ward-level accessibility dataset.

1. Build a dual-CRS workflow (`EPSG:32643` for metric vector analysis; `EPSG:4326` retained for WorldPop count rasters).
2. Clean and validate OSM healthcare extracts (`full_id` dedup, veterinary exclusion, name normalization, 50 m spatial duplicate audit).
3. Mitigate boundary edge effects using a 2 km external study buffer around BMC limits.
4. Quantify ward-level candidate counts, availability rates per 10,000 residents, and straight-line population coverage at 500 m, 1 km, and 2 km.
5. Audit internal consistency, flag upstream data anomalies, and deliver publication-ready documentation.

---

## Technology Stack

- **GIS:** QGIS `3.44.15-Solothurn` (LTR), QuickOSM, Topology Checker, Print Layouts
- **Scripting & Geospatial Libraries:** Python `3.12.15` *(project notes record `3.12.14`)*, PyQGIS, GDAL `3.13.3`, GEOS `3.15.0-CAPI-1.21.0`, PROJ `9.8`
- **Formats:** GeoPackage (`.gpkg`), GeoJSON (`.geojson`), GeoTIFF (`.tif`), PDF map exports
- **CRS:** `EPSG:32643` (WGS 84 / UTM Zone 43N — vectors) · `EPSG:4326` (WGS 84 — WorldPop raster)

---

## Data Sources

| Source | Content | Format / CRS | License |
|---|---|---|---|
| **OpenStreetMap (QuickOSM)** | `amenity` & `healthcare` = `hospital` / `clinic` | GeoPackage (`EPSG:32643` reprojected) | ODbL 1.0 (`© OpenStreetMap contributors`) |
| **BMC Administrative Wards** | 24 ward polygons (`Raw_Data/BMC_admin_wards.geojson`) | GeoJSON (`EPSG:4326`) | Public GitHub repository *(exact URL/license not recorded)* |
| **WorldPop India 2020** | Constrained, UN-adjusted population counts (~100 m) | GeoTIFF (`EPSG:4326`) | CC BY 4.0 *(confirm download page)* |

---

## Methodology & Spatial Analysis Workflow

1. **Preprocessing:** Reproject BMC wards and 8 QuickOSM layers to `EPSG:32643`; clip WorldPop India raster to Mumbai extent in `EPSG:4326` (preventing count resampling); convert 357 OSM polygons to points using *Point on Surface*.
2. **Cleaning & Deduplication:** Merge 8 point layers (`3,101`) → remove `897` duplicate `full_id` rows (`2,204`) → exclude `3` veterinary records (`2,201`) → normalize names → run 50 m PyQGIS spatial duplicate audit (`26` candidate pairs; exclude `21` ≤ `6.74 m`, retain `5` ≥ `10.31 m`) → **`2,180` cleaned candidates**.
3. **Edge-Effect Mitigation & Classification:** Clip strictly to Mumbai (`1,401`) and to a 2 km external study buffer (`1,504`). Classify Mumbai candidates into `Hospital` (`920`), `Clinic` (`457`), `Unclassified` (`22`), and `Review` (`2`).
4. **Accessibility & Zonal Statistics:** Generate dissolved 500 m, 1 km, and 2 km Euclidean buffers from the `1,504` access candidates; intersect with the 24 wards; compute WorldPop `SUM` via Zonal Statistics; join coverage totals (`p500_sum`, `p1000_sum`, `p2000_sum`) onto ward statistics using unique `gid` keys.

See [`Documentation/Workflow_Diagram.md`](Documentation/Workflow_Diagram.md) for full Mermaid architecture diagrams.

---

## Project Architecture & Repository Structure

```text
Mumbai_Healthcare_Access/
├── README.md
├── Raw_Data/
│   ├── BMC_admin_wards.geojson               # 24 raw ward polygons (EPSG:4326)
│   ├── ind_ppp_2020_UNadj_constrained.tif    # WorldPop India 2020 raster (488.8 MB)
│   ├── Mumbai_2020_population.tif            # Clipped Mumbai raster (EPSG:4326)
│   └── Mumbai_2020_population.tif.aux.xml    # GDAL statistics sidecar
├── Processed_Data/                           # 55 GeoPackages (EPSG:32643), incl.:
│   ├── Mumbai_Ward_UTM43.gpkg                # Reprojected 24 BMC wards
│   ├── Healthcare_Cleaned.gpkg               # 2,180 deduplicated candidates
│   ├── Healthcare_Duplicate_Audit.gpkg       # 26 candidate pairs (50 m audit)
│   ├── Mumbai_Healthcare_Inside.gpkg         # 1,401 inside Mumbai
│   ├── Mumbai_Healthcare_access.gpkg         # 1,504 inside 2 km study buffer
│   ├── Healthcare_Buffer_{500M,1km,2k}.gpkg  # Dissolved Euclidean buffers
│   ├── Ward_pop_Coverage_{500,1km,2km}.gpkg  # Zonal population sums
│   └── Mumbai_Final_Healthcare_Analysis.gpkg # Final 24-ward dataset (17 stored fields)
├── Maps/
│   ├── Map_01_Healthcare_Distribution.pdf
│   ├── Map_02_Healthcare_Availability.pdf
│   ├── Map_03_Healthcare_Accessibility.pdf
│   └── Map_04_Underserved_Wards.pdf
├── QA_Report/                                # Programmatically generated QA audit evidence (8 files)
│   ├── README.md
│   ├── qa_summary_matrix.csv
│   ├── ward_verification_table.csv
│   ├── topology_audit.csv / .json
│   ├── duplicate_audit_26_pairs.csv
│   ├── unresolved_and_anomalies.csv
│   └── raster_population_check.csv
├── QGIS_Report/                              # Layer metadata, schema, env info & 300 dpi PNGs (8 files)
│   ├── README.md
│   ├── qgis_environment_info.txt
│   ├── layer_metadata_report.csv
│   ├── final_layer_schema.csv
│   └── Map_Previews/                         # 300 dpi PNG previews of Maps 01–04
└── Documentation/
    ├── Project_Report.md                     # Full 26-chapter technical report
    ├── Data_Quality_Assurance_Report.md      # Standalone QA report & matrix
    ├── Data_Dictionary.md                    # Schema, types, formulas & audit
    ├── Reproducible_Workflow.md              # Step-by-step QGIS/PyQGIS guide
    ├── Metadata_Catalog.md                   # Complete dataset inventory
    ├── Results_Summary.md                    # Executive KPIs & rankings
    ├── Portfolio_Summary.md                  # Recruiter case study, resume & LinkedIn
    ├── Workflow_Diagram.md                   # Mermaid workflow & ER diagrams
    └── Project_File_Inventory.md             # Exact file list & gap audit
```

---

## Data Quality Assurance Highlights

- **0** invalid or null geometries across all **56 vector datasets**
- **24 / 24** unique `gid` joins verified with **0** nulls and **0** formula discrepancies
- **0** point-in-polygon recount mismatches (`1,401 = 920 + 457 + 22 + 2`)
- **Topology anomalies preserved unmodified:** 1 negligible overlap (`H/E`–`K/E`, `4.7963 × 10⁻⁸ m²`) and 3 tiny interior holes (`0.0335 m²` re-verified; `~2.2221 m²` reported in prior execution notes)
- **Transparently flagged QA findings:** 3 apparent OSM mis-tagged `Cruelty Free Cosmetics` nodes, 16 hospital gate nodes inside `Mumbai_Unresolved.gpkg`, `hosp_10k` stored as `String`, 6 derived coverage fields not physically saved in the final GeoPackage, and minor cartographic label offsets on `Map_03` / `Map_04`

Full matrix and error register: [`Documentation/Data_Quality_Assurance_Report.md`](Documentation/Data_Quality_Assurance_Report.md).

---

## Maps & Visualizations

Exported print layouts are stored as **PDFs** in `Maps/`, with 300 dpi PNG previews rendered into `QGIS_Report/Map_Previews/`:

1. [Map 01 — Healthcare Distribution](Maps/Map_01_Healthcare_Distribution.pdf) ([PNG preview](QGIS_Report/Map_Previews/Map_01_Healthcare_Distribution.png)) — Classified hospitals (`920`) and clinics (`457`) across 24 BMC wards
2. [Map 02 — Healthcare Availability](Maps/Map_02_Healthcare_Availability.pdf) ([PNG preview](QGIS_Report/Map_Previews/Map_02_Healthcare_Availability.png)) — Facilities per 10,000 estimated residents (`0.42–2.09`)
3. [Map 03 — Healthcare Accessibility](Maps/Map_03_Healthcare_Accessibility.pdf) ([PNG preview](QGIS_Report/Map_Previews/Map_03_Healthcare_Accessibility.png)) — Estimated population within 2 km (`p2000_sum`) and coverage percentage
4. [Map 04 — Underserved Wards / Priority Analysis](Maps/Map_04_Underserved_Wards.pdf) ([PNG preview](QGIS_Report/Map_Previews/Map_04_Underserved_Wards.png)) — Percentage of ward population beyond 2 km (`0%–11.94%`)

---

## Reproduction Instructions

1. Install **QGIS 3.44.15-Solothurn** with **QuickOSM**.
2. Follow the step-by-step algorithms, CRS requirements, QGIS expressions, and reconstructed PyQGIS scripts in [`Documentation/Reproducible_Workflow.md`](Documentation/Reproducible_Workflow.md).
3. *Note:* The original `.qgz` project file, standalone `.py` scripts, and raw QuickOSM downloads are not stored in this directory; earliest preserved OSM files are the 8 reprojected GeoPackages in `Processed_Data/`.

---

## Limitations & Future Improvements

- **Limitations:** Unverified crowdsourced OSM data; modelled WorldPop 2020 counts (potential temporal mismatch); straight-line buffers exclude road networks and barriers; facility capacity, staffing, hours, affordability, and quality not evaluated; 24 unresolved records included in buffers; 3 mis-tagged `Cruelty Free Cosmetics` nodes flagged for future cleanup; priority ranks are project-defined analytical indicators.
- **Future Improvements:** Clean flagged OSM nodes and persist all derived fields as numeric types; upgrade to road-network isochrones and E2SFCA gravity modelling; overlay built-up land-use masks; fix cartographic label placement and legend units; archive `.qgz`, `.py` scripts, and 300 dpi PNG previews.

---

## Attribution & Licensing

- **OpenStreetMap:** `© OpenStreetMap contributors` — [ODbL 1.0](https://www.openstreetmap.org/copyright)
- **WorldPop:** WorldPop, School of Geography and Environmental Science, University of Southampton — CC BY 4.0
- **BMC Administrative Wards:** Public GitHub GeoJSON repository (confirm upstream repository URL & license prior to redistribution)

---

## GIS Skills Demonstrated

`QGIS 3.44` · `PyQGIS` · `GDAL / GEOS / PROJ` · `Dual-CRS Design` · `QuickOSM Spatial ETL` · `Topology & Geometry QA` · `Spatial Indexing & Deduplication` · `Edge-Effect Buffering` · `Zonal Statistics` · `Data Dictionaries & Technical Documentation` · `Cartographic Layout Critique`
