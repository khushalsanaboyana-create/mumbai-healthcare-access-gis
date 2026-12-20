# Workflow Diagrams

All diagrams below use valid Mermaid syntax and reflect the **verified** file lineage observed in `C:\Mumbai_Healthcare_Access`.

---

## 1. Complete End-to-End GIS Processing Workflow

```mermaid
flowchart TD
    subgraph RAW["Raw Data Acquisition"]
        W_RAW["BMC_admin_wards.geojson<br/>(24 wards, EPSG:4326)"]
        POP_RAW["ind_ppp_2020_UNadj_constrained.tif<br/>(WorldPop India 2020, EPSG:4326)"]
        OSM_Q["QuickOSM Queries<br/>(amenity & healthcare: hospital/clinic)"]
    end

    subgraph PREP["Preprocessing & CRS Alignment"]
        W_UTM["Mumbai_Ward_UTM43.gpkg<br/>(24 wards, EPSG:32643)"]
        POP_CLIP["Mumbai_2020_population.tif<br/>(Clipped, EPSG:4326, 245x452 px)"]
        OSM_PTS["4 Point Layers (EPSG:32643)<br/>ac:628, ah:1355, hc:273, hh:488"]
        OSM_POLY["4 Polygon Layers (EPSG:32643)<br/>ac:10, ah:185, hc:9, hh:153"]
        OSM_CONV["4 Point-on-Surface Layers<br/>(357 converted points)"]
    end

    subgraph CLEAN["Merge, Dedup & QA"]
        MERGED["Mumbai_Layer_Merged.gpkg<br/>(3,101 points)"]
        UNIQ["Healthcare_Unique_OSM.gpkg<br/>(2,204 unique full_id; -897)"]
        HUMAN["healthcare_human.gpkg<br/>(2,201; -3 veterinary)"]
        AUDIT["Healthcare_Duplicate_Audit.gpkg<br/>(26 pairs within 50 m)"]
        CLEANED["Healthcare_Cleaned.gpkg<br/>(2,180; -21 spatial duplicates)"]
    end

    subgraph SCOPE["Spatial Filtering & Classification"]
        BOUND["Mumbai_Boundary.gpkg<br/>(458.28 km2)"]
        BUF2K_EXT["Mumbai_2km_Buffer.gpkg<br/>(731.94 km2)"]
        INSIDE["Mumbai_Healthcare_Inside.gpkg<br/>(1,401 inside Mumbai)"]
        ACCESS_PTS["Mumbai_Healthcare_access.gpkg<br/>(1,504 in study area; +103 buffer)"]
        CLASS["Classified Mumbai Layers<br/>Hospital:920 | Clinic:457 | Unresolved:24"]
    end

    subgraph ANALYZE["Accessibility, Population & Ranking"]
        W_STAT["Mumbai_Ward_Facility_Stats.gpkg<br/>(24 wards; facility counts)"]
        W_POP["Mumbai_Ward_Population.gpkg<br/>(24 wards; _sum & rates)"]
        BUFS["Dissolved Buffers<br/>500m | 1km | 2km"]
        W_COV["Ward_pop_Coverage_{500,1km,2km}.gpkg<br/>(p500_sum, p1000_sum, p2000_sum)"]
        FINAL["Mumbai_Final_Healthcare_Analysis.gpkg<br/>(24 wards, 17 stored fields)"]
    end

    subgraph MAPS["Cartographic Outputs (PDF)"]
        M1["Map_01_Healthcare_Distribution.pdf"]
        M2["Map_02_Healthcare_Availability.pdf"]
        M3["Map_03_Healthcare_Accessibility.pdf"]
        M4["Map_04_Underserved_Wards.pdf"]
    end

    W_RAW -->|"Reproject"| W_UTM
    POP_RAW -->|"Clip (EPSG:4326 kept)"| POP_CLIP
    OSM_Q --> OSM_PTS
    OSM_Q --> OSM_POLY
    OSM_POLY -->|"Point on Surface"| OSM_CONV
    OSM_PTS -->|"Merge"| MERGED
    OSM_CONV -->|"Merge"| MERGED
    MERGED -->|"Dedup full_id"| UNIQ
    UNIQ -->|"Exclude vet + classify"| HUMAN
    HUMAN -->|"PyQGIS 50 m audit"| AUDIT
    AUDIT -->|"Remove 21; keep 5"| CLEANED
    W_UTM -->|"Dissolve"| BOUND
    BOUND -->|"Buffer 2 km"| BUF2K_EXT
    CLEANED -->|"Clip"| INSIDE
    CLEANED -->|"Clip"| ACCESS_PTS
    BOUND --> INSIDE
    BUF2K_EXT --> ACCESS_PTS
    INSIDE --> CLASS
    W_UTM --> W_STAT
    CLASS --> W_STAT
    W_STAT --> W_POP
    POP_CLIP -->|"Zonal Stats (SUM)"| W_POP
    ACCESS_PTS -->|"Buffer + Dissolve"| BUFS
    W_UTM --> W_COV
    BUFS -->|"Intersect + Zonal Stats"| W_COV
    POP_CLIP -->|"Zonal Stats (SUM)"| W_COV
    W_POP --> FINAL
    W_COV -->|"PyQGIS join on gid"| FINAL
    FINAL --> M1
    FINAL --> M2
    FINAL --> M3
    FINAL --> M4
    CLASS --> M1
    CLASS --> M2
```

---

## 2. Data Validation & Quality Assurance Pipeline

```mermaid
flowchart LR
    V1["CRS Audit<br/>Vectors: EPSG:32643<br/>Raster: EPSG:4326"] --> V2["Geometry Validity<br/>0 invalid features<br/>across all 56 vectors"]
    V2 --> V3["Ward Topology Check<br/>1 overlap: 4.796e-8 m2<br/>3 gaps (re-verified: 0.0335 m2)"]
    V3 --> V4["Attribute Dedup<br/>3,101 -> 2,204 full_id<br/>(-897 redundant rows)"]
    V4 --> V5["Semantic Filtering<br/>-3 veterinary facilities<br/>2 Review -> Hospital"]
    V5 --> V6["Spatial Dedup (50 m)<br/>26 audit pairs:<br/>-21 (<=6.74 m), keep 5 (>=10.31 m)"]
    V6 --> V7["Post-Join & Math QA<br/>24/24 gid joins OK<br/>0 null / 0 formula errors"]
    V7 --> V8["Cartographic & OSM Audit<br/>Flagged: 3 cosmetics nodes,<br/>16 gates, Map 03/04 labels"]
```

---

## 3. Healthcare Accessibility Modelling Workflow

```mermaid
flowchart TD
    A["Mumbai_Healthcare_access.gpkg<br/>(1,504 candidates: 1,401 inside + 103 in 2 km buffer)<br/>Note: includes 24 unresolved records"]
    A --> B1["Buffer 500 m (Dissolved)<br/>Area: 246.36 km2"]
    A --> B2["Buffer 1,000 m (Dissolved)<br/>Area: 381.23 km2"]
    A --> B3["Buffer 2,000 m (Dissolved)<br/>Area: 563.66 km2"]
    W["Mumbai_Ward_UTM43.gpkg<br/>(24 BMC wards)"]
    P["Mumbai_2020_population.tif<br/>(WorldPop 2020, EPSG:4326)"]
    B1 --> I1["Intersect w/ Wards<br/>Ward_Coverage_500m.gpkg"]
    B2 --> I2["Intersect w/ Wards<br/>Ward_Coverage_1km.gpkg"]
    B3 --> I3["Intersect w/ Wards<br/>Ward_Coverage_2km.gpkg"]
    W --> I1
    W --> I2
    W --> I3
    I1 --> Z1["Zonal Stats SUM<br/>p500_sum: 9,686,410 (72.38%)"]
    I2 --> Z2["Zonal Stats SUM<br/>p1000_sum: 12,288,743 (91.82%)"]
    I3 --> Z3["Zonal Stats SUM<br/>p2000_sum: 13,000,364 (97.14%)"]
    P --> Z1
    P --> Z2
    P --> Z3
    Z1 --> J["Join by gid (PyQGIS)<br/>(replaced failed manual joins<br/>Ward_Analysis_{500M,1km,2km})"]
    Z2 --> J
    Z3 --> J
    J --> F["Mumbai_Final_Healthcare_Analysis.gpkg<br/>Beyond 2 km: 382,942 (2.86%)"]
```

---

## 4. Final Dataset Relationships (Logical Schema)

```mermaid
erDiagram
    BMC_ADMIN_WARDS ||--|| MUMBAI_FINAL_HEALTHCARE_ANALYSIS : "reprojected & enriched (gid)"
    MUMBAI_WARD_FACILITY_STATS ||--|| MUMBAI_FINAL_HEALTHCARE_ANALYSIS : "facility counts (gid)"
    MUMBAI_WARD_POPULATION ||--|| MUMBAI_FINAL_HEALTHCARE_ANALYSIS : "_sum & indicators (gid)"
    WARD_POP_COVERAGE_500 ||--|| MUMBAI_FINAL_HEALTHCARE_ANALYSIS : "p500_sum (gid)"
    WARD_POP_COVERAGE_1KM ||--|| MUMBAI_FINAL_HEALTHCARE_ANALYSIS : "p1000_sum (gid)"
    WARD_POP_COVERAGE_2KM ||--|| MUMBAI_FINAL_HEALTHCARE_ANALYSIS : "p2000_sum (gid)"
    MUMBAI_FINAL_HEALTHCARE_ANALYSIS ||--o{ MUMBAI_HEALTHCARE_INSIDE : "contains 1,401 points (spatial)"
    MUMBAI_HEALTHCARE_INSIDE ||--o{ MUMBAI_HOSPITAL : "920 Hospitals"
    MUMBAI_HEALTHCARE_INSIDE ||--o{ MUMBAI_CLINIC : "457 Clinics"
    MUMBAI_HEALTHCARE_INSIDE ||--o{ MUMBAI_UNRESOLVED : "24 Unresolved (22+2)"

    MUMBAI_FINAL_HEALTHCARE_ANALYSIS {
        int gid PK
        string name UK
        real total_fac
        real hosp_count
        real clinic_count
        int other_count
        real _sum
        real area_km2
        real pop_density
        real fac_10k
        string hosp_10k "stored as String"
        real clinic_10k
        real fac_density
        int access_rank
        real p500_sum
        real p1000_sum
        real p2000_sum
    }

    MUMBAI_HEALTHCARE_INSIDE {
        string full_id PK
        string osm_id
        string osm_type
        string facility_type
        string facility_name
        string name_norm
        string dup_status
    }
```
