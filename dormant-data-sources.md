# Dormant Enterprise Data Sources Analysis

*Modeled on Eon.io's approach of identifying and activating underutilized backup/infrastructure data*

---

## What Eon.io Proved

Eon.io ($4B valuation, $300M Series D) built a business on a single insight: enterprises already have enormous data assets — cloud snapshots, database backups, replication logs — but treat them as **write-once insurance policies** rather than live, queryable resources. By converting static AWS/Azure/GCP snapshots into Apache Parquet data lakes with Delta Lake/Iceberg metadata catalogs, Eon turns dormant backup storage into a searchable, AI-ready foundation without any new data collection.

The playbook: **find data that's already being generated, stored, or transited — but not activated.**

---

## Dormant Data Sources Identified in This Codebase

### 1. CDN-Hosted Media Assets (`content.journohq.com`)

**What it is:** 685 JPG images hosted on a remote CDN, ranging from full-resolution originals (~100–400KB) to thumbnails (~1KB each). Named by UUID (e.g., `001F1F3C776F41E4B827A8B63C625CAF.jpg`).

**Why it's dormant:** The CDN serves these images on request but no local inventory, metadata catalog, or backup exists. If the CDN goes down or the account lapses, all media is unrecoverable from this repository.

**Eon-style activation:**
- Create a manifest/catalog of all media UUIDs with associated journal entry metadata (location, date, title)
- Pull images to an object store (S3/GCS) with lifecycle policies
- Extract EXIF metadata (already partially supported by `load-image-exif-map.js`) to enrich a searchable index
- Cost: ~$0.023/GB/month in S3 Standard for the ~100MB corpus

---

### 2. Geographic/Location Data Embedded in HTML

**What it is:** Every journal entry embeds `locationLat` and `locationLng` coordinates used by Mapbox to render markers. The Australia 2018 journal covers Hong Kong → Australia with dozens of geo-tagged stops.

**Why it's dormant:** The coordinates exist only in rendered HTML and Mapbox API calls — never extracted into a structured dataset. The Mapbox access token (`pk.eyJ1Ijoiam91cm5vIiwiYSI6InVIa1lseDQifQ...`) is used purely for display.

**Eon-style activation:**
- Extract all lat/lng pairs + entry metadata into a GeoJSON FeatureCollection or CSV
- Build a queryable geographic index (PostGIS, DuckDB with spatial extensions, or a simple GeoParquet file)
- Enable spatial queries: "all entries within 50km of Sydney", "route reconstruction", timeline-based geographic analytics
- This becomes a dataset for trip-planning AI features without any new data collection

---

### 3. Third-Party Tracking Data Streams (One-Way Flows)

**What it is:** Multiple analytics and monetization services receive user behavior data from the app but the app captures none of it locally:

| Service | What it collects | Integration file |
|---------|-----------------|-----------------|
| Google Analytics | Page views, sessions, referrers | `analytics.js` |
| Facebook Pixel (`834088086735418`) | User actions, demographics | `main.js` |
| VigLink | Affiliate link clicks, conversions | `vglnk.js` |
| Tynt.com | Content copy/paste events | `afsh.js` |
| Scorecard Research | Audience measurement beacons | HTML inline |
| Lotame DMP | User segments (`AYAH_F1=Lotame`) | CAPTCHA integration |

**Why it's dormant:** Data flows OUT to six separate third-party systems with no aggregation, no local copy, no unified view.

**Eon-style activation:**
- Export Google Analytics data to BigQuery (free GA4 native integration) → queryable dataset
- Use Facebook Marketing API to pull aggregated pixel event data into a data warehouse
- Replace VigLink with a self-hosted redirect tracker to own affiliate click data
- Unify all six streams into a single event schema (e.g., Apache Iceberg table on S3) — exactly what Eon does with cloud provider snapshots

---

### 4. The `.orig` Archive Directory (34MB Dormant Snapshot)

**What it is:** `/home/user/jurno/Journo | Australia_files.orig/` — a 34MB snapshot of the original Australia 2018 journal, sitting alongside the current "Explore & Remember" version. Contains:
- `index_data/` — ShareThis library scripts
- `the-barkat-are-doing-hong-kong--australia-33528_data/` — original entry data
- `the-barkat-are-doing-hong-kong--australia-33528_data_002/` — Angular, jQuery, Lodash, Most.js, Raven

**Why it's dormant:** This is literally a backup — captured via browser save — but it's unindexed, unversioned (beyond git), and provides no diff/delta visibility into what changed between the original and current versions.

**Eon-style activation:**
- Diff the `.orig` vs. current HTML to extract a changelog (what entries were added/removed/edited)
- Build a structured "snapshot history" — the same concept Eon applies to cloud snapshots: incremental, deduplicated, queryable
- Convert the nested JS bundles (`t_data/t_data/t_.js`) into a structured extraction to recover any data embedded in those files

---

### 5. Social Graph Data (ShareThis + Facebook + Buffer)

**What it is:** `st.js` (131KB ShareThis library) + Facebook SDK + Buffer integration track sharing actions: which entries get shared, to which platforms, by which users.

**Why it's dormant:** Social engagement events fire client-side and are consumed by ShareThis/Facebook servers, but no engagement data (share counts, click-throughs, virality scores) is persisted locally or associated with specific journal entries.

**Eon-style activation:**
- Use ShareThis Publisher API or Facebook Graph API to pull historical engagement metrics per URL
- Associate engagement scores with journal entries in the geographic index (#2 above)
- Result: a dataset showing which travel destinations/content types drive the most sharing — useful for content recommendation without collecting new data

---

### 6. Mapbox API Usage Logs

**What it is:** The Mapbox access token `pk.eyJ1Ijoiam91cm5vIiwiYSI6InVIa1lseDQifQ.MXbP1ePL8lDdFHHtBBlZ_Q` is used for tile fetching and map rendering at `a.tiles.mapbox.com/v4`.

**Why it's dormant:** Mapbox logs all API calls (tile requests, geocoding, etc.) in the Mapbox account dashboard. These logs show which map regions users actually view/zoom into — a signal of genuine user interest in specific geographic areas.

**Eon-style activation:**
- Export Mapbox usage logs via the Mapbox Statistics API
- Identify which geographic bounding boxes receive the most tile requests (proxy for user engagement with specific regions)
- Cross-reference with entry locations to build a "geographic interest heatmap" from existing API traffic

---

## Summary: The Eon Playbook Applied

| Eon.io (Cloud) | Jurno Equivalent | Data Type |
|----------------|-----------------|-----------|
| AWS/Azure/GCP snapshots | CDN media assets | Binary blobs |
| Database backup files | HTML-embedded geo coordinates | Structured |
| Cross-region replication logs | Third-party analytics streams | Event streams |
| Unused snapshots on dev instances | `.orig` archive directory | Version history |
| Cloud provider audit logs | Mapbox API usage logs | Access logs |
| CloudTrail / Activity logs | Facebook/ShareThis engagement | Social signals |

**The key insight**: None of these require new data collection instrumentation. Like Eon, the activation work is **cataloging, converting to queryable formats, and building a unified access layer** over data that already exists.

---

## Recommended First Steps

1. **Catalog the CDN** — Write a scraper that inventories all image URLs from the HTML, downloads them, and generates a manifest with entry associations. ~2 hours of work, prevents total media loss.

2. **Extract the GeoJSON** — Parse `locationLat`/`locationLng` from all entry HTML. Output a GeoParquet file. Enables all future spatial queries.

3. **Connect GA4 → BigQuery** — Zero-cost integration that activates all historical analytics data as a queryable SQL dataset.

4. **Diff `.orig` vs current** — Run `diff` on the two HTML versions and structure the output as a changelog. Establishes version history without any new tooling.

These four steps mirror Eon's core product: converting dormant data into a unified, queryable, AI-ready layer — without touching primary infrastructure.
