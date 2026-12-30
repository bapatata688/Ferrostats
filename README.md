# FERROSTATS: Google Cloud Medallion Data Lakehouse (BigQuery + Dataform SQLX) & Streaming Ingestion Pipeline

<p align="center">
  <img src="assets/logo.png" alt="FERROSTATS Logo" width="200" />
</p>

<p align="center">
  <strong>Data Engineering Portfolio Project: Automated Medallion Data Lakehouse (Bronze / Silver / Gold) in Google BigQuery, Declarative SQLX Orchestration with Google Dataform, Analytical Window Modeling (80/20 Pareto, DOI, ROP), and &lt;$1/mo FinOps Governance.</strong>
</p>

<p align="center">
  <a href="https://www.credly.com/badges/e27fea72-5eaf-47ee-a43c-43faa3a8fb10"><img src="https://img.shields.io/badge/Google%20Cloud%20Certified-Associate%20Data%20Practitioner-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="GCP Certified Associate Data Practitioner" /></a>
  <a href="https://cloud.google.com/bigquery"><img src="https://img.shields.io/badge/Google%20BigQuery-Medallion%20Lakehouse-38bdf8?style=for-the-badge&logo=googlecloud&logoColor=white" alt="BigQuery" /></a>
  <a href="https://cloud.google.com/dataform"><img src="https://img.shields.io/badge/Google%20Dataform-SQLX%20%26%20Assertions-38bdf8?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Dataform" /></a>
  <a href="https://lookerstudio.google.com/"><img src="https://img.shields.io/badge/Looker%20Studio-Star%20Schema%20BI-38bdf8?style=for-the-badge&logo=googlelooker&logoColor=white" alt="Looker Studio" /></a>
  <a href="finops/gcp_free_tier_policy.json"><img src="https://img.shields.io/badge/FinOps-%3C%241%20USD%2Fmo%20Always%20Free%20Tier-10b981?style=for-the-badge" alt="FinOps" /></a>
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python%203.11-ETL%20%26%20Streaming%20Ingestion-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" /></a>
</p>

<p align="center">
  <strong>Language / Idioma:</strong> <strong>English</strong> | <a href="README.es.md">Versión en Español</a>
</p>

> [!IMPORTANT]
> **Project Scope & Engineering Honesty (Aligned with Spec-Driven Development):**  
> - **Medallion ELT Pipeline (`BigQuery` + `Dataform SQLX`):** Built an event-driven streaming ingestion pipeline (`insert_rows_json`) with UUID idempotency into **7 Bronze** tables, **3 Silver** views deduplicated via window functions with automated data-quality assertions, and **3 Gold** star-schema marts; deployed on **Cloud Run** and the **BigQuery Free Tier** at **<$1/month**.  
> - **SDD, AI-Assisted SQL & BI:** Defined **7 specifications (`spec_01`–`spec_07`)** and data contracts (**Spec-Driven Development**), established **4 inventory KPIs** (80/20 Pareto ABC, burn rate, days of inventory, reorder point), **validated the AI-assisted SQL window-function models**, and delivered a **3-page Looker Studio** executive dashboard fed by the operational FastAPI + SQLite WAL POS/warehouse app (`/pos` and `/`).

---

## Cloud Data Platform & Live Resources

| Data Platform Layer | Resource / Live Link | Technical Scope |
|---|---|---|
| **1. Analytical BI Layer (Looker Studio)** | [**Official FERROSTATS 3-Page Looker Studio Report**](https://datastudio.google.com/reporting/2389e684-fc9b-431d-9c56-487b3067eb87/page/p_dwbfqrtk8d) | Connected natively to BigQuery Gold Star Schema marts (`fct_daily_sales`, `mart_inventory_pareto_abc`, `dim_products`). |
| **2. Cloud Data Lakehouse (GCP)** | **Project:** `ferrostats` (`US` / `us-central1`)<br>**Dataform Repo:** `ferrostats-pipeline` (`main-workspace`) | **Bronze:** 7 raw immutable tables<br>**Silver:** 3 SQLX curated views + DQ assertions<br>**Gold:** 3 Star Schema analytical tables |
| **3. Upstream OLTP Event Producer (Cloud Run)** | [**POS Transaction Producer (`/pos`)**](https://ferrostats-bi-platform-s72yk4nsvq-uc.a.run.app/pos) • [**Inventory Audit & ROP View (`/`)**](https://ferrostats-bi-platform-s72yk4nsvq-uc.a.run.app) | Scale-to-zero edge simulator (`<50 ms` ACID SQLite WAL + UUID idempotency) that streams live events into `ferrostats_bronze`. |

---

## 1. Architecture & Data Lineage (OLTP Edge $\to$ BigQuery Medallion $\to$ BI)

<p align="center">
  <img src="assets/capturas/architecture_flow_en.png" alt="End-to-End Architecture Diagram" width="900" />
</p>

```mermaid
flowchart TD
    subgraph SOURCE["1. Upstream OLTP Event Producer (Cloud Run Edge — <$1/mo)"]
        SIM["Synthetic Retail Event Producer (/pos & /)\n- Deterministic Seed (180 Sales, 30 SKUs)\n- SQLite WAL BEGIN IMMEDIATE Lock (<50 ms)\n- Guarded Stock Decrement & UUID Idempotency"]
        STREAM["Event-Driven Streaming Client (bigquery_sync.py)\n- BigQuery Streaming API (insert_rows_json)\n- Non-blocking fallback + deterministic row_ids"]
    end

    subgraph LAKEHOUSE["2. Google BigQuery Medallion Data Lakehouse (<$1/mo Free Tier)"]
        subgraph BRONZE["Bronze Layer (ferrostats_bronze — 7 Immutable Raw Tables)"]
            B1["raw_sales (180+ txns)\nraw_sale_items (271+ lines)"]
            B2["raw_products (30 SKUs)\nraw_categories (6) & raw_suppliers (6)"]
            B3["raw_inventory_movements (294+ logs)\nraw_users (4)"]
        end

        subgraph SILVER["Silver Layer (ferrostats_silver — 3 Dataform SQLX Views & Assertions)"]
            S1["stg_sales\n- SAFE.PARSE_TIMESTAMP\n- QUALIFY ROW_NUMBER() Deduplication\n- Assertions: uniqueKey, nonNull, total >= 0"]
            S2["stg_sale_items\n- Historical COGS & Line Profit Math\n- QUALIFY ROW_NUMBER() Deduplication\n- Assertions: quantity > 0, subtotal >= 0"]
            S3["stg_products\n- Enriched Catalog + Lead Time\n- Canonical stock_status (OPTIMAL, LOW_STOCK, OUT_OF_STOCK)\n- Assertions: price >= cost, stock >= 0"]
        end

        subgraph GOLD["Gold Layer (ferrostats_gold — 3 Materialized Star Schema Marts)"]
            G1["fct_daily_sales\nDaily grain by (date_key, category_code)\nGross Revenue, COGS, Profit & Margin %"]
            G2["mart_inventory_pareto_abc\nRolling 30d Window Functions:\n80/20 ABC Class, Burn Rate, DOI & ROP"]
            G3["dim_products\nConformed SKU-to-Name Catalog Dimension\nUnit Margins, Suppliers & Aisle Locations"]
        end
    end

    subgraph BI["3. Business Intelligence & Consumption Layer"]
        LOOKER["Google Looker Studio (3-Page Executive Dashboard)\n- Page 1: Revenue, COGS & Gross Margin Evolution\n- Page 2: 80/20 Pareto Matrix, Burn Rate & Replenishment Priority\n- Page 3: Working Capital Valuation by ABC Class"]
    end

    SIM -->|Commit Event| STREAM
    STREAM -->|tabledata.insertAll| BRONZE
    BRONZE -->|Dataform SQLX Compilation| SILVER
    SILVER -->|Star Schema Materialization| GOLD
    GOLD -->|Native BigQuery Connector| LOOKER
```

---

## 2. Medallion Lakehouse Engineering in Google BigQuery & Dataform

The core of the project resides in [`dataform/`](dataform/) and [`app/etl/`](app/etl/), implementing a three-tier Medallion architecture orchestrated via declarative **SQLX**:

### 2.1 Layer Breakdown (`Bronze` $\to$ `Silver` $\to$ `Gold`)

| Layer | BigQuery Dataset | Object Name & Type | Grain & Transformations | Data Quality Assertions (`ferrostats_assertions`) |
|---|---|---|---|---|
| **Bronze** | `ferrostats_bronze` | `raw_sales`<br>`raw_sale_items`<br>`raw_products`<br>`raw_categories`<br>`raw_suppliers`<br>`raw_inventory_movements`<br>`raw_users`<br>*(7 Raw Tables)* | Append-only landing tables populated via the Google Cloud BigQuery Python SDK (`insert_rows_json` / Streaming API in [`bigquery_sync.py`](app/etl/bigquery_sync.py)) with ADC credentials and batch sync ([`sync_sqlite_to_bigquery.py`](scripts/sync_sqlite_to_bigquery.py)). Preserves immutable historical cost/price snapshots. | Schema enforcement on ingestion. |
| **Silver** | `ferrostats_silver` | [`stg_sales.sqlx`](dataform/definitions/silver/stg_sales.sqlx)<br>*(View)* | 1 row per `sale_id`. Type casting (`INT64`, `FLOAT64`, `TIMESTAMP`), `date_key` extraction, net margin derivation, and streaming deduplication via `QUALIFY ROW_NUMBER() OVER (PARTITION BY sale_id ORDER BY sale_timestamp DESC) = 1`. | `uniqueKey: ["sale_id"]`<br>`nonNull: ["sale_id", "transaction_uuid", "sale_timestamp", "total_amount_usd"]`<br>`rowConditions: ["total_amount_usd >= 0", "total_cost_usd >= 0"]` |
| **Silver** | `ferrostats_silver` | [`stg_sale_items.sqlx`](dataform/definitions/silver/stg_sale_items.sqlx)<br>*(View)* | 1 row per `sale_item_id`. Computes historical line COGS (`quantity * unit_cost_snapshot_usd`) and line gross profit (`subtotal_usd - item_cogs_usd`) with `QUALIFY ROW_NUMBER()` deduplication. | `uniqueKey: ["sale_item_id"]`<br>`nonNull: ["sale_item_id", "sale_id", "product_id", "quantity"]`<br>`rowConditions: ["quantity > 0", "subtotal_usd >= 0"]` |
| **Silver** | `ferrostats_silver` | [`stg_products.sqlx`](dataform/definitions/silver/stg_products.sqlx)<br>*(View)* | 1 row per `product_id`. Joins `raw_products` with deduplicated `raw_categories` and `raw_suppliers`, computes unit margin, and standardizes `stock_status` (`OUT_OF_STOCK`, `LOW_STOCK`, `OPTIMAL`). | `uniqueKey: ["product_id"]`<br>`nonNull: ["product_id", "sku", "product_name", "unit_cost_usd", "unit_price_usd"]`<br>`rowConditions: ["unit_cost_usd > 0", "unit_price_usd >= unit_cost_usd", "current_stock >= 0"]` |
| **Gold** | `ferrostats_gold` | [`fct_daily_sales.sqlx`](dataform/definitions/gold/fct_daily_sales.sqlx)<br>*(Table)* | 1 row per `(date_key, category_code)`. Pre-aggregates daily transactions, units sold, `gross_revenue_usd`, `cogs_usd`, `gross_profit_usd`, and `gross_margin_pct` for sub-second Looker Studio time series. | `uniqueKey: ["date_key", "category_code"]`<br>`nonNull: ["date_key", "category_code", "gross_revenue_usd"]` |
| **Gold** | `ferrostats_gold` | [`mart_inventory_pareto_abc.sqlx`](dataform/definitions/gold/mart_inventory_pareto_abc.sqlx)<br>*(Table)* | 1 row per `product_id`. Computes 30-day rolling revenue, cumulative Pareto % (`abc_class` `A`/`B`/`C`), `daily_burn_rate`, `days_of_inventory_left` (DOI), `recommended_reorder_qty` (ROP), and inventory valuation at cost/retail. | `uniqueKey: ["product_id"]`<br>`nonNull: ["product_id", "sku", "abc_class", "stock_status"]` |
| **Gold** | `ferrostats_gold` | [`dim_products.sqlx`](dataform/definitions/gold/dim_products.sqlx)<br>*(Table)* | 1 row per `product_id`. Conformed catalog dimension mapping `sku` business keys to English `product_name`, `category_name`, `supplier_name`, `aisle_location`, and `catalog_margin_pct`. | `uniqueKey: ["product_id"]`<br>`nonNull: ["sku", "product_name", "category_name"]` |

---

## 3. Analytical SQL: 80/20 Pareto Window Functions, DOI & Reorder Point (ROP)

In [`dataform/definitions/gold/mart_inventory_pareto_abc.sqlx`](dataform/definitions/gold/mart_inventory_pareto_abc.sqlx), supply chain indicators are computed dynamically in BigQuery without hardcoded category thresholds:

### 3.1 Monotonic Cumulative Revenue Window (`ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`)
```sql
WITH pareto_calc AS (
  SELECT
    b.*,
    SUM(b.revenue_30d_usd) OVER() AS total_revenue_all,
    SUM(b.revenue_30d_usd) OVER(
      ORDER BY b.revenue_30d_usd DESC, b.units_sold_30d DESC, b.product_id ASC
      ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_revenue
  FROM
    products_base b
),
pareto_enriched AS (
  SELECT
    pc.*,
    ROUND(SAFE_DIVIDE(pc.running_revenue, NULLIF(pc.total_revenue_all, 0)) * 100.0, 2) AS cumulative_rev_pct,
    ROUND(pc.units_sold_30d / 30.0, 3) AS daily_burn_rate
  FROM
    pareto_calc pc
)
SELECT
  product_id, sku, product_name, category_name, aisle_location,
  current_stock, min_stock, stock_status,
  cumulative_rev_pct,
  CASE
    WHEN cumulative_rev_pct <= 80.0 THEN 'A'
    WHEN cumulative_rev_pct <= 95.0 THEN 'B'
    ELSE 'C'
  END AS abc_class
FROM pareto_enriched;
```
> **Why `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` with tie-breaking?**  
> In BigQuery Standard SQL, an `ORDER BY` inside `SUM() OVER()` defaults to `RANGE`, which groups tied revenue values together into a single jump. Explicitly specifying `ROWS` with a deterministic tie-breaker (`units_sold_30d DESC, product_id ASC`) guarantees a strictly monotonic cumulative curve across all 30 SKUs.

### 3.2 Burn Rate, Days of Inventory (DOI), and Lead-Time Reorder Point (ROP)
$$\text{Daily Burn Rate} = \frac{\text{Units Sold (30d)}}{30.0}, \qquad \text{DOI (Days)} = \frac{\text{Current Stock}}{\text{Daily Burn Rate}}$$

$$\text{Recommended Reorder Qty} = \max\Big(\text{Min Stock} + \lceil\text{Burn Rate} \times \text{Lead Time}\rceil + \lceil\text{Burn Rate} \times 15\rceil - \text{Current Stock},\; \text{Min Stock},\; 5\Big)$$

When `current_stock <= min_stock`, the formula automatically scales the replenishment order to cover the minimum threshold, expected demand during the supplier's delivery lead time (`lead_time_days`), and a **15-day safety buffer**.

---

## 4. OLTP-to-OLAP Ingestion Integrity & FinOps Engineering (<$1/mo)

### 4.1 Edge Concurrency & Idempotency Rules ([`app/api/routes_pos.py`](app/api/routes_pos.py))
- **Immediate Write Serialization (`BEGIN IMMEDIATE`):** Prevents `SQLITE_BUSY` read-to-write upgrade deadlocks under concurrent requests.
- **Guarded Atomic Stock Decrement (`0%` Overselling):**
  ```sql
  UPDATE products
  SET current_stock = current_stock - ?, updated_at = ?
  WHERE product_id = ? AND current_stock >= ?;
  ```
  If `cursor.rowcount == 0`, the transaction triggers an immediate `ROLLBACK` and returns `HTTP 409 Conflict`.
- **UUID Idempotency Replay:** Every transaction requires a client `transaction_uuid`. Retrying a committed UUID returns `HTTP 200 OK` with `Idempotent-Replay: true` without double-decrementing stock or emitting duplicate rows to BigQuery.

### 4.2 Ultra-Low-Cost (<$1/mo) GCP FinOps Architecture ([`finops/gcp_free_tier_policy.json`](finops/gcp_free_tier_policy.json))
By replacing persistent Cloud SQL instances and Serverless VPC Connectors with scale-to-zero Cloud Run containers, Cloud Run ADC credentials, and BigQuery Free Tier datasets, the platform operates at **<$1/mo**:

| GCP Service | Always Free Tier Limit | FERROSTATS Footprint | Estimated Cost |
|---|---|---|:---:|
| **Google BigQuery** | 10 GB storage + 1 TB query scan / mo | < 50 MB storage + < 25 MB scan / mo (pre-aggregated Gold tables) | **$0.00 USD** |
| **Google Dataform** | Free SQLX repositories & workspaces | 1 repository (`ferrostats-pipeline`) | **$0.00 USD** |
| **Google Looker Studio** | Free BI reporting & native connector | 3-page dashboard connected to `ferrostats_gold` | **$0.00 USD** |
| **Google Cloud Run** | 2M requests + 360,000 vCPU-sec / mo | Portfolio / low-traffic footprint (`--min-instances 0`, `<3 s` cold start) | **$0.00 USD** |
| **Google Artifact Registry** | 0.5 GB container storage / mo | Kept `< 0.3 GB` via automated image digest pruning in `deploy_gcp.ps1` | **<$0.10 USD** |
| **Cloud SQL & VPC Connectors** | *Prohibited (Fixed hourly billing)* | Replaced by edge SQLite WAL + BigQuery Python SDK streaming (ADC) | **$0.00 USD** |
| **Total Monthly Platform Cost** | **Always Free Tier + Minimal Registry Overhead** | **End-to-end Lakehouse + BI + Edge Producer** | **<$1/mo** |

### 4.3 Key Architectural Decisions & Engineering Trade-offs (ADR)

| Engineering Decision | Problem / Constraint | Solution Implemented | Trade-off & Production Evolution Path |
|---|---|---|---|
| **ADR-01: Append-Only Bronze + `QUALIFY ROW_NUMBER()` in Silver** | BigQuery's `tabledata.insertAll` streaming buffer blocks `UPDATE`/`DELETE` DML for up to 90 minutes and uses *at-least-once* delivery (possible duplicate retries). | Keep `ferrostats_bronze` strictly immutable (*append-only*) and deduplicate downstream in `ferrostats_silver` views via `QUALIFY ROW_NUMBER() OVER (PARTITION BY id ORDER BY timestamp DESC) = 1`. | Eliminates streaming buffer lock errors and preserves full audit history while guaranteeing 100% unique keys in Silver/Gold. |
| **ADR-02: Virtual Views in Silver vs. Materialized Tables in Gold** | Materializing every intermediate layer duplicates storage and adds latency; querying raw views directly from BI scans excessive bytes per dashboard load. | Configure Silver (`stg_*`) as virtual **Views** (`0 MB` extra storage, always up-to-date) and Gold (`fct_*`, `mart_*`, `dim_*`) as **Materialized Tables** (`<25 MB/mo` scanned by Looker Studio). | Optimal balance between zero intermediate storage bloat and sub-second BI query responsiveness. |
| **ADR-03: Explicit `ROWS` Framing in 80/20 Pareto Window SQL** | In BigQuery Standard SQL, `SUM(rev) OVER(ORDER BY rev DESC)` defaults to `RANGE`, which merges SKUs with tied revenue into a single jump and distorts ABC cutoffs. | Enforce `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` with a deterministic tie-breaker (`ORDER BY revenue_30d_usd DESC, units_sold_30d DESC, product_id ASC`). | Guarantees a strictly monotonic row-by-row cumulative revenue curve across all 30 SKUs. |
| **ADR-04: Historical Cost Snapshot (`unit_cost_snapshot_usd`)** | Computing historical profit by joining `sale_items` against `products.unit_cost_usd` corrupts past COGS whenever a supplier updates prices (SCD Type 1 overwrite). | Freeze `unit_cost_snapshot_usd` and `unit_price_usd` on each `raw_sale_items` row at checkout time, computing `item_cogs_usd` in Silver from the immutable snapshot. | Preserves 100% accounting accuracy for historical Gross Margin (`30.48%` baseline) regardless of future catalog cost changes. |
| **ADR-05: Edge SQLite WAL (`BEGIN IMMEDIATE`) + Non-Blocking Streaming** | Cloud SQL (`~$25/mo`) + Serverless VPC Connector (`~$15/mo`) incur `~$40/mo` in fixed idle costs; standard SQLite `DEFERRED` locks cause `SQLITE_BUSY` deadlocks under concurrency. | Combine in-container SQLite `WAL` (`BEGIN IMMEDIATE` serialization + deterministic startup seed) with non-blocking event-driven streaming (`bigquery_sync.py` via `insert_rows_json`) using Cloud Run ADC credentials. | Achieves `<50 ms` ACID commits at `<$1/mo`. For multi-branch commercial scale, the OLTP layer can evolve to Cloud SQL / AlloyDB + Datastream without changing Silver/Gold SQLX models. |

---

## 5. Engineering Ownership & Spec-Driven Development (SDD) Honesty

Every layer of the platform was governed by formal specifications ([`specs/`](specs/)) and validated end-to-end, clearly distinguishing **human architectural ownership** from **AI-assisted implementation**:

| Layer / Component | Engineering Ownership | Implementation Details |
|---|---|---|
| **Specs, Data Contracts & Medallion Architecture** | **Defined by Author**<br>*(Diego Alejandro Escobar Barahona)* | Dataset topology (`7 Bronze`, `3 Silver`, `3 Gold`), table grains, SDD specifications (`specs/`), and KPI business formulas (80/20 Pareto ABC, Burn Rate, DOI, ROP). |
| **Dataform SQLX Models & Window-Function SQL** | **AI-Assisted SQL, Validated & Audited by Author**<br>*(Governed by SDD & Data Quality Assertions)* | Author defined the schemas, deduplication rules (`QUALIFY ROW_NUMBER()`), and `ROWS BETWEEN` framing; validated the AI-assisted `.sqlx` queries against BigQuery (`US`) and automated `uniqueKey`/`nonNull`/`rowConditions` assertions. |
| **GCP FinOps (`<$1/mo`), Cloud Run & Looker Studio BI** | **Engineered & Delivered by Author**<br>*(Diego Alejandro Escobar Barahona)* | Serverless scale-to-zero deployment (`deploy_gcp.ps1`), Artifact Registry pruning (`<0.3 GB`), BigQuery Free Tier governance, and the 3-page Looker Studio executive dashboard. |
| **Backend API (`FastAPI`), 3NF Schema & ACID Concurrency** | **Specified via SDD + AI-Assisted, Verified by Author**<br>+ *Automated QA (`smoke_test.py`)* | REST endpoints (`routes_pos.py`, `routes_inventory.py`, `routes_analytics.py`), Pydantic validation, RBAC guards, `BEGIN IMMEDIATE` locking, guarded stock updates, and `transaction_uuid` idempotency. |
| **Operational POS & Warehouse Frontend (`app/static/*.html`, `*.js`, `*.css`)** | **SDD + AI-Assisted Scaffolding, Audited & Integrated by Author**<br>*(Governed by [`spec_05`](specs/spec_05_commit_5_frontend_bi_pos_and_mobile.md))* | Vanilla HTML/CSS/JS single-page interfaces (`/pos` cashier checkout & `/` warehouse aisle audit) consuming the FastAPI REST APIs with cart state, HTTP `409` handling, and real-time KPI rendering. |

---

## 6. Data Platform & Pipeline Visual Showcase

| Pipeline Stage | Technical Preview |
|---|---|
| **1. Google Cloud Dataform (SQLX DAG)**<br>*Compiled Medallion dependency graph (`raw_*` $\to$ `stg_*` $\to$ Gold marts & assertions)* | ![Dataform Console](assets/capturas/compiled_dag.png) |
| **2. Google BigQuery Data Warehouse**<br>*`ferrostats_bronze` (7 raw tables), `ferrostats_silver` (3 views), and `ferrostats_gold` (3 Star Schema marts)* | ![BigQuery Console](assets/capturas/datasets_bigquery.png) |
| **3. Looker Studio BI — Page 1 (Sales Fact)**<br>*Powered by `ferrostats_gold.fct_daily_sales`: Revenue, COGS, and gross margin trends* | ![Looker Page 1](assets/capturas/looker_studio_1.png) |
| **4. Looker Studio BI — Page 2 (Pareto & DOI)**<br>*Powered by `ferrostats_gold.mart_inventory_pareto_abc`: 80/20 ABC matrix, Burn Rate & DOI* | ![Looker Page 2](assets/capturas/looker_studio_2.png) |
| **5. Looker Studio BI — Page 3 (Capital Valuation)**<br>*Powered by `dim_products` & `mart_inventory_pareto_abc`: Working capital valuation by ABC class* | ![Looker Page 3](assets/capturas/looker_studio_3.png) |
| **6. Upstream Source A — POS Event Producer (`/pos`)**<br>*Synthetic OLTP checkout generator streaming sales into `ferrostats_bronze.raw_sales`* | ![POS Event Producer](assets/capturas/ferrostats_pos.png) |
| **7. Upstream Source B — Inventory & ROP Monitor (`/`)**<br>*Aisle stock audit and replenishment priority table streaming movements into `raw_inventory_movements`* | ![Inventory Audit & ROP](assets/capturas/ferrostats_warehouse.png) |

---

## 7. Repository Structure (Data Engineering First)

```text
ferrostats/
├── dataform/                      # [CORE] Google Cloud Dataform Medallion Pipeline (SQLX)
│   ├── definitions/
│   │   ├── sources/               # 7 BigQuery Bronze source declarations (sources.js)
│   │   ├── silver/                # 3 Silver views + DQ assertions (stg_sales, stg_sale_items, stg_products)
│   │   └── gold/                  # 3 Gold Star Schema marts (fct_daily_sales, mart_inventory_pareto_abc, dim_products)
│   ├── package.json               # Dataform dependency configuration
│   └── workflow_settings.yaml     # GCP project (ferrostats) and dataset defaults (US)
├── scripts/                       # [CORE] Cloud Synchronization, Compilation & FinOps Automation
│   ├── sync_sqlite_to_bigquery.py # Batch extraction & ingestion from local OLTP to BigQuery Bronze
│   ├── deploy_dataform_models.py  # Compiles Silver views & Gold Star Schema tables in BigQuery
│   ├── sync_dataform_to_gcp.py    # Pushes SQLX definitions to GCP Dataform workspace via REST API
│   ├── smoke_test.py              # End-to-end HTTP & UUID idempotency verification suite
│   ├── verify_zero_cost.ps1       # Automated GCP FinOps quota & billing auditor
│   └── emergency_kill_switch.ps1  # Instant service scale-down for billing contingencies
├── data/
│   └── seeds/                     # Master deterministic English CSV seeds (30 SKUs, 6 categories, 6 suppliers)
├── app/
│   ├── etl/
│   │   ├── bigquery_sync.py       # Event-driven BigQuery Streaming API client (insert_rows_json)
│   │   └── local_pipeline.py      # Local Star Schema compiler & 6 Data Quality assertions
│   ├── db/
│   │   ├── schema_oltp.sql        # 3NF transactional database DDL
│   │   ├── schema_olap.sql        # Local Star Schema analytical DDL
│   │   └── seed_loader.py         # Deterministic synthetic generator (180 historical sales, Seed=2026)
│   ├── api/                       # FastAPI Ingestion & Observability Endpoints
│   └── static/                    # SDD Synthetic Event Producer UI (POS & Warehouse Simulator)
├── finops/
│   └── gcp_free_tier_policy.json  # Machine-readable <$1/mo FinOps guardrails
├── specs/                         # Formal Spec-Driven Development (SDD) Architectural Blueprints (01–07)
└── deploy_gcp.ps1                 # Scale-to-zero Cloud Run deployment & Artifact Registry pruning
```

---

## 8. Quickstart: Run the ETL & Sync to Google BigQuery

```bash
# 1. Install dependencies
pip install --no-cache-dir -r requirements.txt

# 2. Generate deterministic 30-SKU catalog, 180 historical sales & run local DQ assertions
python -m app.db.seed_loader

# 3. Synchronize raw tables to BigQuery Bronze & compile Silver/Gold Dataform models
python scripts/sync_sqlite_to_bigquery.py
python scripts/deploy_dataform_models.py
python scripts/sync_dataform_to_gcp.py

# 4. (Optional) Launch the local event producer server & run idempotency smoke tests
python -m uvicorn app.main:app --host 0.0.0.0 --port 8080
python scripts/smoke_test.py
```

---

## 9. Author & Contact

- **Author:** Diego Alejandro Escobar Barahona — *Data Engineer*
- **Certification:** [Google Cloud Certified — Associate Data Practitioner](https://www.credly.com/badges/e27fea72-5eaf-47ee-a43c-43faa3a8fb10) (Credential ID: `23e3584a246f4c149f26fea03cebcbbb`)
- **LinkedIn:** [linkedin.com/in/diego-escobar-dev](https://www.linkedin.com/in/diego-escobar-dev)
- **Email:** `diegoalejandroescobarahona1@gmail.com`
- **License:** [MIT License](LICENSE)
