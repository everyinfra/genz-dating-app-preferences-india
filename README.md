# Gen-Z Consumer Dating App Behavior & Preferences Survey (India)

> Structured consumer survey on mobile dating app adoption, preferences, and engagement patterns — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-500-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-17-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`500` total rows, `0.0 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/genz-dating-app-preferences-india/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `GenZ_DatingApp_Data.parquet` | 500 | 0.01 MB | [Download Parquet](https://github.com/everyinfra/genz-dating-app-preferences-india/release |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `GenZ_DatingApp_Data.parquet` | 500 | 0.01 MB | User_ID, Age, Gender, Location, Education |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/genz-dating-app-preferences-india/releases/download/v2026.12/GenZ_DatingApp_Data.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("GenZ_DatingApp_Data.parquet")
```

## Schema Preview (`GenZ_DatingApp_Data.parquet`)

| Column | Parquet Type |
| --- | --- |
| `User_ID` | `VARCHAR` |
| `Age` | `VARCHAR` |
| `Gender` | `VARCHAR` |
| `Location` | `VARCHAR` |
| `Education` | `VARCHAR` |
| `Occupation` | `VARCHAR` |
| `Primary_App` | `VARCHAR` |
| `Secondary_Apps` | `VARCHAR` |
| `Usage_Frequency` | `VARCHAR` |
| `Daily_Usage_Time` | `VARCHAR` |
| `Reason_for_Using` | `VARCHAR` |
| `Satisfaction` | `VARCHAR` |
| `Challenges` | `VARCHAR` |
| `Desired_Features` | `VARCHAR` |
| `Preferred_Communication` | `VARCHAR` |
| `Partner_Priorities` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-genzdat-c&utm_source=github&utm_medium=dataset&utm_campaign=genz-dating-app-preferences-india) for structured `reddit` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset ak0212/gen-z-datingindia and original public platform records) and enriched with reproducible refresh tooling._
