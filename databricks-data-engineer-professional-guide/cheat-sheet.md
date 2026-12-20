# Cheat Sheet — Databricks Certified Data Engineer Professional

**Print it / keep it open the night before. Recall only — no new learning on exam day.**
60 scored MCQs · 120 min · USD 200 · English only · 2 years valid · 9 Oct 2026 version

## Weights (memorise these)
Code 23% · Cost/Perf 15% · Ingestion 12% · Manipulation 12% · Monitoring 10% · Debugging/Deploying 10% · Security 8% · Governance 5% · Modeling 5%
Top 4 = 62%. Smallest 3 combined = 18%.

---

## 1 · Developing Code — Python & SQL (23%)

```sql
-- Lakeflow Declarative Pipeline: streaming table (incremental, append-only source)
CREATE STREAMING TABLE bronze_raw AS
SELECT * FROM cloud_files('/mnt/raw', 'json');

-- Materialized view: full refresh, queryable result (use for Silver/Gold)
CREATE MATERIALIZED VIEW silver_clean AS
SELECT * FROM bronze_raw WHERE amount > 0;

-- Plain Delta table: use when you need UPDATE / DELETE / MERGE
CREATE TABLE gold_orders (order_id BIGINT, total DOUBLE) USING DELTA;

-- Expectations — what happens to a bad row
-- @dlt.expect_or_fail("not_null_id", "id IS NOT NULL")   -- FAILS the pipeline
-- @dlt.expect_or_drop("valid_amount", "amount > 0")      -- DROPS the bad row
-- @dlt.expect("valid_amount", "amount > 0")              -- WARN only, keeps row
-- Quarantine = expect_or_drop + a separate table capturing the dropped rows
```

```python
# AUTO CDC — ordered change events, keyed by business key
# SCD Type 1: upsert latest value, NO history.  SCD Type 2: new version row, history kept.
# AUTO CDC needs: source (streaming), keys, sequence_by (change order), stored_as_scd_type
# SCD2 join: join fact to the dimension version whose effective interval contains the event date.

# Pure, testable transform — no hard-coded writes
def clean(df):
    return df.filter("amount > 0").withColumn("city", F.upper("city"))
df.transform(clean)   # composable, unit-testable on small in-memory fixtures

# Widgets (notebooks) vs job parameters (Jobs)
dbutils.widgets.text("date", "null")
date = dbutils.widgets.get("date")
# Jobs: pass parameters at run time; parameter overrides fix a failed run without editing the job.

# UDFs: SQL UDF (simple, in SQL), Python UDF (flexible), pandas UDF (vectorised, Arrow),
# Unity Catalog function (governed, reusable across notebooks). Pick by scope, not habit.
```

**Jobs control flow:** task dependencies gate downstream on upstream success. `run_if` controls whether a task runs after a failure. Repair runs re-run failed tasks only. **Compute:** scheduled ETL = dedicated Jobs compute (never a shared interactive / personal all-purpose cluster). Serverless = no cluster management, libraries from the declared environment, not from a laptop install. **Packaging:** reusable code ships as a versioned **wheel**, never pasted notebook cells. **Streaming:** watermark = event-time bound for state eviction; checkpoint = exactly-once progress; never delete a checkpoint casually.

**Output modes:** Append = new rows only, once a window closes. Update = changed aggregates emitted each trigger (revisions). Complete = whole result rewritten each trigger.

---

## 2 · Cost & Performance Optimization (15%)

```sql
-- Liquid clustering — PREFERRED for managed Unity Catalog tables
CREATE TABLE t (id BIGINT, ts TIMESTAMP, amount DOUBLE) CLUSTER BY AUTO;
ALTER TABLE t CLUSTER BY AUTO;   -- predictive optimization adapts keys from query patterns
-- Predictive optimization: enables/uses automatic OPTIMIZE + VACUUM decisions for eligible tables.
-- Do NOT combine with ZORDER on the same table — they are ALTERNATIVES.

-- Partitioning: only for low-cardinality, stable filters (e.g. date). High-cardinality ID = many small files.
-- Z-order: CREATE TABLE ... ; OPTIMIZE t ZORDER BY (customer_id);  -- use only if NOT liquid clustering.

OPTIMIZE my_table;                    -- compacts LIVE small files
OPTIMIZE my_table WHERE date >= '2026-01-01';  -- predicate: compact only a partition range
VACUUM my_table RETAIN 168 HOURS;     -- deletes UNUSED files ONLY — does NOT compact live data
                                      -- 168h = 7 days default. Too aggressive = breaks time travel + streaming readers.
DESCRIBE HISTORY my_table;
SELECT * FROM my_table VERSION AS OF 3;   -- time travel
ALTER TABLE my_table SET TBLPROPERTIES (delta.enableChangeDataFeed = true);  -- CDF for incremental reads
-- Deletion vectors: row-level deletes without rewriting whole files (faster DELETE, some read overhead).
```

**Joins:** broadcast the *small* dimension (`/*+ BROADCAST(dim) */` / broadcast hint) — avoids shuffling the large fact. Sort-merge shuffles both sides. **Skew:** one partition dominates → AQE skew-join handling splits large shuffled partitions. **Query profile:** read shuffle bytes, scan / pruning metrics, spill — a huge shuffle with a tiny dimension = missed broadcast. **Photon:** vectorised engine, faster scans/aggregates. **Caching:** cache the *small, reused* side, never the large fact. **Delta layout:** many tiny files = OPTIMIZE; many files scanned despite selective filters = clustering / data skipping not working.

---

## 3 · Data Ingestion & Acquisition (12%)

```sql
-- Auto Loader: incremental, stored progress — never re-scan the whole folder
SELECT * FROM cloud_files('/mnt/raw', 'csv',
  map('cloudFiles.inferColumnTypes', 'true'));
-- Lakeflow read_files: same idea (incremental with stored progress).
-- Schema inference: inferColumnTypes true; unexpected fields go to the rescued data column
-- (rescuedDataColumn) — inspect it, don't silently drop it.

-- Binary data: bytes + file metadata
SELECT * FROM binaryFile('/mnt/images');   -- CSV/JSON parsers cannot represent binary payloads

-- CSV: embedded commas/quotes need the CSV parser's quote + escape rules (and multiLine if
-- records span lines). Splitting on commas in code corrupts amounts and addresses.
```

**Sources:** files → Auto Loader / `read_files`; message buses → Kafka / Kinesis / Pub/Sub (offsets = exactly-once progress, checkpointed); database CDC → **Lakeflow Connect** (SQL Server, MySQL, PostgreSQL) + AUTO CDC; external DB read without copying → **Lakehouse Federation** (Unity Catalog connection + foreign catalog, scoped credentials). **Sharing:** Delta Sharing / Open Sharing / Clean Rooms — share governed data without copying the table. **Rule:** if the question says "without copying all tables", the answer is Federation, not a nightly copy.

---

## 4 · Data Manipulation (12%)

```sql
-- Prior / next row per group
LAG(delay)  OVER (PARTITION BY route ORDER BY ts) AS prev_delay
LEAD(delay) OVER (PARTITION BY route ORDER BY ts) AS next_delay

-- Ranking: rank = ties same + GAP after tie. dense_rank = ties same, NO gap. row_number = never ties.
RANK()       OVER (ORDER BY sales DESC)
DENSE_RANK() OVER (ORDER BY sales DESC)
NTILE(4)     OVER (ORDER BY sales DESC)   -- quartiles / buckets

-- Window frames: ROWS = physical rows; RANGE = rows with equal ORDER BY values.
-- Default frame can surprise you with ties — state the frame when ties matter.

-- VARIANT: semi-structured JSON in a typed column
SELECT parse_json(payload) FROM t;       -- STRICT: fails the whole load on malformed JSON
SELECT try_parse_json(payload) FROM t;   -- TOLERANT: NULL on malformed -> route NULLs to quarantine
SELECT variant_get(parse_json(payload), '$.city') FROM t;

-- AI functions
SELECT ai_query('llm', prompt) FROM t;  -- ask the model; ai_generate_text is a different function
```

**Expectations in Lakeflow pipelines:** fail = pipeline fails; drop = bad row dropped (quarantine it separately); warn = row kept, warning logged. **Joins at scale:** broadcast small side, watch skew, never cross-join then filter.

---

## 5 · Monitoring and Alerting (10%)

```sql
-- Who accessed what (governance investigation)
SELECT * FROM system.access.audit
WHERE event_date >= current_date() - 7;

-- Cost attribution (group by tag / warehouse / user)
SELECT * FROM system.billing.usage;

-- Slow / failing SQL: query history (statement timings + outcomes) + query profile
-- (scan, pruning, shuffle bytes). A jobs list CANNOT isolate warehouse SQL.
-- Pipeline quality: pipeline event log — quality / error records name the violated expectation.
```

**Surfaces:** system tables = audit + billing + query history; pipeline event log = expectations; Jobs API / CLI / SDK = run status, list runs, repair; Lakehouse alerts = threshold alerts on a query (e.g. mean temperature > 120). **Rule:** match the question to the surface — "who" = audit, "how much" = billing, "slow SQL" = query history + profile, "which expectation" = event log.

---

## 6 · Debugging and Deploying (10%)

```bash
# Declarative Automation Bundles (DABs) — databricks.yml at the PROJECT ROOT is the bundle identity
databricks bundle validate -t prod    # READ-ONLY preflight — CI first, catches invalid refs, deploys NOTHING
databricks bundle deploy -t prod
databricks bundle run -t prod my_job
# bundle validate BEFORE bundle run/deploy. Running first defeats the preflight.
```

**Debugging — where to look first:**

| Symptom | Look first |
|---|---|
| Slow / failing SQL | Query history + query profile (scan, pruning, shuffle bytes, spill) |
| Executor OOM | Executor logs, partition / aggregation state — NOT driver memory |
| Pipeline expectation failed | Pipeline event log (quality / error records) |
| Tiny files, slow scans | OPTIMIZE / automatic compaction (not VACUUM) |
| Skewed join, one partition dominates | AQE skew-join handling, broadcast small side |
| Who accessed a table | `system.access.audit` |
| Cost spike | `system.billing.usage` |
| Bad bundle | `bundle validate` output, `databricks.yml` |
| Wrong run inputs | Repair run with parameter overrides (re-runs failed tasks only) |

**Deploying:** Git folders = reviewable branches, synchronised changes. Deploy via a **dedicated CI service principal** — never a personal token (tied to one employee's lifecycle). Dependency conflict = resolve transitive constraints and build a tested, compatible set — more workers / memory never fixes a version conflict. Paths via packaged code + bundle variables, never hard-coded workspace paths.

---

## 7 · Security and Compliance (8%)

```sql
-- Right-to-erasure: DELETE from storage, in EVERY copy in scope (Bronze + Silver + Gold + logs)
DELETE FROM my_table WHERE customer_id = 123;
-- A view filter is NOT erasure. Renaming in a dashboard is NOT erasure.
```

**ABAC:** policy by **governed tag** — applies automatically to new columns carrying that tag. **Masking** hides column values; **row filter** hides rows — different tools, don't swap them. **Least privilege:** grant only what's needed. **Ownership ≠ read access:** owner manages the object; a reader only gets SELECT. **PII:** never log raw PII; mask it in outputs and in logs.

---

## 8 · Data Governance (5%)

```sql
COMMENT ON TABLE my_table IS 'Orders, one row per order, grain = order_id';
-- Comments = MEANING (human explanation). Tags = CLASSIFICATION (structured, searchable, drives policy).
-- After ALTER TABLE ADD COLUMN, update the comment — stale metadata misleads analysts.
```

**Permission inheritance:** schema-level grants are inherited by child objects, **including future objects**. Grant at the catalog vs schema level = different scope — pick the narrowest scope that covers the need. **Ownership:** one owner manages definitions; other teams read. A catalog description is not a grant.

---

## 9 · Data Modeling (5%)

```sql
-- Materialized view: precomputed, refreshed result (query it like a table)
CREATE MATERIALIZED VIEW gold_daily AS SELECT date, store, SUM(amount) FROM silver GROUP BY date, store;
-- Metric view: governed, reusable metric definitions (one definition of a metric, used everywhere)
-- Use a metric view when Finance + Marketing must agree on a metric; a materialized view when you need speed.
```

**Rules:** conformed dimension = one shared definition of region/customer across facts. **Semi-additive:** balances sum across accounts, **not** across daily snapshots — use end-of-period aggregation (summing daily snapshots double-counts). **SCD Type 2:** join the fact to the dimension version whose effective interval contains the event date; keep a current flag for the latest version. **Fact grain:** one row per business event, stated explicitly. **Table layout:** large tables — liquid clustering on the filter columns, not high-cardinality partitioning.

---

## Traps — Say Them Out Loud Before the Exam
1. VACUUM ≠ OPTIMIZE. 2. ZORDER + liquid clustering = alternatives. 3. `parse_json` fails, `try_parse_json` NULLs. 4. Driver memory ≠ executor OOM. 5. Jobs list ≠ query history. 6. Comment ≠ tag. 7. SCD1 latest-only, SCD2 history. 8. `rank` gaps, `dense_rank` doesn't. 9. Partitioning by high-cardinality ID = many small files. 10. Masking ≠ row filter. 11. View filter ≠ erasure. 12. `bundle validate` is read-only; `bundle run` executes. 13. Wheel, not pasted cells. 14. Jobs compute, not a personal cluster. 15. Federation = no copy. Full list: `traps.md` (50 traps).
