# Cheat Sheet — Databricks Certified Data Engineer Professional

One page. Print it / keep it open the night before. No new learning on exam day — this is recall only.

## Exam Facts
60 scored MCQs · 120 min · USD 200 · English only · 2 years valid · 9 Oct 2026 version

## Weights (memorise these)
Code 23% · Cost/Perf 15% · Ingestion 12% · Manipulation 12% · Monitoring 10% · Debugging/Deploying 10% · Security 8% · Governance 5% · Modeling 5%

## Delta Lake

```sql
-- Optimise: compact small files (live data)
OPTIMIZE my_table;
OPTIMIZE my_table ZORDER BY (customer_id);  -- only if NOT using liquid clustering

-- Liquid clustering (managed tables, preferred)
CREATE TABLE t (...) CLUSTER BY AUTO;
ALTER TABLE t CLUSTER BY AUTO;  -- predictive optimization adapts keys

-- Vacuum: deletes UNUSED files only — does NOT compact live data
-- Too aggressive = breaks time travel. Align retention with audit needs.
VACUUM my_table RETAIN 168 HOURS;

-- Time travel / history
SELECT * FROM my_table VERSION AS OF 3;
DESCRIBE HISTORY my_table;

-- Erasure (right-to-erasure)
DELETE FROM my_table WHERE customer_id = 123;

-- Change data feed
ALTER TABLE my_table SET TBLPROPERTIES (delta.enableChangeDataFeed = true);
```

## Spark / SQL — Manipulation

```sql
-- Prior row per group
LAG(delay) OVER (PARTITION BY route ORDER BY ts) AS prev_delay

-- Rank: ties same, GAP after tie. Dense_rank: ties same, NO gap.
RANK() OVER (ORDER BY sales DESC)
DENSE_RANK() OVER (ORDER BY sales DESC)

-- VARIANT: strict vs tolerant
SELECT parse_json(payload) FROM t;          -- fails on malformed JSON
SELECT try_parse_json(payload) FROM t;      -- NULL on malformed -> route NULLs to quarantine
SELECT variant_get(parse_json(payload), '$.city') FROM t;

-- AI functions
SELECT ai_query('llm', prompt) FROM t;
```

```python
# Pure, testable transform
def clean(df):
    return df.filter("amount > 0").withColumn("city", F.upper("city"))

df.transform(clean)  # composable, unit-testable on small fixtures

# Widgets vs job parameters — widgets are for notebooks; job params are for Jobs
dbutils.widgets.text("date", "null")
date = dbutils.widgets.get("date")
```

## Lakeflow — Pipelines, Jobs, Connect, CDC

```sql
-- Lakeflow Declarative Pipeline (formerly Delta Live Tables)
CREATE STREAMING TABLE bronze_raw AS
SELECT * FROM cloud_files('/mnt/raw', 'json');

CREATE MATERIALIZED VIEW silver_clean AS
SELECT * FROM bronze_raw WHERE amount > 0;

-- Expectation: fail / drop / quarantine
-- @dlt.expect_or_drop("valid_amount", "amount > 0")
-- @dlt.expect_or_fail("not_null_id", "id IS NOT NULL")
```

```python
# AUTO CDC — SCD Type 1 = latest only, SCD Type 2 = history
# Lakeflow AUTO CDC keyed by business key, ordered by change event
# SCD1: upsert latest value. SCD2: new version row, effective interval contains event date.
```

```sql
-- Auto Loader / incremental files
SELECT * FROM cloud_files('/mnt/raw', 'csv',
  map('cloudFiles.inferColumnTypes', 'true'));
-- Lakeflow read_files: same idea, incremental with stored progress
```

- **Jobs:** task dependencies gate downstream on upstream success; parameter overrides fix a failed run's inputs without editing the definition; repair runs re-run failed tasks only.
- **Lakeflow Connect:** CDC from SQL Server / MySQL / PostgreSQL into Bronze.
- **Lakehouse Federation:** Unity Catalog connection + foreign catalog — query remote DB without copying all tables.
- **Streaming:** watermark evicts late-window state; checkpoint = exactly-once progress; output modes: append (new rows only), update (changed aggregates), complete (whole result).

## Unity Catalog — Security & Governance

```sql
-- System tables
SELECT * FROM system.access.audit
WHERE event_date >= current_date() - 7;   -- who accessed what

SELECT * FROM system.billing.usage;        -- cost attribution

-- Comments = meaning. Tags = classification.
COMMENT ON TABLE my_table IS 'Orders, one row per order, grain = order_id';
-- Governed tag -> ABAC policy applies automatically to new tagged columns
-- Masking: hide PII values. Row filter: hide rows. Different tools.
```

- **Least privilege:** grant only what's needed; ownership ≠ read access — owner manages, reader only SELECTs.
- **Permission inheritance:** schema-level grants are inherited by child objects, including future objects.
- **ABAC:** policy by governed tag, not by naming every column.

## Declarative Automation Bundles (DABs)

```bash
# databricks.yml at project root is the bundle identity
databricks bundle validate -t prod    # READ-ONLY preflight — run in CI first
databricks bundle deploy -t prod
databricks bundle run -t prod my_job

# Deploy via a dedicated CI service principal — never a personal token
# Reusable code: versioned wheel. Paths: packaged code + bundle variables, never hard-coded.
# Git folders: reviewable branches, synchronized changes.
```

## Debugging — Where to Look

| Symptom | Look first |
|---|---|
| Slow / failing SQL | Query history + query profile (scan, pruning, shuffle bytes) |
| Executor OOM | Executor logs, partition / aggregation state — NOT driver memory |
| Pipeline expectation failed | Pipeline event log (quality / error records) |
| Tiny files, slow scans | OPTIMIZE / automatic compaction (not VACUUM) |
| Skewed join, one partition dominates | AQE skew-join handling, broadcast small side |
| Who accessed a table | `system.access.audit` |
| Cost spike | `system.billing.usage` |
| Bad bundle | `bundle validate` output, `databricks.yml` |

## Traps — Say Them Out Loud Before the Exam
1. VACUUM ≠ OPTIMIZE. 2. ZORDER + liquid clustering = alternatives. 3. `parse_json` fails, `try_parse_json` NULLs. 4. Driver memory ≠ executor OOM. 5. Jobs list ≠ query history. 6. Comment ≠ tag. 7. SCD1 latest-only, SCD2 history. 8. `rank` gaps, `dense_rank` doesn't. 9. Partitioning by high-cardinality ID = many small files.
