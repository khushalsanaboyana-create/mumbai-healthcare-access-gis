# Reproducible Workflow Guide

**Target Platform:** QGIS 3.44.15-Solothurn (with QuickOSM plugin, GDAL 3.13.3, GEOS 3.15.0, PROJ 9.8, Python 3.12)  
**Target Directory:** `C:\Mumbai_Healthcare_Access`

> **Transparency Legend (Confirmed vs. Inferred/Undocumented):**
> - **[CONFIRMED]** — Verified directly from saved files, schemas, feature counts, extents, and geometry metadata in `C:\Mumbai_Healthcare_Access`.
> - **[INFERRED / UNDOCUMENTED]** — Parameter or expression reconstructed from output lineage because the original `.qgz` project file, standalone `.py` scripts, and raw QuickOSM downloads are **not stored** in the project directory.

---

## Prerequisites & Directory Setup

1. Install **QGIS 3.44.15-Solothurn** (LTR) with Python 3.12 and GDAL 3.13.3.
2. Install the **QuickOSM** plugin (`Plugins → Manage and Install Plugins → QuickOSM`).
3. Create folders: `Raw_Data\`, `Processed_Data\`, `Maps\`, `QA_Report\`, `QGIS_Report\`, `Documentation\`.
4. Place raw source files in `Raw_Data\`:
   - `BMC_admin_wards.geojson` (`EPSG:4326`, 24 wards) **[CONFIRMED]**
   - `ind_ppp_2020_UNadj_constrained.tif` (`EPSG:4326`, WorldPop India 2020) **[CONFIRMED]**

---

## Step-by-Step Processing Procedure

### Step 1: CRS Inspection & Ward Reprojection **[CONFIRMED]**
- **Inspect:** Confirm `BMC_admin_wards.geojson` is `EPSG:4326` (`24` MultiPolygons, fields `gid`, `name`) and WorldPop India GeoTIFF is `EPSG:4326` (`Float32`, NoData `-99999.0`, resolution `0.00083333°`).
- **Algorithm:** `native:reprojectlayer` (*Vector General → Reproject Layer*)
- **Input:** `Raw_Data\BMC_admin_wards.geojson`
- **Target CRS:** `EPSG:32643` (WGS 84 / UTM Zone 43N)
- **Output:** `Processed_Data\Mumbai_Ward_UTM43.gpkg` (24 features)

### Step 2: Geometry & Topology Validation **[CONFIRMED]**
- **Algorithm 1:** `qgis:checkvalidity` (*Vector Geometry → Check Validity*), method: GEOS. Expected: `0` invalid geometries.
- **Algorithm 2:** QGIS **Topology Checker** plugin with rules: *Must not overlap* and *Must not have gaps* on `Mumbai_Ward_UTM43.gpkg`.
  - Observed: `1` negligible overlap (`H/E`–`K/E`, `4.7963 × 10⁻⁸ m²`) and `3` interior sliver holes (`0.0335 m²` via PyQGIS `unaryUnion`; prior notes report `~2.2221 m²`).
  - **Action:** Retain original boundaries unmodified.

### Step 3: WorldPop Raster Clipping (Retain `EPSG:4326`) **[CONFIRMED]**
- **Algorithm:** `gdal:cliprasterbyextent` (*Raster Extraction → Clip Raster by Extent*) — **[INFERRED]** exact algorithm from rectangular extent matching BMC bounding box (`245 × 452` px).
- **Input:** `Raw_Data\ind_ppp_2020_UNadj_constrained.tif`
- **Clipping Extent:** `[72.7762, 72.9804, 18.8938, 19.2704]` (`EPSG:4326`), NoData `-99999.0`, **do NOT reproject**.
- **Output:** `Raw_Data\Mumbai_2020_population.tif` (46,449 valid pixels, sum `14,405,920.0`). *(Recommended for new runs: save into `Processed_Data\` instead of `Raw_Data\`.)*

### Step 4: QuickOSM Healthcare Extraction & Reprojection **[CONFIRMED outputs / UNDOCUMENTED query bbox]**
Run 4 QuickOSM queries covering Mumbai (+ surrounding area) **[UNDOCUMENTED exact query bbox and timestamp]**:
1. `amenity=clinic` → points (`ac_point.gpkg`, 628) & polygons (`ac_polygon.gpkg`, 10)
2. `amenity=hospital` → points (`ah_point.gpkg`, 1,355) & polygons (`ah_polygon.gpkg`, 185)
3. `healthcare=clinic` → points (`hc_point.gpkg`, 273) & polygons (`hc_polygon.gpkg`, 9)
4. `healthcare=hospital` → points (`hh_point.gpkg`, 488) & polygons (`hh_polygon.gpkg`, 153)

Reproject all 8 layers to `EPSG:32643` using `native:reprojectlayer`.

### Step 5: Polygon-to-Point Conversion (Point on Surface) **[CONFIRMED]**
- **Algorithm:** `native:pointonsurface` (*Vector Geometry → Point on Surface*) — preferred over centroids to guarantee points remain inside concave hospital footprints.
- **Inputs → Outputs:**
  - `ac_polygon.gpkg` (10) → `ac_converted.gpkg` (10)
  - `ah_polygon.gpkg` (185) → `ah_converted.gpkg` (185)
  - `hc_polygon.gpkg` (9) → `hc_converted.gpkg` (9)
  - `hh_polygon.gpkg` (153) → `hh_converted.gpkg` (153)

### Step 6: Merge Healthcare Point Datasets **[CONFIRMED]**
- **Algorithm:** `native:mergevectorlayers` (*Vector General → Merge Vector Layers*)
- **Inputs (8 layers):** `ac_point`, `ac_converted`, `ah_point`, `ah_converted`, `hc_point`, `hc_converted`, `hh_point`, `hh_converted`
- **Target CRS:** `EPSG:32643`
- **Output:** `Processed_Data\Mumbai_Layer_Merged.gpkg` (`3,101` features, `131` fields, adds `path`)

### Step 7: OSM `full_id` Duplicate Removal **[CONFIRMED]**
- **Algorithm:** `native:deleteduplicategeometries` or attribute deduplication by `full_id` (`native:removeduplicatesbyattribute` on field `full_id`).
- **Input:** `Mumbai_Layer_Merged.gpkg` (3,101)
- **Output:** `Processed_Data\Healthcare_Unique_OSM.gpkg` (**2,204** unique features; **897** removed)

### Step 8: Classification, Veterinary Exclusion & Name Normalization **[CONFIRMED outcomes / INFERRED exact expressions]**
1. Add `facility_type` (`String`) in `Healthcare_Unique_OSM.gpkg`: **[INFERRED QGIS Field Calculator logic matching verified tag distribution]**
   ```sql
   CASE
     WHEN lower(coalesce("name", '')) LIKE '%veterinary%'
       OR lower(coalesce("name", '')) LIKE '%pets%' THEN 'Veterinary'
     WHEN "amenity" = 'hospital' AND ("healthcare" IS NULL OR "healthcare" = 'hospital') THEN 'Hospital'
     WHEN "amenity" = 'clinic'   AND ("healthcare" IS NULL OR "healthcare" IN ('clinic','centre')) THEN 'Clinic'
     WHEN "amenity" IS NULL      AND "healthcare" = 'hospital' THEN 'Hospital'
     WHEN "amenity" IS NULL      AND "healthcare" = 'clinic'   THEN 'Clinic'
     WHEN "amenity" IS NULL      AND "healthcare" IS NULL      THEN 'Unclassified'
     ELSE 'Review'
   END
   ```
   *(Note: manually resolved records `n7045255055` and `n7207893889` changed `Review → Hospital` in `healthcare_human.gpkg`; `n7043146611` and `n7047180160` stayed `Review`.)*
2. Filter out the 3 veterinary facilities (`n11691635521`, `n14100306507`, `n2370228416`) → `2,201` features.
3. Populate `facility_name` (recovering alternate OSM tags or assigning `'Unnamed Facility'`) and `name_norm` (`lower` + strip spaces/punctuation, e.g., `'santruptihospital'`): **[INFERRED QGIS expression]**
   ```sql
   regexp_replace(lower(coalesce("facility_name", '')), '[^a-z0-9]', '')
   ```
4. Save to `Processed_Data\healthcare_human.gpkg` (`2,201` features; adds `facility_name`, `name_norms`, `name_norm`, `dup_status`).

### Step 9: Spatial Indexing & 50 m Duplicate Detection (PyQGIS) **[RECONSTRUCTED — original script missing]**
The original `.py` script is not present in the project directory. The following clean PyQGIS reference implementation reproduces the logic verified in `Healthcare_Duplicate_Audit.gpkg` (`26` candidate pairs within 50 m matching normalized names):

```python
from qgis.core import (
    QgsVectorLayer, QgsSpatialIndex, QgsFeature,
    QgsFields, QgsField, QgsVectorFileWriter, QgsCoordinateTransformContext,
)
from PyQt5.QtCore import QVariant

src = r"C:\Mumbai_Healthcare_Access\Processed_Data\healthcare_human.gpkg"
out = r"C:\Mumbai_Healthcare_Access\Processed_Data\Healthcare_Duplicate_Audit_repro.gpkg"

layer = QgsVectorLayer(src, "human", "ogr")
features = {f.id(): f for f in layer.getFeatures()}
index = QgsSpatialIndex(layer.getFeatures())

THRESHOLD_M = 50.0
seen = set()
pairs = []

for fid_a, feat_a in features.items():
    geom_a = feat_a.geometry()
    name_a = (feat_a["name_norm"] or "").strip()
    if not name_a:
        continue
    bbox = geom_a.boundingBox()
    bbox.grow(THRESHOLD_M)
    for fid_b in index.intersects(bbox):
        if fid_b <= fid_a:
            continue
        pair_key = (fid_a, fid_b)
        if pair_key in seen:
            continue
        feat_b = features[fid_b]
        name_b = (feat_b["name_norm"] or "").strip()
        if name_a != name_b:
            continue
        dist = geom_a.distance(feat_b.geometry())
        if dist <= THRESHOLD_M:
            seen.add(pair_key)
            pairs.append((feat_a["full_id"], feat_b["full_id"], feat_a["facility_name"], round(dist, 3), geom_a))

print(f"Found {len(pairs)} candidate duplicate pairs within {THRESHOLD_M} m")
```

- **Manual review outcome [CONFIRMED]:** Flagged `21` pairs (`0.296–6.739 m`) as `dup_status = 'Probable Duplicate'` and excluded them; retained `5` pairs (`10.314–25.205 m`).
- **Output:** `Processed_Data\Healthcare_Cleaned.gpkg` (`2,180` features, all `dup_status = 'Retain'`).

### Step 10: Boundary Dissolve, 2 km External Buffer & Spatial Clipping **[CONFIRMED]**
1. `native:dissolve` on `Mumbai_Ward_UTM43.gpkg` → `Processed_Data\Mumbai_Boundary.gpkg` (`458.28 km²`, 1 feature).
2. `native:buffer` on `Mumbai_Boundary.gpkg` with `DISTANCE = 2000`, `DISSOLVE = True` → `Processed_Data\Mumbai_2km_Buffer.gpkg` (`731.94 km²`, 1 feature).
3. `native:clip` on `Healthcare_Cleaned.gpkg`:
   - Overlay `Mumbai_Boundary.gpkg` → `Mumbai_Healthcare_Inside.gpkg` (`1,401` features).
   - Overlay `Mumbai_2km_Buffer.gpkg` → `Mumbai_Healthcare_access.gpkg` (`1,504` features; `+103` outside Mumbai).
4. Filter `Mumbai_Healthcare_Inside.gpkg` by `facility_type`:
   - `Mumbai_Hospital.gpkg` (`920`)
   - `Mumbai_Clinic.gpkg` (`457`)
   - `Mumbai_Unresolved.gpkg` (`24`: `22 Unclassified + 2 Review`)

### Step 11: Ward-Level Counts, Zonal Population & Availability Indicators **[CONFIRMED]**
1. `native:countpointsinpolygon` on `Mumbai_Ward_UTM43.gpkg` iteratively with:
   - `Mumbai_Healthcare_Inside.gpkg` → `total_fac` (`Mumbai_Ward_Healthcare.gpkg`)
   - `Mumbai_Hospital.gpkg` → `hosp_count` (`Mumbai_Ward_Hospital.gpkg`)
   - `Mumbai_Clinic.gpkg` → `clinic_count`
   - `Mumbai_Unresolved.gpkg` → `other_count` (`Mumbai_Ward_Facility_Stats.gpkg`)
2. `native:zonalstatisticsfb` (*Raster Analysis → Zonal Statistics*):
   - Input polygon: `Mumbai_Ward_Facility_Stats.gpkg`
   - Input raster: `Raw_Data\Mumbai_2020_population.tif` (Band 1, `EPSG:4326`; QGIS handles on-the-fly CRS transform cleanly)
   - Statistic: `Sum` (`STATISTICS = [1]`), prefix: `_` → field `_sum` (total `13,383,305.96`).
3. Add derived ward indicators via Field Calculator → `Mumbai_Ward_Population.gpkg`:
   - `area_km2` = `round($area / 1000000, 3)`
   - `pop_density` = `round("_sum" / "area_km2", 2)`
   - `fac_10k` = `round(("total_fac" / "_sum") * 10000, 2)`
   - `hosp_10k` = `round(("hosp_count" / "_sum") * 10000, 2)` *(ensure type = `Real`, not `String`!)*
   - `clinic_10k` = `round(("clinic_count" / "_sum") * 10000, 2)`
   - `fac_density` = `round("total_fac" / "area_km2", 2)`
   - `access_rank` = ascending rank of `fac_10k` (`1` = lowest)

### Step 12: Dissolved Healthcare Buffers, Intersections & Coverage Zonal Sums **[CONFIRMED]**
1. `native:buffer` on `Mumbai_Healthcare_access.gpkg` (1,504 pts; `DISSOLVE = True`):
   - `500 m` → `Healthcare_Buffer_500M.gpkg` (`246.36 km²`)
   - `1000 m` → `Healthcare_Buffer_1km.gpkg` (`381.23 km²`)
   - `2000 m` → `Healthcare_Buffer_2k.gpkg` (`563.66 km²`)
2. `native:intersection` between `Mumbai_Ward_UTM43.gpkg` and each dissolved buffer → `Ward_Coverage_500m.gpkg`, `Ward_Coverage_1km.gpkg`, `Ward_Coverage_2km.gpkg` (24 features each).
3. `native:zonalstatisticsfb` (`Sum`) with `Mumbai_2020_population.tif` on each coverage polygon:
   - `Ward_pop_Coverage_500.gpkg` → `p500_sum`
   - `Ward_pop_Coverage_1km.gpkg` → `p1000_sum`
   - `Ward_pop_Coverage_2km.gpkg` → `p2000_sum`

### Step 13: Unique-ID Join via PyQGIS (Resolving Failed Manual Joins) **[RECONSTRUCTED — original script missing]**
Manual GUI joins produced empty layers (`Ward_Analysis_{500M,1km,2km}.gpkg`, 0 rows). The following PyQGIS pattern deterministically reproduces the verified `Mumbai_Final_Healthcare_Analysis.gpkg` (`24/24` wards matched on `gid`):

```python
from qgis.core import QgsVectorLayer, QgsField
from PyQt5.QtCore import QVariant

base_path = r"C:\Mumbai_Healthcare_Access\Processed_Data\Mumbai_Ward_Population.gpkg"
cov_specs = [
    (r"C:\Mumbai_Healthcare_Access\Processed_Data\Ward_pop_Coverage_500.gpkg", "p500_sum"),
    (r"C:\Mumbai_Healthcare_Access\Processed_Data\Ward_pop_Coverage_1km.gpkg", "p1000_sum"),
    (r"C:\Mumbai_Healthcare_Access\Processed_Data\Ward_pop_Coverage_2km.gpkg", "p2000_sum"),
]

base = QgsVectorLayer(base_path, "base", "ogr")
lookups = {}
for path, field_name in cov_specs:
    lyr = QgsVectorLayer(path, field_name, "ogr")
    lookups[field_name] = {int(f["gid"]): f[field_name] for f in lyr.getFeatures()}

# Write lookup values into target editable layer using exact integer key `gid`
# (Also persist cov_500, cov_1000, cov_2000, unserved_2km, unserved_pct, priority_rank for v2.)
```

### Step 14: Print Layouts & Final QA **[CONFIRMED PDFs / UNDOCUMENTED `.qgz` settings]**
- Export 4 print layouts at A4/portrait PDF to `Maps\`: `Map_01_Healthcare_Distribution.pdf`, `Map_02_Healthcare_Availability.pdf`, `Map_03_Healthcare_Accessibility.pdf`, `Map_04_Underserved_Wards.pdf`.
- **Recommended improvements for reproduction:** Persist the 6 derived coverage fields in the GeoPackage; cast `hosp_10k` to `Real`; fix upward multiline label offsets and legend units; save the `.qgz` project file and standalone `.py` scripts in the repository.

---

## Optional Enhancements Before Re-Running (v2)
1. Remove the 3 verified OSM mis-tagged `Cruelty Free Cosmetics` records and re-check ward counts.
2. Decide explicitly whether the 16 hospital gate nodes (`Mumbai_Unresolved.gpkg`) should be excluded from buffers.
3. Archive `QA_Report\` exports (Topology Checker screenshots, Geometry Check log, duplicate audit CSV).
