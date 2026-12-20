# QGIS Report Directory

Programmatically generated QGIS environment, layer metadata, schema, and map preview exports derived directly (read-only) from the existing project files.

| File / Folder | Description |
|---|---|
| `qgis_environment_info.txt` | Exact installed QGIS, Python, GDAL, GEOS, and PROJ version details |
| `layer_metadata_report.csv` | Metadata inventory of all 59 geospatial files (2 rasters, 1 GeoJSON, 55 GeoPackages) |
| `final_layer_schema.csv` | Exact 17-field attribute schema, null counts, example values, and type notes for `Mumbai_Final_Healthcare_Analysis.gpkg` |
| `Map_Previews/*.png` | 300 dpi PNG previews rendered directly from `Maps/Map_01`–`Map_04` PDFs |

*Note: The original `.qgz` project file, standalone `.py` scripts, and raw QuickOSM query logs were not archived in this directory. These files do not replace the original `.qgz` print layouts.*
