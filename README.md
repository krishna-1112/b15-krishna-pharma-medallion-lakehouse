# BioVanguard Pharma: Commercial Rx & HCP Lakehouse

Batch 15 medallion project on Databricks Free Edition. It loads HCP, drug and prescription files into Bronze, Silver and Gold Delta tables in the `biovanguard_pharma` catalog, with incremental loads and SCD Type 2 history.

| Folder | Contents |
|---|---|
| `notebooks/` | `00_setup` (shared objects and helpers), `01_bronze_ingestion`, `02_silver_cleansing`, `03_gold_modeling`, `04_validation` |
| `data/` | The five source CSV files |
| `dashboard/` | Commercial Rx Executive Dashboard definition |
| `genie/` | Genie space definition and the log of the three questions |
| `docs/` | Implementation document and `evidence/` screenshots |

## Run it

1. Import `notebooks/` into one Databricks workspace folder and run `00_setup`.
2. Upload the files in `data/` to `/Volumes/biovanguard_pharma/source_data/raw/`.
3. Run notebooks `01` to `04` in order with `load_day = 1`, then again with `load_day = 2`.

`04_validation` fails if any check fails. Its Day 1 checks only hold before Day 2 has been loaded. Repeating Day 2 is safe and adds no rows.
