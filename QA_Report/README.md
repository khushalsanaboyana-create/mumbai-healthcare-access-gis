# QA Report Directory

Programmatically generated quality assurance evidence derived directly (read-only) from the datasets in `Raw_Data\` and `Processed_Data\`.

| File | Description |
|---|---|
| `qa_summary_matrix.csv` | Complete 27-check QA matrix matching `Documentation/Data_Quality_Assurance_Report.md` |
| `ward_verification_table.csv` | All 24 wards: stored vs. recomputed indicators, point-in-polygon recount, coverage `%`, `unserved_2km`, and priority rank |
| `topology_audit.json` / `.csv` | Exact `H/E`–`K/E` overlap (`4.7963e-8 m²`), 3 interior sliver holes (`0.0335 m²`), and 56-layer geometry validity summary |
| `duplicate_audit_26_pairs.csv` | All 26 proximity duplicate audit pairs (`0.296–25.205 m`) with excluded/retained status and inside-Mumbai flag |
| `unresolved_and_anomalies.csv` | 24 unresolved Mumbai records (2 `Review`, 16 gate nodes, 6 blank) + 3 flagged `Cruelty Free Cosmetics` OSM nodes |
| `raster_population_check.csv` | WorldPop 2020 bounding-box sum vs. ward-center mask sum vs. final GPKG `_sum` (`-0.04` rounding diff) |

*Note: Original QGIS GUI screenshots (Topology Checker / Check Geometries panels) were not archived in this project directory.*
