# Databricks Certified Data Engineer Professional — Domain Study Notes

## Exam at a Glance

- **Format:** 60 scored multiple-choice questions, 120 minutes, USD 200, English only.
- **Version:** Current version published 9 October 2026.
- **Passing approach:** This is a practitioner exam, not a trivia test. Almost every question presents a scenario — a pipeline that is slow, a table that is growing, a team that needs access without seeing PII, a job that failed at 2 a.m. — and asks for the *best* action. Memorising a definition is not enough; you must know when to use one tool instead of another, what breaks if you choose the wrong one, and what the trade-off costs.
- **How to use these notes:** Each domain below follows the same pattern: what the exam rewards, core concepts explained in depth, decision rules and when-to-use-what tables, exact SQL and Python code, worked examples, and common traps. Read a domain, then close the notes and explain the decision rules aloud in your own words. If you cannot justify a choice against its alternatives, you do not yet know it well enough for this exam.
- **Terminology used throughout:** Lakeflow Declarative Pipelines (the current name for what was formerly Delta Live Tables), Lakeflow Jobs, Lakeflow Connect, Declarative Automation Bundles (DABs), Unity Catalog, Delta Lake, Photon, serverless compute. Older names appear only where a trap depends on recognising them.
- **A note on scope:** These notes are self-contained. No external reading is required to understand them. Code is written for Databricks Runtime with Unity Catalog enabled, using Spark SQL and Python (PySpark / Structured Streaming) as the exam expects.

### Domain weights

| Domain | Weight | Approx. questions (of 60) |
|---|---|---|
| D1 Developing Code — Python / SQL | 23% | ~14 |
| D2 Cost & Performance | 15% | ~9 |
| D3 Data Ingestion & Acquisition | 12% | ~7 |
| D4 Data Manipulation | 12% | ~7 |
| D5 Monitoring and Alerting | 10% | ~6 |
| D6 Debugging and Deploying | 10% | ~6 |
| D7 Security and Compliance | 8% | ~5 |
| D8 Data Governance | 5% | ~3 |
| D9 Data Modeling | 5% | ~3 |

The weights matter for study time, but not for exam-day triage: a 5% domain still contains questions you can answer in seconds if you know the rule, and a 23% domain contains questions you will miss if you only know syntax. Spend the most time on D1 and D2, but do not skip D8 and D9 — they are the cheapest marks on the paper.

---

## D1 — Developing Code: Python / SQL (23%)

### What the exam rewards

D1 rewards engineers who can build a correct, testable, maintainable pipeline in a declarative framework, not engineers who can write a clever one-off query. The exam tests whether you know what a streaming table, a materialized view, and a plain Delta table each guarantee, when an expectation should fail a pipeline versus merely warn, how AUTO CDC handles deletes and late updates, how a Lakeflow Job orchestrates tasks with real control flow, and how code is packaged, tested, and run on the right compute. If a question gives you a business requirement and four implementation options, the correct answer is usually the one that is declarative, incremental, and recoverable — not the one that is most flexible or most familiar from vanilla Spark.

### Core concepts

#### Lakeflow Declarative Pipelines: the three table types

A Lakeflow Declarative Pipeline is a declarative graph: you declare datasets and their dependencies, and the engine decides execution order, incremental processing, and recovery. You do not write a scheduler, a retry loop, or a manual dependency chain. The three dataset types are the single most tested distinction in D1.

A **streaming table** is for incremental, append-only or change-feed ingestion. It processes only new data since the last run, using Structured Streaming under the hood, and it maintains a checkpoint. It is the right choice for bronze ingestion from Auto Loader, Kafka, or a CDC feed. A streaming table can be the source for downstream streaming tables and materialized views. Its defining property is *incremental state*: it remembers where it stopped.

A **materialized view** is a precomputed query result that is refreshed incrementally when possible, or fully when the query requires it. It is the right choice for silver and gold aggregations, joins, and transformations that you want to query fast without recomputing on every read. A materialized view is always derived from other datasets by a query; you never insert into it directly. Its defining property is *a query, materialised*: the data is the result of the query, kept up to date by the pipeline.

A **Delta table** (a plain table created with `CREATE TABLE ... AS` or written by a job) is a full, managed dataset that you control directly. It is the right choice when you need arbitrary writes, `MERGE`, `DELETE`, `UPDATE`, or manual backfills, or when the data is produced outside a declarative pipeline. Its defining property is *direct control*: you write to it, and nothing refreshes it for you.

| Question to ask | Streaming table | Materialized view | Delta table |
|---|---|---|---|
| Is the source append-only / a change feed? | Yes — ideal | No | Possible, but manual |
| Do I want incremental refresh? | Yes, by design | Yes, when the query allows | No — you manage it |
| Do I write to it directly (`INSERT`, `MERGE`)? | No | No | Yes |
| Is it derived by a query from other tables? | Often, from a source | Always | Sometimes |
| Typical layer | Bronze | Silver / Gold | Any, especially curated / manual |

A common exam trap is a scenario that says "the table must be updated incrementally from Kafka and also support manual corrections with MERGE." That is a contradiction: pick the streaming table for ingestion and a separate downstream table for corrections, or accept a plain Delta table with a streaming write. Do not promise both properties from one object.

#### Expectations: data quality as code

Expectations are declarative data-quality rules attached to a dataset in a pipeline. They are the exam's favourite way to test whether you understand *failure semantics*, because the same rule can have three different behaviours.

- `EXPECT ... ON VIOLATION FAIL UPDATE` — if a row violates the rule, the whole pipeline update fails. Use this when bad data must never land, for example a null primary key in a gold fact table or a negative amount in a financial feed. The cost is availability: one bad row stops everything.
- `EXPECT ... ON VIOLATION DROP ROW` — violating rows are quarantined (dropped from the target) and the pipeline continues. Use this when bad rows are expected and tolerable, for example malformed sensor readings where losing 0.1% of rows is acceptable. The cost is silent data loss if nobody monitors the dropped-row count.
- `EXPECT ... ON VIOLATION WARN` (the default if no action is given) — violating rows are kept, and the violation is recorded in the event log and metrics. Use this when you are profiling a new source and do not yet know what "bad" means. The cost is that nothing is enforced.

```sql
CREATE OR REFRESH STREAMING TABLE bronze_orders (
  CONSTRAINT valid_amount EXPECT (amount > 0) ON VIOLATION DROP ROW,
  CONSTRAINT order_id_not_null EXPECT (order_id IS NOT NULL) ON VIOLATION FAIL UPDATE
)
AS SELECT * FROM STREAMING live.raw_orders;
```

In Python, the same idea uses the `@dlt.expect_or_drop`, `@dlt.expect_or_fail`, and `@dlt.expect` decorators. The exam frequently asks which action to choose for a given tolerance. The decision rule is: **FAIL UPDATE when correctness is non-negotiable, DROP ROW when bad rows are expected and countable, WARN when you are still learning the data.** A trap is choosing FAIL UPDATE for a bronze table fed by an unreliable external source — the pipeline will fail constantly, and the exam expects you to see that DROP ROW or WARN plus an alert is the professional answer.

Expectations are also how you implement quarantine in D1 and D4: a row that fails an expectation with DROP ROW never reaches the target, and its count appears in pipeline metrics. If the question asks for a quarantine table rather than a dropped row, you need a separate branch that selects the violating rows explicitly — expectations alone do not create a quarantine table.

#### AUTO CDC and slowly changing dimensions

AUTO CDC (Change Data Capture) in a declarative pipeline applies a change feed — inserts, updates, and deletes — to a target table, maintaining a slowly changing dimension automatically. You declare the source, the key, the sequence (ordering) column, and the SCD type.

SCD Type 1 overwrites history: the target holds only the current value. Use it for corrections and for attributes where history has no analytical value, such as a customer's corrected email address.

SCD Type 2 preserves history: each change creates a new row with an effective date range, and the old row is closed. Use it when history matters for reporting, such as a customer's region or a product's price at the time of an order. The target needs `__START_AT` and `__END_AT` columns (or your named equivalents) and a current-row flag.

```sql
CREATE OR REFRESH STREAMING TABLE dim_customer_scd2;
APPLY CHANGES INTO LIVE.dim_customer_scd2
FROM STREAMING live.cdc_customer
KEYS (customer_id)
SEQUENCE BY updated_at
COLUMNS * EXCEPT (operation)
STORED AS SCD TYPE 2
TRACK HISTORY ON (region, segment) EXCEPT (email);
```

Key details the exam tests: `KEYS` identifies the business entity; `SEQUENCE BY` orders changes for the same key — without it, a late-arriving update can overwrite a newer one, or an out-of-order delete can resurrect a row; `TRACK HISTORY ON` limits SCD2 versioning to the listed columns, so a change to an untracked column updates the current row in place without creating a new version; `APPLY CHANGES` handles deletes when the source marks them (typically `operation = 'DELETE'`), and a delete in SCD2 closes the current row rather than physically removing history. A trap is using SCD2 for every column: it explodes the dimension with versions for trivial changes. Another trap is omitting `SEQUENCE BY` when the source has no natural ordering — the exam will describe out-of-order delivery and expect you to name the sequence column as the fix.

In Python, `dlt.apply_changes()` is the equivalent. The same rules apply: keys, sequence, SCD type, and tracked columns.

#### Lakeflow Jobs: control flow, not just scheduling

A Lakeflow Job is a directed acyclic graph (DAG) of tasks. Each task can be a notebook, a SQL query, a Python file, a pipeline update, a dbt task, or a run of another job. The exam tests control flow, not just "schedule a notebook at 9 a.m."

- **Dependencies:** a task runs only after its upstream tasks succeed (or, if configured, after they complete regardless of outcome). Use `depends_on` to express a real dependency; do not rely on scheduled start times to order tasks.
- **Conditional runs:** `run_if` lets a task run only on certain upstream outcomes — for example, run a notification task only if the load task fails, or run a downstream task only if the upstream task succeeds. This is how you build alerting and cleanup branches inside a job.
- **For-each tasks:** iterate a task over a list of values (for example, one run per region or per table) without duplicating the job. The exam likes this for "process each of 12 regions" scenarios.
- **Task values:** tasks can pass small values to downstream tasks, so a task that discovers a file list or a partition date can hand it to the next task instead of hard-coding it.
- **Retries and timeouts:** configure retries with a back-off for transient failures, and a timeout so a hung task does not block the job forever. A retry does not fix a logic error — it only helps transient infrastructure failures.
- **Repair and rerun:** a failed job run can be repaired by rerunning only the failed tasks and their downstream dependents, rather than rerunning the whole job. This is faster and cheaper, and it is the correct answer when a question asks how to recover from a mid-job failure without reprocessing successful work.

```yaml
# DABs job fragment (see D6 for full bundle structure)
resources:
  jobs:
    daily_load:
      tasks:
        - task_key: bronze
          pipeline_task:
            pipeline_id: ${resources.pipelines.bronze_pipeline.id}
        - task_key: silver
          depends_on: [{ task_key: bronze }]
          notebook_task:
            notebook_path: /Workspace/silver_transform
        - task_key: notify_on_failure
          depends_on: [{ task_key: silver }]
          run_if: ALL_FAILED
          notebook_task:
            notebook_path: /Workspace/notify
```

#### UDFs, testing, and packaging

A user-defined function (UDF) lets you reuse logic in SQL or Python. The exam distinguishes three scopes, and the trap is using the wrong one. A **session-scoped** UDF exists only in the current session. A **SQL UDF** defined with `CREATE FUNCTION` in Unity Catalog is persisted, governed, and reusable across sessions and users (subject to permissions). A **Python UDF** registered in a notebook is session-scoped unless packaged. For production pipelines, prefer a persisted SQL UDF or a function in a shared Python module packaged as a wheel — not a notebook-defined UDF copied into every notebook.

Testing in D1 means unit tests for transformation logic, not "run the pipeline and look at the output." The professional pattern is: put transformation logic in a plain Python module (a function that takes a DataFrame and returns a DataFrame), write unit tests against small in-memory DataFrames, run them in CI, and only then deploy the pipeline. Pipeline-specific decorators (`@dlt.table`) cannot be unit-tested directly without a pipeline runtime, so the testable logic must be separated from the declarative wrapper. The exam rewards this separation: a question that asks how to test a pipeline transformation expects "extract the logic into a testable function" rather than "run the pipeline on sample data."

A **wheel** (`.whl`) is the standard Python packaging format for shipping code — your shared modules, UDFs, and dependencies — to a cluster or a job. A job task can install a wheel from a workspace path, a Unity Catalog volume, or a package repository. The alternative, `%pip install` inside a notebook, is interactive and fragile: it installs per-session, is not versioned with the job, and can diverge between runs. For a production job, the wheel is the correct answer. A trap is a question where a job fails because a notebook's `%pip install` ran after the import — the fix is to package the code as a wheel and declare it as a job dependency, or to use a cluster-scoped init script / library, not to reorder notebook cells.

#### Compute: serverless vs Jobs vs all-purpose

- **Serverless compute** is fully managed, scales automatically, and bills per second of use. It is the default for Lakeflow Declarative Pipelines, SQL warehouses, and Lakeflow Jobs when you do not need a custom environment. Use it when you want no cluster management and fast startup. Its limitation is that you cannot install arbitrary system libraries or use custom container images in the same way as classic compute.
- **Jobs compute** is a dedicated cluster that starts for a job run and terminates when the run finishes. It is isolated, cost-efficient for scheduled work, and the right choice for production jobs. It does not stay warm between runs, so there is a startup cost.
- **All-purpose compute** is an interactive cluster that stays running for notebooks, exploration, and ad-hoc analysis. It is the most expensive way to run a scheduled job, because you pay for idle time, and it is shared state that can leak between runs. The exam trap is a scheduled production job running on an all-purpose cluster "because it is already running" — the correct answer is to move it to Jobs compute (or serverless).

Decision rule: interactive exploration → all-purpose; scheduled production → Jobs compute or serverless; declarative pipeline → serverless (or Jobs compute if you need a specific runtime). Never run a production schedule on an all-purpose cluster, and never use an interactive cluster as a substitute for a job's retry and alerting.

### Worked example: bronze → silver → gold

A retail company receives orders as JSON files in cloud storage. The requirement: ingest incrementally, drop rows with a null `order_id` or a non-positive `amount`, keep a history of customer region changes, and produce a daily revenue aggregate that analysts can query.

```sql
-- Bronze: streaming table, Auto Loader source, expectations drop bad rows
CREATE OR REFRESH STREAMING TABLE bronze_orders (
  CONSTRAINT order_id_not_null EXPECT (order_id IS NOT NULL) ON VIOLATION FAIL UPDATE,
  CONSTRAINT valid_amount EXPECT (amount > 0) ON VIOLATION DROP ROW
)
AS SELECT * FROM STREAMING read_files(
  '/Volumes/landing/orders',
  format => 'json',
  inferColumnTypes => 'true'
);

-- Silver: materialized view, clean and enrich
CREATE OR REFRESH MATERIALIZED VIEW silver_orders AS
SELECT
  order_id,
  customer_id,
  CAST(order_ts AS TIMESTAMP) AS order_ts,
  amount,
  UPPER(TRIM(region)) AS region
FROM bronze_orders
WHERE order_id IS NOT NULL;

-- Gold: materialized view, daily aggregate
CREATE OR REFRESH MATERIALIZED VIEW gold_daily_revenue AS
SELECT
  DATE(order_ts) AS order_date,
  region,
  COUNT(*) AS order_count,
  SUM(amount) AS total_revenue
FROM silver_orders
GROUP BY DATE(order_ts), region;
```

Why this is correct: bronze is a streaming table because the source is append-only files and must be incremental; silver and gold are materialized views because they are derived queries that should be precomputed; the null `order_id` fails the update because a fact without a key is unusable downstream, while a bad amount drops the row because a single bad amount should not block the day's ingestion. If the requirement changed to "a bad amount must also fail the update," only the `ON VIOLATION` clause changes — the structure stays the same.

### Common traps in D1

1. **Choosing a materialized view for ingestion.** A materialized view cannot read a streaming source incrementally in the same way; if the question says "incremental, append-only source," the answer is a streaming table.
2. **Choosing FAIL UPDATE for a bronze table on an unreliable source.** The pipeline will fail on the first bad row. DROP ROW or WARN plus an alert is the professional choice for bronze.
3. **Forgetting `SEQUENCE BY` in AUTO CDC.** Out-of-order changes will corrupt SCD2 history. Always name the ordering column.
4. **SCD2 on every column.** Version explosion. Use `TRACK HISTORY ON` for the columns whose history matters.
5. **Testing a `@dlt.table` function directly.** Extract the transformation into a plain function and test that. The decorator is wiring, not logic.
6. **Running a scheduled job on all-purpose compute.** It works, but it is the expensive, non-isolated answer. Jobs compute or serverless is correct.
7. **Using `%pip install` as a deployment mechanism.** Package shared code as a wheel and declare it on the job.
8. **Confusing `run_if` with `depends_on`.** `depends_on` says "run after this task"; `run_if` says "run only if the upstream outcome matches this condition." You need both for a failure-notification branch.
9. **Inserting directly into a materialized view.** You cannot. If the question requires direct writes, the object is a Delta table, not a materialized view.
10. **Assuming a streaming table reprocesses all history on every run.** It does not — it processes only new data since the checkpoint, unless you do a full refresh. That is the point of the checkpoint, and it is why a streaming table is cheaper than a full `CREATE TABLE AS` on every run.

---

## D2 — Cost & Performance (15%)

### What the exam rewards

D2 rewards engineers who can make a query fast *and* cheap, and who know which optimisation is appropriate for a given table shape. The exam does not ask you to recite a definition of Photon; it asks you to look at a table that is 10 TB, queried mostly by `event_date` and `customer_id`, with frequent small deletes, and choose between partitioning, Z-ordering, and liquid clustering — and to know that the answer changed when liquid clustering became the recommended default. It also rewards knowing what `OPTIMIZE` and `VACUUM` actually do, when predictive optimization should be left on, and how to read a query profile to find the real bottleneck instead of guessing.

### Core concepts

#### Liquid clustering: CLUSTER BY AUTO

Liquid clustering is Delta Lake's adaptive data layout. You declare `CLUSTER BY` on the columns you filter by most often, and Delta Lake continuously reorganises the data as it is written and optimised, without requiring a full rewrite when the clustering columns change. The recommended form for most tables is `CLUSTER BY AUTO` (also called predictive clustering when managed by predictive optimization), which lets Databricks choose and adapt the clustering keys based on observed query patterns.

```sql
CREATE TABLE events (
  event_id BIGINT,
  event_date DATE,
  customer_id BIGINT,
  amount DECIMAL(10,2)
)
USING DELTA
CLUSTER BY AUTO;

-- Or, with explicit keys when you know the access pattern:
CREATE TABLE events (
  event_id BIGINT,
  event_date DATE,
  customer_id BIGINT,
  amount DECIMAL(10,2)
)
USING DELTA
CLUSTER BY (event_date, customer_id);
```

Liquid clustering replaces partitioning and Z-ordering as the *default* recommendation for new tables. Its advantages: no partition explosion from high-cardinality columns, no need to rewrite the whole table when you change the clustering key, and incremental clustering on write. Its limitation: it is not a substitute for a good filter — a query with no filter on a clustering column still scans the table.

#### Partitioning vs Z-order vs liquid clustering

| Approach | How it works | Best when | Watch out for |
|---|---|---|---|
| **Partitioning** (`PARTITIONED BY`) | Physically separates files by partition column values; queries skip whole partitions | Low-cardinality column, almost always filtered, e.g. `event_date` with daily partitions | High-cardinality columns create thousands of tiny files; a query that does not filter on the partition column scans everything; partition values cannot be changed without rewriting |
| **Z-ordering** (`OPTIMIZE ... ZORDER BY`) | Co-locates related data within files by sorting on multiple columns; enables data skipping | Multi-dimensional filtering, e.g. queries filter by both `customer_id` and `product_id` | Requires a full `OPTIMIZE` rewrite to take effect; changing the Z-order columns requires another full rewrite; less effective than liquid clustering on evolving patterns |
| **Liquid clustering** (`CLUSTER BY`) | Adaptively clusters data on write and during optimisation; keys can change without a full rewrite | Most tables, especially when the filter pattern evolves or the cardinality is moderate to high | Not a magic fix for a missing filter; very small tables gain little; needs `OPTIMIZE` or predictive optimization to apply clustering to existing data |

Decision rule for the exam: **new table, uncertain or evolving access pattern → liquid clustering (`CLUSTER BY AUTO`). Legacy table with a stable, low-cardinality, always-filtered column → partitioning may still be correct, but liquid clustering is usually the safer answer if the question offers it. Multi-column filtering on a large, stable table where a full rewrite is acceptable → Z-order is defensible, but liquid clustering is preferred if the question mentions changing patterns.** A trap is a question that describes a high-cardinality partition column (e.g. partitioning by `customer_id` with millions of customers) and expects you to recognise the small-files problem and choose liquid clustering instead.

#### OPTIMIZE, VACUUM, deletion vectors, and change data feed

`OPTIMIZE` compacts small files into larger ones (target size is typically 1 GB, controlled by the table's target file size) and, for liquid-clustered tables, applies clustering. It does not delete data; it rewrites files. Run it on a schedule (or let predictive optimization do it) for tables with frequent small writes, such as streaming ingestion.

```sql
OPTIMIZE events;
OPTIMIZE events ZORDER BY (customer_id);
```

`VACUUM` removes files that are no longer referenced by the current table version and are older than the retention threshold (default 7 days, 168 hours). It reclaims storage, but it also destroys time travel beyond the retention period. Never set a retention below 7 days without a reason, and never run `VACUUM` with a zero-hour retention in production — you will lose the ability to roll back, and the exam will test that you know it. `VACUUM` does not compact files; that is `OPTIMIZE`'s job. Confusing the two is a classic trap.

**Deletion vectors** are a storage optimisation for `DELETE`, `UPDATE`, and `MERGE` operations. Instead of rewriting an entire file when a few rows are deleted, Delta Lake writes a small deletion vector that marks which rows in the file are deleted. This makes frequent small deletes and updates dramatically faster. Deletion vectors are enabled by default on new tables in recent runtimes. The trade-off is that readers must apply the deletion vector, and very old readers or external tools that do not understand deletion vectors may not be able to read the table. If a question describes "frequent small deletes are slow because each delete rewrites whole files," the answer is deletion vectors (or enabling them), not partitioning.

**Change Data Feed (CDF)** records row-level changes (inserts, updates, deletes) in a Delta table so downstream consumers can read only what changed. Enable it with `delta.enableChangeDataFeed = true`. It is the right choice when a downstream pipeline needs incremental processing of a table that is updated in place, rather than re-reading the whole table. CDF is not the same as a streaming table: CDF is a property of a Delta table that records changes; a streaming table is a pipeline object that processes new data incrementally. They can be used together — a streaming table can read a CDF feed — but they are different concepts.

```sql
ALTER TABLE events SET TBLPROPERTIES (delta.enableChangeDataFeed = true);

-- Read only the changes between two versions
SELECT * FROM table_changes('events', 5, 10);
```

#### Predictive optimization

Predictive optimization is a Unity Catalog managed service that automatically runs `OPTIMIZE` and `VACUUM` on tables that need it, based on observed usage. When it is enabled, you do not need to schedule your own `OPTIMIZE` jobs for most tables. The exam tests the boundary: predictive optimization handles routine compaction and vacuuming, but it does not choose your clustering columns, fix a bad query, or replace a deliberate `OPTIMIZE ... ZORDER BY` when you need a specific layout. The correct answer to "how do I keep my tables optimised without manual jobs?" is usually "enable predictive optimization" (or `CLUSTER BY AUTO` plus predictive optimization), not "schedule a daily OPTIMIZE job for every table." Conversely, if a question says predictive optimization is already on and a table is still slow, the problem is elsewhere — the query, the join, or the filter — not the file layout.

#### Photon, caching, and Adaptive Query Execution

**Photon** is Databricks' native vectorised query engine, written in C++, that accelerates SQL and DataFrame workloads. It is enabled by default on compatible compute (SQL warehouses and Photon-enabled clusters). You do not write Photon code; you benefit from it automatically when your workload is SQL or DataFrame operations that Photon supports. Photon is most effective for aggregations, joins, and scans of Delta / Parquet data. It does not accelerate arbitrary Python UDFs — a Python UDF forces a fallback to the JVM, which is why the exam may describe a slow query with a Python UDF and expect you to recognise that rewriting it as a SQL expression or a SQL UDF would let Photon optimise it.

**Caching** in Databricks has two distinct forms, and the exam confuses them deliberately. The **Delta cache** (also called the disk cache) caches Parquet data on the cluster's local SSDs, so repeated scans of the same data are faster. It is automatic on compatible compute and is most effective when the same data is scanned repeatedly. The **result cache** (for SQL warehouses) caches query results, so an identical query run again returns instantly — but only if the underlying data has not changed and the query is identical. Neither cache helps the first run of a query, and neither helps if the data changes constantly. A trap is a question that says "the query is slow the first time but fast the second time" — that is caching working as intended, not a problem to fix.

**Adaptive Query Execution (AQE)** is Spark's runtime query optimiser. It adjusts the query plan at runtime based on actual data sizes: it can coalesce shuffle partitions, switch a sort-merge join to a broadcast join when one side turns out to be small, and handle skew by splitting skewed partitions. AQE is enabled by default in Databricks Runtime. You should not disable it to "make the plan predictable" — the exam expects you to leave it on and to know that it is the mechanism that fixes many join problems automatically.

**Broadcast joins** are the manual complement to AQE: when you *know* one side of a join is small (typically under 10 MB by default, configurable with `spark.sql.autoBroadcastJoinThreshold`), you can hint Spark to broadcast it to all executors, avoiding a shuffle. Use `broadcast()` in Python or the `/*+ BROADCAST(t) */` hint in SQL. The trap is broadcasting a large table: it will spill, cause driver or executor memory pressure, or fail outright. Broadcast only when you are confident the table is small and will stay small.

**Skew** is when one join key or partition has far more rows than the others, so one task runs far longer than the rest. Symptoms in the query profile: one task with a much longer duration, much more data read, or a spill. Fixes, in order: let AQE handle it (it can split skewed partitions automatically); add salting (append a random suffix to the skewed key on both sides and explode it); or filter out the skewed key and handle it separately. Do not answer "increase the number of partitions" for skew — it does not help if one key still dominates a single partition.

#### Reading a query profile

The query profile (in the SQL editor or the Spark UI's SQL tab) shows the physical plan, the time spent in each operator, the rows and bytes read, and whether data was spilled to disk. The exam's performance questions are often, in disguise, query-profile questions: the correct fix depends on *where* the time went.

- **Most time in scan, large bytes read, low selectivity:** the query is scanning too much data. Fix the filter, the clustering / partitioning, or the file layout — not the join.
- **Most time in a shuffle / exchange, large shuffle write:** the join or aggregation is shuffling too much data. Consider a broadcast join, a different join order, or reducing the data before the shuffle (filter early, aggregate early).
- **One task much slower than the rest:** skew. See above.
- **Spill to disk:** not enough memory for the operation, often a large sort or a large broadcast. Increase memory, reduce the data, or avoid the broadcast.
- **Photon not used for a stage:** the stage contains an operation Photon does not support, often a Python UDF. Rewrite as SQL.

The rule is: **read the profile before optimising.** A question that gives you profile symptoms and asks for the fix is testing whether you can map symptom to cause, not whether you can list optimisations.

### Worked example: fixing a slow daily report

A daily report joins a 10 TB `events` table (partitioned by `customer_id`, 2 million distinct customers) to a 50 MB `customers` dimension, filters by `event_date = current_date()`, and takes 40 minutes. The query profile shows a huge scan and a shuffle.

Diagnosis: partitioning by `customer_id` created millions of tiny files and does not help a query that filters by `event_date`. The join shuffles the 10 TB table because the dimension is not broadcast. The fix, in order:

```sql
-- 1. Recreate with liquid clustering on the filter columns
CREATE TABLE events_v2
USING DELTA
CLUSTER BY (event_date, customer_id)
AS SELECT * FROM events;

-- 2. Let predictive optimization maintain it; or run OPTIMIZE on a schedule
-- 3. Broadcast the small dimension in the query
SELECT /*+ BROADCAST(c) */ e.event_id, c.segment, SUM(e.amount)
FROM events_v2 e
JOIN customers c ON e.customer_id = c.customer_id
WHERE e.event_date = CURRENT_DATE()
GROUP BY e.event_id, c.segment;
```

After the fix, the scan skips data by `event_date`, the clustering co-locates `customer_id`, and the broadcast avoids shuffling the fact table. If the report still shows one slow task, check for a skewed `customer_id` (a single customer with millions of events) and salt that key.

### Common traps in D2

1. **Partitioning by a high-cardinality column.** Millions of tiny files, slow metadata, no skipping benefit. Use liquid clustering.
2. **Running `VACUUM` to compact files.** `VACUUM` deletes old files; `OPTIMIZE` compacts them. They are not interchangeable.
3. **Setting `VACUUM` retention to 0 hours in production.** You lose time travel and the ability to roll back. The default 7 days exists for a reason.
4. **Broadcasting a large table.** A broadcast join is only for a table you know is small. A large broadcast spills or fails.
5. **Disabling AQE.** AQE fixes skew and join selection at runtime. Leave it on.
6. **Blaming the join when the scan is the problem.** Read the query profile: if the scan dominates, fix the filter and layout first.
7. **Scheduling a manual `OPTIMIZE` for every table when predictive optimization is available.** Use the managed service for routine maintenance; reserve manual `OPTIMIZE` for specific layout needs.
8. **Expecting caching to help a first run.** Caches help repeated reads of unchanged data, not the first scan.
9. **Using a Python UDF in a hot query and expecting Photon to accelerate it.** Photon does not accelerate Python UDFs. Rewrite as SQL.
10. **Choosing Z-order when the access pattern is evolving.** Z-order requires a full rewrite to change keys; liquid clustering adapts. Prefer liquid clustering for new tables.

---

## D3 — Data Ingestion & Acquisition (12%)

### What the exam rewards

D3 rewards engineers who can get data into the lakehouse reliably, with the right schema handling, from any source — files, queues, CDC feeds, or another system — and who know what happens when the source misbehaves. The exam tests Auto Loader's guarantees, the difference between a streaming source and a batch source, how to handle a schema that changes, how to rescue malformed data instead of losing it, and how to read from a system you do not own without copying all of its data. The correct answer is almost always the incremental, schema-aware, recoverable option.

### Core concepts

#### Auto Loader and `read_files`

**Auto Loader** (`cloudFiles` in Python, `read_files` in SQL) incrementally ingests files from cloud storage as they arrive. It discovers new files efficiently (using a directory listing or a cloud notification queue), infers the schema, and processes only new files. It is the standard way to build a bronze layer from files, and the exam expects you to choose it over a manual `list files → read → write` loop or a scheduled full scan.

```python
df = (spark.readStream
  .format("cloudFiles")
  .option("cloudFiles.format", "json")
  .option("cloudFiles.schemaLocation", "/Volumes/checkpoints/orders_schema")
  .option("cloudFiles.inferColumnTypes", "true")
  .load("/Volumes/landing/orders"))
```

```sql
CREATE OR REFRESH STREAMING TABLE bronze_orders AS
SELECT * FROM STREAMING read_files(
  '/Volumes/landing/orders',
  format => 'json',
  inferColumnTypes => 'true'
);
```

Key options the exam tests: `cloudFiles.schemaLocation` (where the inferred schema is stored — without it, schema inference restarts on every run and can drift); `cloudFiles.inferColumnTypes` (infer real types instead of treating everything as a string); `cloudFiles.schemaEvolutionMode` (how to handle new columns — `addNewColumns`, `failOnNewColumns`, `rescue`, or `none`); and `cloudFiles.maxFilesPerTrigger` (throttle ingestion for a large backlog). A trap is a pipeline that re-reads all files on every run — the cause is usually a missing or changed schema location, or using a batch read instead of a streaming read.

`read_files` is the SQL equivalent of Auto Loader and is the form the exam uses in SQL questions. It supports the same options as named parameters. If a question shows a SQL pipeline reading files, look for `read_files` — a plain `SELECT * FROM parquet.` read is a batch read and will not incrementally ingest.

#### Streaming sources: Kafka, Kinesis, Pub/Sub

Kafka, Kinesis, and Pub/Sub are message queues, not files. You read them with Structured Streaming, and the exam tests the same principles for all three: the source is unbounded, ordering is per-partition (not global), and you must handle offsets and checkpoints.

```python
df = (spark.readStream
  .format("kafka")
  .option("kafka.bootstrap.servers", "broker:9092")
  .option("subscribe", "orders")
  .option("startingOffsets", "latest")
  .load())
```

The value is a binary `key` and `value`; you must cast and parse it (typically JSON) before you can use it. `startingOffsets = "latest"` processes only new messages; `"earliest"` reprocesses from the beginning. A trap is using `"earliest"` on a production topic with years of history and expecting a fast start. Another trap is assuming global ordering across Kafka partitions — there is none; ordering is only within a partition, and your `SEQUENCE BY` in AUTO CDC (D1) is how you restore order downstream.

**Watermarks** apply to streaming sources: a watermark is a threshold that says "we will wait this long for late data, then we consider the window closed." For example, `.withWatermark("event_ts", "10 minutes")` means data arriving more than 10 minutes late for a window is dropped. The exam tests the trade-off: a longer watermark waits longer for late data (more complete, but more state and later output); a shorter watermark outputs sooner but drops more late data. A watermark does not make late data arrive; it defines how long you are willing to wait for it.

#### Lakeflow Connect and CDC

**Lakeflow Connect** is Databricks' managed connector for ingesting from operational databases (MySQL, PostgreSQL, SQL Server, Oracle, and others) and SaaS applications (Salesforce, Workday, and others) into the lakehouse. It handles the initial snapshot and ongoing change data capture (CDC) — inserts, updates, and deletes — without you writing a custom CDC pipeline. Use Lakeflow Connect when the source is a database or SaaS application and you want managed, incremental ingestion with schema handling. Do not write a custom JDBC polling loop when Lakeflow Connect supports the source; the exam will present a custom polling solution as the wrong answer and Lakeflow Connect as the right one.

For databases that Lakeflow Connect does not support, the fallback is a CDC feed via a streaming table and `APPLY CHANGES` (D1), or a JDBC read for a one-off snapshot. A JDBC read is a batch operation: it does not incrementally capture changes, and a full JDBC read on every run is expensive. The exam trap is a daily full JDBC extract presented as "incremental" — it is not incremental unless it filters by a watermark column (e.g. `updated_at > last_run`) or uses a CDC mechanism.

#### Binary files, CSV, and schema handling

`binaryFile` reads files as binary content — the file path, modification time, length, and the raw bytes. Use it when you need to ingest images, PDFs, or other non-tabular files, or when you need file-level metadata before parsing. It is not a way to read CSV or JSON; for those, use the appropriate format.

CSV is the exam's favourite source of parsing traps. The options that matter:

```python
(spark.read
  .option("header", "true")
  .option("quote", '"')
  .option("escape", '"')
  .option("multiLine", "true")
  .option("inferSchema", "true")
  .csv("/Volumes/landing/data.csv"))
```

- `quote` is the character that encloses a field (usually `"`); `escape` is the character that escapes a quote inside a quoted field (often also `"` — a doubled quote `""` inside a quoted field means a literal quote). If the file uses a different quote or escape character and you do not set it, fields will be split incorrectly and rows will be misaligned.
- `multiLine = true` allows a quoted field to contain a newline. Without it, a newline inside a quoted field is treated as the end of the row, and the file is corrupted from that point on. The cost is slower parsing, but correctness comes first.
- `inferSchema` infers types; without it, everything is a string. In Auto Loader, the equivalent is `inferColumnTypes`.

**Schema inference** guesses the schema from a sample of the data. It is convenient, but it can be wrong: a column that is all integers in the sample will be inferred as `BIGINT`, and a later string value will fail or be rescued. For production, the professional pattern is to infer once, review the schema, and then pin it explicitly (or store it in the schema location and use `failOnNewColumns` or `rescue` for drift). The exam tests this: a question that describes a pipeline failing when a new string appears in an integer column expects you to name schema inference drift and the fix (explicit schema, or rescued data).

**Rescued data** is the `_rescued_data` column (in Auto Loader and in reads with `rescuedDataColumn` enabled) that captures data that does not match the expected schema — extra columns, type mismatches, and malformed fields — instead of dropping it or failing the job. It is how you avoid silent data loss. The pattern is: enable rescued data, monitor the `_rescued_data` column, and alert when it is non-null. A trap is a pipeline that drops malformed rows silently; the exam expects rescued data plus monitoring, or an expectation with DROP ROW and a count alert (D1, D5).

Schema evolution modes in Auto Loader: `addNewColumns` (new columns are added to the target automatically — convenient, but can surprise downstream consumers); `failOnNewColumns` (the pipeline fails when a new column appears — safe, but requires manual intervention); `rescue` (new columns go into `_rescued_data` — safe and observable); `none` (new columns are ignored — silent loss). The exam's decision rule: **fail or rescue when downstream consumers depend on a stable schema; addNewColumns only when downstream consumers are schema-flexible and you have monitoring.**

#### Lakehouse Federation, Delta Sharing, and Clean Rooms

**Lakehouse Federation** lets you query data in an external database (PostgreSQL, MySQL, SQL Server, Snowflake, and others) from Databricks without copying it, by creating a **foreign catalog** that maps to the external system. Use it when you need to query live operational data, join it to lakehouse data, or explore a source before deciding to ingest it. It is not a substitute for ingestion: federated queries are slower than lakehouse queries (the data is remote), they depend on the source system's availability, and they do not give you Delta Lake's performance or time travel. The exam trap is a question that asks for a fast, repeatable analytical query over a federated source — the correct answer is to ingest it (Lakeflow Connect or a pipeline) and query the lakehouse copy, not to run the federated query every time.

**Delta Sharing** is the open protocol for securely sharing Delta tables (and other data) with recipients outside your workspace, without copying the data. The provider shares a table; the recipient reads it (via Databricks or an open connector) with the permissions the provider grants. It is the correct answer for "share this table with a partner who is not in our workspace" — not emailing a CSV, not giving them workspace access, and not copying the data to their storage. Delta Sharing supports row and column filtering on the shared data, so you can share a subset.

A **Clean Room** is a governed, isolated environment where two or more parties can collaborate on shared data without exposing their raw data to each other. Each party brings data into the clean room, and only the agreed-upon, governed queries or outputs leave it. Use it when the question involves two organisations that need to join data (for example, an advertiser and a publisher measuring overlap) but cannot share raw records. Do not confuse a clean room with Delta Sharing: Delta Sharing shares data with a recipient; a clean room lets parties compute together without sharing raw data.

### Worked example: ingesting a changing CSV feed

A vendor drops a CSV file into cloud storage every hour. The file has a header, quoted fields that may contain commas and newlines, and the vendor occasionally adds a new column. The requirement: ingest incrementally, never lose a row, and alert if the schema changes.

```sql
CREATE OR REFRESH STREAMING TABLE bronze_vendor (
  CONSTRAINT vendor_id_not_null EXPECT (vendor_id IS NOT NULL) ON VIOLATION DROP ROW
)
AS SELECT * FROM STREAMING read_files(
  '/Volumes/landing/vendor',
  format => 'csv',
  header => 'true',
  quote => '"',
  escape => '"',
  multiLine => 'true',
  inferColumnTypes => 'true',
  schemaEvolutionMode => 'rescue',
  rescuedDataColumn => '_rescued_data'
);
```

Why this is correct: `read_files` gives incremental ingestion; `multiLine` and the quote/escape settings handle the vendor's formatting; `schemaEvolutionMode => 'rescue'` means a new column does not fail the pipeline or silently disappear — it lands in `_rescued_data`, where a monitoring query (D5) can alert on it. If the requirement were "fail if the schema changes," the mode would be `failOnNewColumns` instead. The choice depends on the tolerance for interruption, and the exam will state it.

### Common traps in D3

1. **Using a batch read for incremental file ingestion.** Use Auto Loader / `read_files` in streaming mode, not a scheduled full scan.
2. **Forgetting the schema location.** Without it, Auto Loader re-infers the schema and can drift or reprocess files.
3. **Assuming global ordering from Kafka.** Ordering is per-partition only. Use a sequence column downstream.
4. **Using `startingOffsets = "earliest"` in production without a reason.** It reprocesses history and can overwhelm the pipeline.
5. **Ignoring CSV quote/escape/multiLine.** A single mis-parsed field corrupts every row after it. Set them explicitly.
6. **Letting schema inference drift silently.** Pin the schema or use `rescue` / `failOnNewColumns`, and monitor `_rescued_data`.
7. **Choosing federation for a hot analytical query.** Federation is for live access and exploration; ingest for repeated analytics.
8. **Sharing data by copying it or by giving workspace access.** Use Delta Sharing for external recipients and a clean room when raw data must not be exposed.
9. **Writing a custom JDBC polling loop when Lakeflow Connect supports the source.** Use the managed connector.
10. **Dropping malformed rows silently.** Use rescued data or an expectation with a monitored drop count, so loss is visible.

---

## D4 — Data Manipulation (12%)

### What the exam rewards

D4 rewards engineers who can transform data correctly at scale — not just write a query that returns the right answer on a sample, but write one that returns the right answer on the full dataset, with the right window, the right join, and the right handling of semi-structured data. The exam tests window-function frame semantics (the difference between `ROWS` and `RANGE` is a favourite trap), joins that do not explode, `VARIANT` parsing that quarantines bad JSON instead of failing, and AI functions used with the correct expectations about cost and determinism. If a question gives you a query and asks why it is wrong, the answer is usually a frame, a join fan-out, or a parse that should have been a `try_` variant.

### Core concepts

#### Window functions: lag, rank, dense_rank, and frames

Window functions compute a value across a set of rows related to the current row, without collapsing the rows (unlike `GROUP BY`). They all use `OVER (PARTITION BY ... ORDER BY ... frame)`.

- `LAG(column, n)` returns the value `n` rows before the current row in the window ordering. Use it for "previous value" problems: previous order amount, previous status, time since the last event. `LEAD` is the symmetric forward version.
- `RANK()` assigns a rank with gaps after ties: if two rows tie for rank 1, the next row is rank 3. Use it when the rank number must reflect how many rows are ahead, for example "top 10, with ties pushing the next rank down."
- `DENSE_RANK()` assigns a rank without gaps: if two rows tie for rank 1, the next row is rank 2. Use it when you need a consecutive ranking, for example "assign a tier 1, 2, 3 with no gaps."
- `ROW_NUMBER()` assigns a unique sequential number, arbitrarily breaking ties. Use it for deduplication (`ROW_NUMBER() = 1` per key) — but be explicit about the `ORDER BY`, because without a deterministic ordering the "first" row is arbitrary.

The frame — `ROWS` versus `RANGE` — is the most tested distinction in D4.

- `ROWS BETWEEN ...` counts physical rows: `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` is exactly the current row and the two rows before it, regardless of their values.
- `RANGE BETWEEN ...` counts rows by value: `RANGE BETWEEN INTERVAL 7 DAYS PRECEDING AND CURRENT ROW` (for a timestamp ordering) includes all rows whose ordering value falls in that range, however many rows that is. `RANGE` is the correct choice for time-based windows ("sum of the last 7 days"), and `ROWS` is the correct choice for count-based windows ("sum of the last 3 orders").

A trap is a query that uses `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` for a running total and is correct, versus a query that uses `RANGE` with a duplicate ordering value and produces a surprising result because all rows with the same ordering value are peers in a `RANGE` frame. If the ordering column has duplicates and you use `RANGE`, rows with the same value are treated as a group. If you need a per-row running total that advances one row at a time, use `ROWS`.

```sql
-- Previous order amount per customer
SELECT
  customer_id,
  order_id,
  order_ts,
  amount,
  LAG(amount) OVER (PARTITION BY customer_id ORDER BY order_ts) AS prev_amount,
  amount - LAG(amount) OVER (PARTITION BY customer_id ORDER BY order_ts) AS amount_change
FROM silver_orders;

-- Rank products by revenue within each region, no gaps
SELECT
  region,
  product_id,
  SUM(amount) AS revenue,
  DENSE_RANK() OVER (PARTITION BY region ORDER BY SUM(amount) DESC) AS revenue_rank
FROM silver_orders
GROUP BY region, product_id;

-- Running total: ROWS = last 3 orders; RANGE = last 7 days
SELECT
  customer_id,
  order_ts,
  amount,
  SUM(amount) OVER (
    PARTITION BY customer_id ORDER BY order_ts
    ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
  ) AS last_3_orders_total,
  SUM(amount) OVER (
    PARTITION BY customer_id ORDER BY order_ts
    RANGE BETWEEN INTERVAL 7 DAYS PRECEDING AND CURRENT ROW
  ) AS last_7_days_total
FROM silver_orders;
```

Note that `RANGE BETWEEN INTERVAL 7 DAYS PRECEDING` requires the `ORDER BY` column to be a timestamp or date. If you write `RANGE BETWEEN 7 PRECEDING` on a timestamp, it is an error or a different meaning — the exam will test that you know `RANGE` with an interval is the time-based form.

#### Joins at scale

Joins are where D4 meets D2. The rules for a correct, scalable join:

- **Filter early, join late.** Filter each side before the join, so the shuffle carries only the rows you need. A question that shows a join of two full tables followed by a `WHERE` filter expects you to move the filter before the join (or into a subquery / CTE).
- **Avoid fan-out.** If a dimension has duplicate keys, a join will duplicate fact rows. The fix is to deduplicate the dimension first (with `ROW_NUMBER() = 1` or a `GROUP BY`), or to check whether the relationship is actually one-to-many and the duplication is intended. A trap is a revenue total that doubles after a join — the cause is almost always a duplicate key in the dimension, not a bug in the aggregation.
- **Broadcast the small side.** As in D2, use `broadcast()` or `/*+ BROADCAST */` when one side is small. Do not broadcast a large side.
- **Choose the right join type.** `INNER` drops non-matching rows on both sides; `LEFT` keeps all rows from the left and nulls the right; `FULL OUTER` keeps both; `LEFT SEMI` returns left rows that have a match, without duplicating them and without adding right-side columns (use it for "exists" checks — it is cheaper than a join plus `DISTINCT`); `LEFT ANTI` returns left rows with no match (use it for "not exists" checks). The exam likes `LEFT SEMI` and `LEFT ANTI` because they are the efficient, correct answer for existence questions, and a plain `LEFT JOIN ... WHERE right.key IS NULL` is the slower, more error-prone alternative for anti-joins (though it works, it is not the idiomatic answer when `LEFT ANTI` is offered).
- **Mind the shuffle.** A join on a high-cardinality key with skew (one key dominating) will be slow. AQE helps, but salting or pre-aggregation may be needed (see D2).

#### VARIANT, parse_json, and quarantine

`VARIANT` is Databricks' semi-structured data type for JSON-like data. It stores the parsed structure, so you can query nested fields with `:` (colon) syntax, for example `payload:customer:id` or `payload:event_type`. It is the preferred way to store JSON in a Delta table when the schema varies, because it avoids the rigidity of a fixed struct and the parsing cost of storing JSON as a string.

```sql
-- Store raw JSON as VARIANT
CREATE TABLE events_raw (payload VARIANT) USING DELTA;

-- Query a nested field
SELECT payload:customer:id::BIGINT AS customer_id,
       payload:event_type::STRING AS event_type
FROM events_raw;

-- Parse a string column into VARIANT
SELECT parse_json(json_string) AS payload FROM staging;
```

The critical distinction is `parse_json` versus `try_parse_json`:

- `parse_json(string)` parses JSON and **fails the query** if the string is malformed. Use it when malformed JSON is an error that should stop processing.
- `try_parse_json(string)` returns `NULL` instead of failing when the string is malformed. Use it when malformed JSON is expected and should be quarantined — you can then filter `WHERE payload IS NULL` into a quarantine table and continue processing the good rows.

The exam's pattern for semi-structured ingestion is: `try_parse_json` + a quarantine branch for nulls + an expectation or alert on the quarantine count. A question that describes a pipeline failing on one bad JSON record expects `try_parse_json` as the fix, not a more lenient schema. Conversely, a question that says "bad JSON must never land" expects `parse_json` (or an expectation that fails the update).

```sql
-- Quarantine pattern
CREATE OR REFRESH MATERIALIZED VIEW silver_events AS
SELECT try_parse_json(raw_json) AS payload
FROM bronze_raw
WHERE try_parse_json(raw_json) IS NOT NULL;

CREATE OR REFRESH MATERIALIZED VIEW quarantine_bad_json AS
SELECT raw_json, ingestion_ts
FROM bronze_raw
WHERE try_parse_json(raw_json) IS NULL;
```

Casting from `VARIANT` uses `::` (for example `payload:amount::DECIMAL(10,2)`). If the value cannot be cast, the cast fails — use `TRY_CAST` if you need a null instead of a failure. The same `try_` principle applies throughout D4: the `try_` variant is the quarantine-friendly choice.

#### ai_query and AI functions

`ai_query` lets you call a large language model from SQL, for example to classify text, summarise a field, or extract entities. It is a powerful tool, but the exam tests its limits:

```sql
SELECT
  review_id,
  ai_query('databricks-meta-llama-3-3-70b-instruct',
    CONCAT('Classify this review as positive, negative, or neutral: ', review_text)
  ) AS sentiment
FROM reviews;
```

- **Cost and latency:** each call is a model inference. Calling `ai_query` on millions of rows is expensive and slow. Use it on a filtered, sampled, or aggregated subset, or on a gold layer where the row count is small — not on a bronze table with billions of rows.
- **Non-determinism:** the same prompt can produce different wording on different runs. Do not use `ai_query` where an exact, reproducible value is required (for example, a join key or a financial amount). Use it for classification, summarisation, and extraction where a small variation is tolerable, and store the result so you do not re-run it on every query.
- **Governance:** the model and the prompt are part of the pipeline. The endpoint must be governed and the data must be permitted to leave the lakehouse for inference (see D7). The exam may describe a PII field being sent to a model and expect you to flag the governance issue.
- **Deterministic alternative:** if the task is a fixed mapping (for example, mapping a country code to a country name), a lookup table or a `CASE` expression is the correct answer, not `ai_query`. The exam will offer `ai_query` as a distractor for a task that a join or a `CASE` solves exactly and cheaply.

#### Expectations in transformation

Expectations (D1) also appear in D4 as the mechanism for enforcing transformation rules: a `CHECK` on a materialized view, a `DROP ROW` for rows that fail a business rule, or a `FAIL UPDATE` for a rule that must never be violated. The decision rule is the same as in D1: fail when correctness is non-negotiable, drop when bad rows are expected and countable, warn when you are profiling. In a transformation question, the trap is often an expectation placed on the wrong layer — for example, a strict `FAIL UPDATE` on a bronze table that should be lenient, with the strict check belonging on the gold table instead.

### Worked example: deduplication and ranking

A source system sends duplicate orders (same `order_id`, different `ingestion_ts`). The requirement: keep only the latest record per `order_id`, rank customers by total spend, and quarantine orders whose JSON payload is malformed.

```sql
-- Deduplicate: keep the latest per order_id
CREATE OR REFRESH MATERIALIZED VIEW silver_orders_dedup AS
SELECT * FROM (
  SELECT *,
    ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY ingestion_ts DESC) AS rn
  FROM bronze_orders
) WHERE rn = 1;

-- Rank customers, dense (no gaps)
CREATE OR REFRESH MATERIALIZED VIEW gold_customer_rank AS
SELECT
  customer_id,
  SUM(amount) AS total_spend,
  DENSE_RANK() OVER (ORDER BY SUM(amount) DESC) AS spend_rank
FROM silver_orders_dedup
GROUP BY customer_id;
```

Why `ROW_NUMBER()` and not `RANK()` for deduplication: `RANK()` can assign the same rank to two rows that tie on `ingestion_ts`, so `rank = 1` could return two rows for one `order_id`. `ROW_NUMBER()` guarantees exactly one row per partition. That distinction is a classic exam trap.

### Common traps in D4

1. **Using `RANGE` when you mean `ROWS`, or vice versa.** `ROWS` counts rows; `RANGE` counts values. For "last 3 orders" use `ROWS`; for "last 7 days" use `RANGE` with an interval.
2. **Using `RANK()` for deduplication.** Ties produce duplicates. Use `ROW_NUMBER()`.
3. **Using `RANK()` when you need `DENSE_RANK()`, or vice versa.** Gaps after ties are the difference. Read the requirement: "no gaps" means `DENSE_RANK`.
4. **Join fan-out from a duplicate dimension key.** Deduplicate the dimension before the join, or the totals will be wrong.
5. **Using `parse_json` on untrusted data.** One bad record fails the query. Use `try_parse_json` and quarantine the nulls.
6. **Using a plain `LEFT JOIN ... WHERE right.key IS NULL` for an anti-join when `LEFT ANTI` is offered.** It works, but `LEFT ANTI` is the idiomatic, efficient answer.
7. **Calling `ai_query` on a bronze table with millions of rows.** Filter, sample, or aggregate first; store the result.
8. **Using `ai_query` for a deterministic mapping.** A lookup table or `CASE` is cheaper, faster, and reproducible.
9. **Filtering after the join instead of before it.** Filter early to reduce the shuffle.
10. **Placing a strict expectation on bronze instead of gold.** Bronze should be lenient and observable; gold is where strict rules belong.

---

## D5 — Monitoring and Alerting (10%)

### What the exam rewards

D5 rewards engineers who can tell, without guessing, whether a pipeline is healthy, how much it costs, who accessed what, and whether a failure was noticed. The exam tests the system tables by name, what each one contains, and which one to query for a given question — "who read this table?" and "how much did this job cost?" are different tables, and the exam will offer the wrong one as a distractor. It also tests Lakehouse alerts, the Jobs API / CLI / SDK for programmatic monitoring, and the discipline of alerting on *symptoms* (dropped rows, rising cost, failed runs) rather than on every log line.

### Core concepts

#### System tables: the three you must know by name

System tables live in the `system` catalog and are the authoritative source for audit, billing, and operational history. They are queryable with SQL, but they are not real-time in the same way as a pipeline event log — there is a latency (typically minutes to tens of minutes), and the exam may test that you know a system-table query is not the way to detect a failure in seconds.

| System table | What it contains | Use it when the question asks... |
|---|---|---|
| `system.access.audit` | Audit log: who did what, when, from where — workspace logins, table reads and writes, permission changes, cluster starts | "Who accessed this table?", "Who changed this permission?", "Was this data read by an external user?" |
| `system.billing.usage` | Billing usage: SKU, usage quantity, cost, workspace, and the resource (job, warehouse, pipeline) that incurred it | "How much did this job / warehouse / pipeline cost?", "Which workload is driving our spend?" |
| `system.query.history` (and `system.compute.*` / `system.lakeflow.*` in newer schemas) | Query history and compute history: query text, duration, user, warehouse, and status | "Which queries are slowest?", "Who ran this query?", "How long did this query take?" |

A trap is querying `system.billing.usage` to find out who read a table — billing knows cost, not access. Another trap is querying `system.access.audit` to find out how much a job cost — audit knows actions, not price. Match the question to the table by *what it records*, not by a vague sense of "monitoring."

```sql
-- Who read a sensitive table in the last 7 days?
SELECT event_time, user_identity.email, action_name, request_params
FROM system.access.audit
WHERE event_time >= CURRENT_DATE() - INTERVAL 7 DAYS
  AND request_params.table_full_name = 'prod.finance.salaries'
  AND action_name = 'getTable';

-- Daily cost by workload
SELECT DATE(usage_date) AS day, sku_name, SUM(usage_quantity) AS units
FROM system.billing.usage
WHERE usage_date >= CURRENT_DATE() - INTERVAL 30 DAYS
GROUP BY DATE(usage_date), sku_name
ORDER BY day DESC;
```

System tables require the right permissions: a user can only see audit and billing data they are authorised to see, and in some workspaces system tables must be enabled by an administrator. If a question says "a user cannot see `system.access.audit`," the answer may be a permission issue, not a query error.

#### Query history and pipeline event logs

**Query history** (in the SQL editor, the query history UI, and the `system.query.history` table) records every query run against a SQL warehouse: its text, its duration, its user, and its status. Use it to find slow queries, repeated queries, and queries that scan too much data. It is the starting point for a performance investigation (D2) and for a cost investigation (which queries are driving warehouse spend).

**Pipeline event logs** are the event log for a Lakeflow Declarative Pipeline: they record data-quality expectation results (how many rows passed, dropped, or failed each expectation), pipeline update start / success / failure, flow progress, and errors. You query the event log by using the pipeline's event log table (exposed as a Delta table for the pipeline) or by viewing it in the pipeline UI. The event log is where you find the dropped-row count for an expectation — a question that asks "how many rows were dropped by the `valid_amount` expectation yesterday?" is an event-log question, not a system-table question. Do not confuse the two: system tables are workspace-wide; the pipeline event log is per-pipeline.

In practice, the exam expects you to know *that* the event log holds expectation metrics and flow progress, and *that* you query it as a table — not to reproduce an exact schema from memory.

#### Lakehouse alerts

A **Lakehouse alert** (also called a SQL alert) monitors a query on a schedule and sends a notification (email, Slack, webhook, or a notification destination) when the query returns rows that meet a condition — for example, when the count of dropped rows exceeds a threshold, when a pipeline has not succeeded in 24 hours, or when a table's row count drops unexpectedly.

The pattern is: write a query that returns rows *only when there is a problem* (for example, `SELECT * FROM ... WHERE dropped_rows > 100`), schedule it, and configure the alert to fire when the query returns at least one row. A query that always returns rows will always alert — the exam trap is an alert query that returns a count of zero and is configured to fire "when the result is not empty," so it never fires, or an alert query that returns a row on every run, so it fires constantly and gets ignored.

Alerts are for *symptoms that need a human*: a failed pipeline, a data-quality breach, a cost spike, a table that has not been updated. They are not a substitute for pipeline retries, expectations, or a repair run. The decision rule: **alert on a condition that is actionable and rare enough to be noticed; if it fires every day, the threshold or the query is wrong.**

Notification destinations must be configured in the workspace (email, Slack, webhook, PagerDuty, and others). An alert without a destination goes nowhere — a trap in a scenario question is an alert that was "created" but never delivered because no destination was configured.

#### Jobs API, CLI, and SDK

The Jobs API (REST), the Databricks CLI (`databricks jobs ...`), and the Databricks SDK (Python) let you manage and monitor jobs programmatically: list runs, get run status, trigger a run, repair a run, and fetch run output. The exam tests *when* to use them: when you need to trigger a job from an external system, build a custom monitoring dashboard, or automate a repair — not for a one-off manual rerun, which you do in the UI.

```bash
# List recent runs for a job (CLI)
databricks jobs list-runs --job-id 123456789 --limit 10

# Get the status of a specific run
databricks jobs get-run --run-id 987654321
```

```python
# SDK: trigger a job run
from databricks.sdk import WorkspaceClient
w = WorkspaceClient()
run = w.jobs.run_now(job_id=123456789)
print(run.run_id)
```

The key distinction for the exam is between the **Jobs API** (for jobs) and the **Pipelines API** (for declarative pipelines). A question that asks how to programmatically trigger a pipeline update expects the Pipelines API, not the Jobs API — even though a job can contain a pipeline task. If the question asks how to repair a failed job run programmatically, the answer is the Jobs API's repair endpoint (or the CLI / SDK equivalent).

### Worked example: a monitoring setup for a daily pipeline

A daily pipeline must load by 8 a.m., drop fewer than 100 bad rows, and cost less than a budget. The monitoring setup is:

1. **Expectation metrics** in the pipeline event log: query the event log daily for dropped-row counts per expectation.
2. **Lakehouse alert:** a query that returns a row when `dropped_rows > 100` or when the latest successful update is older than 24 hours, scheduled hourly, with an email destination.
3. **Billing check:** a weekly query on `system.billing.usage` grouped by SKU, to catch a cost drift before it becomes a budget breach.
4. **Audit check:** a weekly query on `system.access.audit` for reads of the gold finance tables, to confirm only authorised users accessed them.

If the alert fires, the on-call engineer checks the pipeline event log first (what failed, and how many rows were dropped), then the query history (was a query slow?), then the billing table (did the cost spike because of a retry storm?). That order — event log, then query history, then billing — is the professional triage order, and the exam rewards it.

### Common traps in D5

1. **Querying billing for access, or audit for cost.** Match the table to the question: audit = who did what; billing = how much it cost; query history = which queries ran and how long they took.
2. **Expecting system tables to be real-time.** They have latency. For immediate failure detection, use pipeline alerts and job notifications, not a system-table query.
3. **Confusing the pipeline event log with a system table.** The event log is per-pipeline and holds expectation metrics; system tables are workspace-wide.
4. **Writing an alert query that always returns rows.** An alert that fires on every run will be ignored. Return rows only when there is a problem.
5. **Creating an alert with no notification destination.** It will never be delivered.
6. **Using the Jobs API to trigger a pipeline update directly.** Use the Pipelines API for a pipeline; use the Jobs API for a job (which may contain a pipeline task).
7. **Alerting on every log line.** Alert on actionable symptoms (failed run, dropped rows over threshold, stale table), not on noise.
8. **Forgetting that system tables need permissions / enabling.** A user who cannot see `system.access.audit` may lack access, not have a broken query.
9. **Monitoring cost only at month-end.** Query `system.billing.usage` regularly; a daily or weekly check catches a runaway job early.
10. **Checking the wrong log first when a pipeline fails.** Start with the pipeline event log (expectations and flow progress), not with billing or audit.

---

## D6 — Debugging and Deploying (10%)

### What the exam rewards

D6 rewards engineers who can find the cause of a failure quickly, fix it without making it worse, and deploy the fix safely. The exam tests the Spark UI and the query profile as diagnostic tools, the difference between a driver out-of-memory error and an executor out-of-memory error (they have different causes and different fixes), how to read logs, how to repair a job run, and how to deploy with Declarative Automation Bundles (DABs) and Git folders so that a deployment is repeatable and reviewable. The correct answer is usually the smallest, most targeted fix that addresses the diagnosed cause — not a bigger cluster, and not a full redeploy when a repair will do.

### Core concepts

#### Spark UI, driver vs executor OOM, and logs

The **Spark UI** (the Spark Jobs / Stages / Storage / Executors tabs, and the SQL tab's query profile) is the primary diagnostic tool for a Spark failure. The exam tests whether you know *where* to look:

- **Jobs / Stages:** which stages ran, how long each took, how many tasks succeeded or failed, and whether tasks were retried. A stage with many failed tasks is the place to start.
- **Storage:** which RDDs / DataFrames are cached, and how much memory they use. A cached dataset that does not fit will spill or be evicted.
- **Executors:** per-executor memory, disk, and task counts. One executor with far more memory used than the others suggests skew.
- **SQL tab / query profile:** the physical plan, per-operator time, and spill (see D2). Use this for a slow query; use the Stages tab for a failed job.

An **out-of-memory (OOM) error** can be a driver OOM or an executor OOM, and the fix depends on which one it is.

| Symptom | Likely cause | Fix |
|---|---|---|
| **Driver OOM** — the driver process runs out of memory, often with a `java.lang.OutOfMemoryError: Java heap space` on the driver | Collecting a large result to the driver (`collect()`, `toPandas()` on a large DataFrame), a large broadcast variable, or a driver-side operation that materialises data | Do not `collect()` a large dataset; write the result to storage instead, or sample / aggregate before collecting. Increase driver memory only if the driver genuinely needs it (for example, a large broadcast that is unavoidable). |
| **Executor OOM** — an executor runs out of memory, often with a task failure and a spill | A task that processes too much data at once (skew, a large partition, a large join or sort), or a cached dataset that does not fit | Reduce partition size (repartition), fix skew (salting, AQE), avoid caching a dataset larger than memory, or increase executor memory / use a larger instance. |

A trap is a question that describes a `collect()` on a 10 GB DataFrame and expects "increase executor memory" — the driver is the one that runs out of memory on a `collect()`, so executor memory is irrelevant. Another trap is a question that describes a single skewed task failing with OOM and expects "increase cluster size" — adding executors does not help if one task still holds all the skewed data; the fix is to address the skew.

**Logs** are the other diagnostic source: driver logs (stdout / stderr from the driver, including Python tracebacks), executor logs, and cluster event logs. The exam expects you to know that a Python exception in a notebook appears in the driver log / notebook output, while a task failure's stack trace appears in the stage's failed-task details in the Spark UI. When a job fails, the order is: read the error message in the job run output first, then the Spark UI for the failed stage / task, then the driver log for the full traceback. Do not start by increasing the cluster size.

#### Query profile (again, as a debugging tool)

In D6 the query profile is a debugging tool, not just a performance tool. A query that fails with a spill, a query that returns the wrong number of rows, and a query that is slow all leave different signatures in the profile (see D2). The exam may give you a profile symptom — "one task took 10x longer than the others" — and ask for the cause. The answer is skew, not "the cluster is too small." Or it may give you "the query spent most of its time in a broadcast exchange that spilled" and ask for the fix. The answer is to remove the broadcast hint or reduce the broadcasted table, not to add memory blindly.

#### Repair runs and parameter overrides

A **repair run** reruns only the failed tasks in a job run and their downstream dependents, skipping tasks that already succeeded. It is the correct recovery for a mid-job failure where the successful work does not need to be repeated — for example, a job with five tasks where task 3 failed because of a transient error. A full rerun would reprocess tasks 1 and 2 unnecessarily, costing time and money and, if the tasks are not idempotent, potentially duplicating data.

A **parameter override** lets you rerun a job (or repair a run) with different parameter values — for example, a different date, a different input path, or a different threshold — without editing the job definition. Use it for a backfill (rerun for a past date), for a retry with a corrected parameter, or for testing a fix. The exam trap is editing the job definition to change a date for a one-off backfill: the correct answer is a parameter override on a rerun, leaving the job definition unchanged.

```bash
# Repair a failed run (CLI)
databricks jobs repair-run --run-id 987654321 --rerun-tasks task_3

# Rerun with a parameter override (CLI / UI)
databricks jobs run-now --job-id 123456789 --job-parameters '{"run_date": "2026-12-01"}'
```

#### DABs: bundle validate, deploy, run

**Declarative Automation Bundles (DABs)** are the standard way to define Databricks resources — jobs, pipelines, notebooks, dashboards, and more — as code in a YAML bundle, version it in Git, and deploy it to a workspace. A bundle has a `databricks.yml` file at its root, a `resources/` section that declares the resources, and `targets` (for example, `dev` and `prod`) that map to different workspaces or configurations.

The three commands the exam tests, in order, are:

1. **`databricks bundle validate`** — checks that the bundle is syntactically correct and that its references resolve, without deploying anything. Run this in CI on every pull request. It catches a typo in a resource reference before it reaches production.
2. **`databricks bundle deploy`** — deploys the bundle to the target workspace, creating or updating the declared resources. It is idempotent: deploying the same bundle twice produces the same state. Deploy to `dev` first, test, then deploy to `prod`.
3. **`databricks bundle run`** — runs a job or pipeline from the deployed bundle. Use it to trigger a run after a deploy, or in CI to smoke-test a job.

```yaml
# databricks.yml (simplified)
bundle:
  name: retail_pipeline

targets:
  dev:
    workspace:
      host: https://dev-workspace.cloud.databricks.com
  prod:
    workspace:
      host: https://prod-workspace.cloud.databricks.com

resources:
  jobs:
    daily_load:
      name: daily_load
      tasks:
        - task_key: bronze
          pipeline_task:
            pipeline_id: ${resources.pipelines.bronze_pipeline.id}
```

A trap is deploying directly to production without validating or deploying to dev first. Another trap is editing a job in the UI and then deploying a bundle that overwrites the edit — the bundle is the source of truth, so UI edits are lost on the next deploy. The exam expects you to know that DABs are the source of truth and that manual UI changes do not persist through a bundle deploy.

#### Git folders, CI, and service principals

**Git folders** (formerly Repos) let you sync a workspace folder to a Git repository, so notebooks and files are versioned, branched, and reviewed like code. A Git folder is linked to a branch; you commit and push from the workspace, or pull the latest changes. The exam tests the workflow: develop on a feature branch, open a pull request, review, merge to `main`, and deploy from `main` — not "edit directly in production and hope someone remembers."

**CI (continuous integration)** for Databricks means running validation and tests on every pull request: `databricks bundle validate`, unit tests for transformation logic (D1), and linting. CI should not deploy to production; deployment is a separate, gated step (CD). A question that asks what to run in CI expects `validate` and unit tests, not `deploy`.

A **service principal** is a non-human identity (an application identity) that CI and production jobs use to authenticate to Databricks, instead of a personal user account. Use a service principal for CI deployments and for production jobs, so that a deployment does not break when a person leaves or changes their password, and so that permissions can be scoped to exactly what the automation needs. A trap is a production job or a CI pipeline that authenticates as a named user — the correct answer is to use a service principal with least privilege (see D7).

#### Dependency conflicts

A dependency conflict happens when two libraries require different versions of the same package, or when a library requires a version that is incompatible with the Databricks Runtime. Symptoms: an import error, a `NoSuchMethodError`, or a job that works interactively but fails as a job (because the interactive cluster and the job cluster have different libraries). Fixes, in order: pin the exact versions in the bundle or job's library list; use a wheel that bundles the dependencies (D1); check the Databricks Runtime's pre-installed libraries and do not install a conflicting version; and, if a library is incompatible with the runtime, find an alternative or a compatible version. Do not answer "install the latest version of everything" — that is how conflicts are created.

### Worked example: debugging a failed job

A job with three tasks — bronze (pipeline), silver (notebook), gold (notebook) — fails at the silver task with a driver OOM. The triage is:

1. Read the job run error: driver `OutOfMemoryError`.
2. Open the silver notebook output / driver log: the traceback shows a `collect()` on a DataFrame with 50 million rows, followed by a `toPandas()`.
3. Fix: replace the `collect()` with a write to a Delta table, or aggregate before collecting. Do not increase executor memory — the driver is the bottleneck.
4. Repair the run: rerun only the silver and gold tasks, not the bronze task that already succeeded.
5. Deploy the fix: commit the notebook change to a feature branch, open a pull request, run `databricks bundle validate` and unit tests in CI, merge, deploy the bundle to dev, test, then deploy to prod.
6. Prevent recurrence: add a code-review check for `collect()` on large DataFrames, and consider a service principal for the CI deployment so the deploy does not depend on a personal account.

### Common traps in D6

1. **Increasing cluster size for a driver OOM caused by `collect()`.** The driver is the bottleneck; fix the `collect()`.
2. **Increasing cluster size for skew.** One task still holds the skewed key. Fix the skew.
3. **Rerunning the whole job when a repair run will do.** A repair reruns only failed tasks and their dependents, saving time and avoiding duplicate work.
4. **Editing a job definition for a one-off backfill.** Use a parameter override on a rerun instead.
5. **Deploying to production without `bundle validate` or a dev deploy.** Validate first, deploy to dev, then to prod.
6. **Editing a resource in the UI and expecting it to survive a bundle deploy.** The bundle is the source of truth; UI edits are overwritten.
7. **Authenticating CI or a production job as a named user.** Use a service principal with least privilege.
8. **Running `bundle deploy` in CI on every pull request.** CI should validate and test; deployment is a gated, separate step.
9. **Installing the latest version of every library to fix a conflict.** Pin exact versions and check runtime compatibility.
10. **Reading billing or audit logs first when a job fails.** Start with the job run error, then the Spark UI / failed task, then the driver log.

---

## D7 — Security and Compliance (8%)

### What the exam rewards

D7 rewards engineers who can give a team the access it needs and nothing more, and who know the difference between the mechanisms that hide data, filter rows, and govern access. The exam tests least privilege as a design principle, attribute-based access control (ABAC) with governed tags, the distinction between masking and row filters (they solve different problems and can be combined), how to handle PII and a right-to-erasure request in a Delta table, and the difference between owning a table and being able to read it. A question that offers "give the team admin access so they can work" is always the wrong answer.

### Core concepts

#### Least privilege

**Least privilege** means granting each user, group, or service principal only the permissions they need to do their job, and no more. It applies at every level: workspace access, catalog / schema / table permissions, cluster permissions, and job permissions. In Unity Catalog, permissions are granted with `GRANT ... ON ... TO ...`, and they are inherited down the hierarchy (catalog → schema → table) unless overridden. The exam's decision rule is: **start with no access, add the minimum permission for the task, and use groups rather than individual users so that access is reviewable and revocable in one place.**

A common trap is a scenario where a team needs to read a table and the options include granting `ALL PRIVILEGES` on the catalog, granting `SELECT` on the table, or making them workspace admins. The correct answer is `SELECT` on the table (or on the schema, if they need all tables in it). Granting catalog-wide privileges or admin rights violates least privilege and is never the correct answer on this exam.

#### ABAC and governed tags

**Attribute-Based Access Control (ABAC)** in Databricks uses **governed tags** — tags that are defined and controlled by an administrator (for example, `pii: true`, `sensitivity: confidential`, `department: finance`) and applied to tables, columns, or other objects — to drive access policies. A policy can say, for example, "users with the `finance` attribute can read tables tagged `department: finance`," without listing every table and every user individually. Governed tags differ from free-form tags (comments or labels that any user can add) because they are controlled, consistent, and usable in policies. The exam tests this distinction: a free-form tag cannot be relied on for access control, because anyone can change it; a governed tag can, because only authorised users can apply it.

ABAC is the correct answer when the question describes a rule that should apply to *any* object with a given attribute, rather than to a named list of tables. For example: "all tables containing PII should be readable only by the data-protection group" is an ABAC rule (tag the PII tables with a governed tag, write one policy). Listing each PII table individually is the manual, error-prone alternative.

#### Masking vs row filters

Masking and row filters are both Unity Catalog mechanisms that control what a user sees, but they solve different problems and are often confused.

- A **column mask** (dynamic view / masking function) transforms the *value* of a column for a user who should not see the full value — for example, showing only the last four digits of a credit-card number, or replacing an email with `***@***`. The row is still visible; the column value is partially hidden. Use masking when the user needs to see that a row exists and needs most columns, but must not see a specific sensitive value.
- A **row filter** (row-level security) controls *which rows* a user can see — for example, a regional manager sees only rows where `region = 'Ontario'`, or a user sees only rows for their own department. The filtered rows are invisible to that user, as if they did not exist. Use a row filter when the user should not know that certain rows exist at all.

| Need | Mechanism |
|---|---|
| Hide part of a column value, keep the row | Column mask |
| Hide entire rows based on a condition | Row filter |
| Hide a column entirely | Do not grant `SELECT` on that column, or use a view that omits it |
| Hide rows *and* mask a column | Combine a row filter and a mask — they are independent |

```sql
-- Row filter: a user sees only their region
CREATE OR REPLACE FUNCTION region_filter(region STRING)
RETURN region = current_user_region();

ALTER TABLE sales SET ROW FILTER region_filter ON (region);

-- Column mask: show only the last 4 digits of a card number
CREATE OR REPLACE FUNCTION mask_card(card STRING)
RETURN CONCAT('****-****-****-', RIGHT(card, 4));

ALTER TABLE payments ALTER COLUMN card_number SET MASK mask_card;
```

A trap is a question that says "a manager should see only Ontario rows" and offers a mask as the answer — a mask hides a value, not a row. Another trap is a question that says "an analyst should see the table but not the full email address" and offers a row filter — a row filter would hide rows, not mask the email. Match the mechanism to the need.

Both masks and row filters are enforced by Unity Catalog at query time, so they apply regardless of whether the user queries via SQL, a notebook, or a dashboard. They are not a substitute for not granting `SELECT` in the first place: if a user should not see a table at all, do not grant them access — a mask or filter on a table they should not read is the wrong layer.

#### PII and right to erasure

**PII (personally identifiable information)** — names, emails, addresses, government IDs, and similar — must be identified (often with governed tags), masked or filtered as above, and handled according to the organisation's retention and deletion policies. The exam tests the practical steps: tag PII columns with a governed tag, apply a mask or a row filter, restrict `SELECT` to the minimum group, and audit access with `system.access.audit` (D5).

A **right-to-erasure** request (for example, under GDPR or a similar privacy law) requires deleting a person's data from the lakehouse. In Delta Lake, the mechanism is a `DELETE` (or a `MERGE` that deletes) on the table, followed by `VACUUM` to physically remove the old files — because Delta Lake's time travel means a `DELETE` alone leaves the data in an old file version that is still readable via time travel until it is vacuumed. The exam tests this two-step pattern:

```sql
-- 1. Delete the person's rows
DELETE FROM customers WHERE customer_id = 12345;
DELETE FROM orders WHERE customer_id = 12345;

-- 2. Physically remove the old files (after the retention period, or with a
--    deliberate, governed vacuum for the erasure)
VACUUM customers;
VACUUM orders;
```

Note the tension: `VACUUM` with a short retention destroys time travel (D2), so an erasure vacuum must be a deliberate, governed action, not a routine shortcut. Also, erasure must be applied to *every* copy of the data — the bronze, silver, and gold tables, any materialized views derived from them, and any backups or Delta Sharing shares. A question that asks "we deleted the row from the gold table; are we done?" expects the answer "no — the data is still in bronze, in history, and in time travel until vacuumed, and in any downstream copies." A related trap is using `DROP TABLE` for an erasure — it deletes the whole table, not one person's rows.

#### Ownership vs read access

**Ownership** of a table (or catalog, or schema) in Unity Catalog means the owner can grant and revoke permissions on that object, alter it, and drop it. Ownership is not the same as read access: an owner may not have `SELECT` permission (though they can grant it to themselves), and a user with `SELECT` permission does not own the table and cannot grant access to others or drop it. The exam tests this distinction in scenarios like: "a user can read a table but cannot share it with a colleague" — the answer is that they have `SELECT` but are not the owner and do not have `GRANT` privilege. Or: "a user created a table but cannot read it" — the answer is that ownership does not automatically grant `SELECT` (in some configurations, the creator is the owner but still needs an explicit grant to read, or the table is in a schema with a restrictive policy).

The practical rule is: **grant ownership to a group that is responsible for the object (typically a data-engineering or data-owner group), and grant `SELECT` to the groups that need to read it.** Do not make every reader an owner, and do not assume that creating a table gives you the right to read it in a governed workspace.

### Worked example: onboarding an analyst team

A new analyst team needs to read the `sales` schema, but must not see customer email addresses in full and must see only their own region's rows. The setup is:

1. Create a group `analysts_ontario` and add the team members to it (groups, not individuals, for reviewability).
2. `GRANT SELECT ON SCHEMA sales TO analysts_ontario` — least privilege: read-only, schema-scoped, not catalog-wide.
3. Apply a row filter on the `sales` tables that restricts rows to `region = 'Ontario'` for this group.
4. Apply a column mask on `email` that shows only the domain, or masks it entirely.
5. Tag the PII columns with a governed tag `pii: true` so that future ABAC policies apply automatically.
6. Audit with `system.access.audit` to confirm only the group reads the tables.

If the requirement changed to "the team must not see the `sales` schema at all," the answer would be to grant nothing — not a mask, not a filter. The mechanism must match the need.

### Common traps in D7

1. **Granting `ALL PRIVILEGES` or admin rights to solve a read problem.** Grant the minimum: `SELECT` on the table or schema.
2. **Using a mask when you need a row filter, or vice versa.** Mask hides a value; row filter hides rows.
3. **Using a free-form tag for access control.** Use a governed tag for ABAC; free-form tags are not controlled.
4. **Assuming ownership gives read access, or read access gives ownership.** They are separate privileges.
5. **Deleting a row and calling erasure complete.** The data remains in time travel, in bronze / silver copies, and in shares until vacuumed and deleted everywhere.
6. **Using `DROP TABLE` for a single person's erasure.** Use `DELETE ... WHERE customer_id = ...` on every table that holds their data.
7. **Granting permissions to individuals instead of groups.** Groups are reviewable and revocable; individual grants drift.
8. **Applying a mask or filter to a table a user should not read at all.** Do not grant `SELECT` in the first place.
9. **Sending PII to an AI model without a governance check.** `ai_query` (D4) must respect the same PII rules as any other access.
10. **Assuming a row filter hides a column.** It hides rows. To hide a column, do not grant access to it or omit it from a view.

---

## D8 — Data Governance (5%)

### What the exam rewards

D8 rewards engineers who make data findable, understandable, and trustworthy — not just stored. The exam tests the difference between a comment and a tag (they are not interchangeable), how permission inheritance works in Unity Catalog, who owns an object and what that means for governance, and how discoverability is achieved in practice. D8 is a small domain by weight, but its questions are usually short, factual, and answerable in seconds if you know the rule. Do not skip it.

### Core concepts

#### Comments vs tags

A **comment** is free-text documentation attached to a catalog, schema, table, or column — for example, `COMMENT 'Daily revenue by region, refreshed by the gold_daily_revenue pipeline'` on a table, or `COMMENT 'Amount in CAD, excluding tax'` on a column. Comments are human-readable, searchable in the Catalog Explorer, and are the primary way to document *what* a table means and *how* a column should be interpreted. They are not enforced, not controlled, and not usable in access policies.

A **tag** is a key-value label attached to an object — for example, `sensitivity = confidential`, `owner = finance-team`, or `pii = true`. Tags are structured, filterable, and (when governed) usable in ABAC policies (D7). There are two kinds: **free-form tags**, which any authorised user can add and which are useful for organisation and search, and **governed tags**, which are defined by an administrator and are the only tags that can be relied on for policy.

| Property | Comment | Tag |
|---|---|---|
| Form | Free text, a sentence or paragraph | Key-value pair |
| Purpose | Document meaning, usage, and caveats | Classify, organise, and (if governed) drive policy |
| Enforced? | No | Governed tags are controlled; free-form tags are not enforced |
| Usable in an access policy? | No | Yes, but only governed tags |
| Example | `COMMENT 'Revenue in CAD, excluding tax'` | `sensitivity = confidential` |

```sql
-- Comment on a table and a column
COMMENT ON TABLE gold_daily_revenue IS 'Daily revenue by region, refreshed daily by the gold pipeline.';
COMMENT ON COLUMN gold_daily_revenue.total_revenue IS 'Total revenue in CAD, excluding tax.';

-- Tag a table
ALTER TABLE gold_daily_revenue SET TAGS ('sensitivity' = 'confidential', 'owner' = 'finance-team');
```

A trap is a question that says "we need to document what this column means" and offers a tag as the answer — a comment is the documentation mechanism. Another trap is a question that says "we need to enforce that only the finance group can read tables tagged `department: finance`" and offers a free-form tag — only a governed tag can drive a policy. Match the mechanism to the need: **comment to explain, tag to classify, governed tag to enforce.**

#### Permission inheritance

In Unity Catalog, permissions are inherited down the hierarchy: a grant on a catalog applies to all schemas in that catalog, a grant on a schema applies to all tables in that schema, and a grant on a table applies to that table. Inheritance is the reason you grant at the highest level that is still least-privilege: granting `SELECT` on a schema gives read access to all current and future tables in that schema, which is convenient but must be deliberate.

Inheritance can be overridden: you can grant `SELECT` on a schema but deny or omit it on a specific table, or grant a broader permission on a catalog and a narrower one on a schema. The exam tests the direction of inheritance (top-down) and the principle that a more specific grant does not automatically remove a broader inherited grant — if a user has `SELECT` on the catalog, they have it on every table in the catalog unless it is explicitly revoked or a restrictive policy (a row filter, a mask, or a deny) applies. A question that says "we granted SELECT on the schema but the user cannot read one table" expects you to check whether that table has a restrictive mask, row filter, or a separate ownership / permission issue — not to re-grant the schema.

The practical rule is: **grant at the schema level when the whole schema is appropriate for the group; grant at the table level when only specific tables are appropriate; and audit inherited grants regularly, because a schema-level grant silently covers new tables added later.**

#### Ownership

Ownership in Unity Catalog (see also D7) is the right to manage an object: the owner can alter it, drop it, and grant or revoke permissions on it. Every catalog, schema, and table has an owner, which can be a user or a group. The exam tests two governance implications of ownership:

1. **Accountability:** the owner is responsible for the object's documentation (comments), its tags, its quality, and its access. If a table has no clear owner, it has no one accountable for its governance.
2. **Transfer:** when a person leaves or a team changes, ownership should be transferred to a group (not to another individual), so that governance does not depend on one person. The exam may describe a table owned by a user who has left and ask what to do — the answer is to transfer ownership to the responsible group, not to leave it orphaned.

A related trap is confusing ownership with read access (D7): an owner can manage a table they cannot read, and a reader cannot manage a table they do not own. In governance terms, the owner is the steward; the readers are the consumers. Keep those roles separate.

#### Discoverability

**Discoverability** is the ability of a user to find the data they need, understand what it means, and trust it enough to use it. It is achieved by a combination of mechanisms, and the exam tests the combination, not a single tool:

- **Comments** on tables and columns, so a user who finds a table can understand it without asking the author.
- **Tags** (especially governed tags for sensitivity, domain, and owner), so a user can search and filter the catalog.
- **A clear naming convention** for catalogs, schemas, and tables (for example, `prod.finance.gold_daily_revenue`), so the name itself conveys the layer and domain.
- **Lineage** — the record of where a table came from and what depends on it — so a user can trace a gold table back to its bronze source and see which dashboards will break if it changes. Lineage in Databricks is captured automatically for tables, notebooks, jobs, and dashboards that use Unity Catalog.
- **Data quality signals** — expectations (D1), freshness (when was the table last updated?), and ownership — so a user can judge whether the table is trustworthy.

A question that asks "how do we make this table discoverable?" is rarely answered by a single mechanism. The professional answer is comments + tags + a clear name + lineage, and the exam will often offer a single-mechanism option as a distractor. If you must pick one, pick the one the question emphasises: if the question is about *understanding* the data, the answer is a comment; if it is about *finding* data by classification, the answer is a tag; if it is about *trusting* it, the answer is lineage and quality signals.

### Worked example: governing a new gold table

A new gold table `prod.finance.gold_daily_revenue` is created. The governance checklist is:

1. **Owner:** set the owner to the `finance-data-owners` group, not to an individual.
2. **Comment:** add a table comment describing what the table contains, its grain (one row per day per region), its currency, and its refresh schedule. Add column comments for any ambiguous column.
3. **Tags:** set governed tags for `sensitivity = confidential` and `domain = finance`, and a free-form tag for the owning team if useful.
4. **Permissions:** grant `SELECT` on the table to the analyst group that needs it, at the table level (not the catalog level), following least privilege.
5. **Quality:** attach expectations to the pipeline that produces it, and ensure the event log is monitored (D5).
6. **Lineage:** confirm that lineage shows the bronze and silver sources, so a downstream user can trace it.

If any step is missing, the table is stored but not governed — it is findable by name only, not understandable or trustworthy.

### Common traps in D8

1. **Using a tag to document meaning.** Use a comment to explain; use a tag to classify.
2. **Using a free-form tag for an access policy.** Only a governed tag can drive ABAC.
3. **Assuming inheritance goes bottom-up.** It goes top-down: catalog → schema → table.
4. **Granting at the catalog level when only a schema is needed.** Grant at the highest level that is still least-privilege, not the highest level available.
5. **Leaving ownership with an individual who has left.** Transfer ownership to a responsible group.
6. **Confusing ownership with read access.** An owner manages; a reader reads. They are separate.
7. **Treating discoverability as a single tool.** It is comments + tags + naming + lineage + quality signals together.
8. **Adding a comment and calling the table governed.** Governance also needs ownership, tags, permissions, and quality signals.
9. **Forgetting that a schema-level grant covers future tables.** Audit inherited grants when new tables are added.
10. **Using a tag where a comment is needed, or vice versa.** Read the question: "document what this means" is a comment; "classify for search or policy" is a tag.

---

## D9 — Data Modeling (5%)

### What the exam rewards

D9 rewards engineers who can design a model that answers business questions correctly, efficiently, and without double-counting. The exam tests conformed dimensions, semi-additive measures, SCD Type 2 effective-dated joins, materialized and metric views as the presentation layer, star schemas, and table layout. Like D8, D9 is small by weight but its questions are often the most concrete on the paper: a join that is wrong because the dimension is not effective-dated, a total that is wrong because a semi-additive measure was summed across time, or a model that is wrong because the dimensions are not conformed. Know the rules, and these are quick marks.

### Core concepts

#### Star schema and conformed dimensions

A **star schema** organises data into a central **fact table** (measurements, for example orders with `amount` and `quantity`) surrounded by **dimension tables** (descriptive context, for example customer, product, date, and region). The fact table holds foreign keys to the dimensions and the measures; the dimensions hold the attributes you filter and group by. The star schema is the standard presentation model for analytics because it is simple to query, easy to understand, and efficient for the aggregations that dashboards need. A **snowflake schema** normalises dimensions into multiple related tables (for example, product → category → department); it saves a little storage but makes queries more complex, and the exam generally prefers a star schema for a gold layer unless there is a specific reason to snowflake.

A **conformed dimension** is a dimension that is shared, consistently, across multiple fact tables — the same customer dimension, with the same keys and the same attributes, is used by the orders fact, the returns fact, and the support fact. Conformed dimensions are what make it possible to compare measures across facts: if the orders fact and the returns fact use different customer dimensions with different keys, you cannot join them or compare them meaningfully. The exam tests this as a design question: "we have two fact tables that need to be compared by customer; what must be true of the customer dimension?" The answer is that it must be conformed — one dimension, shared by both facts, with consistent keys and attributes. A trap is a model where each fact has its own copy of the dimension with different keys; the correct fix is to conform them into one dimension.

#### Measures: additive, semi-additive, non-additive

- **Additive measures** can be summed across all dimensions, including time. Examples: `amount`, `quantity`, `revenue`. Summing revenue across days, regions, and customers is meaningful.
- **Semi-additive measures** can be summed across some dimensions but not across time. The classic example is a **balance** (for example, an account balance or inventory level): summing balances across customers at a point in time is meaningful, but summing a balance across days double-counts it — the balance on Monday plus the balance on Tuesday is not a meaningful total. Other semi-additive measures include distinct counts that should be averaged or taken as a snapshot, not summed across time.
- **Non-additive measures** cannot be summed across any dimension. Examples: ratios, percentages, and averages (an average of averages is not the overall average unless weighted). They must be calculated from their components at query time.

The exam's trap is a question that asks for "total inventory across the month" and offers a sum of daily balances as the answer — that is wrong. The correct answer is the balance at the end of the month (or the average balance, depending on the requirement), not the sum. Similarly, a question that asks for a monthly average must be answered by summing the components and dividing, not by averaging daily averages. The decision rule is: **ask whether summing across time is meaningful; if it is not, the measure is semi-additive and must be handled as a snapshot or an average, not a sum.**

```sql
-- Semi-additive: inventory balance — take the last value in the period, do not sum
SELECT
  product_id,
  DATE_TRUNC('month', snapshot_date) AS month,
  LAST_VALUE(balance) OVER (
    PARTITION BY product_id, DATE_TRUNC('month', snapshot_date)
    ORDER BY snapshot_date
    ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
  ) AS month_end_balance
FROM inventory_snapshots;
```

#### SCD Type 2 and effective-dated joins

SCD Type 2 (see D1 for the pipeline mechanics) creates a new row for each change, with an effective date range. The modelling consequence is that a **fact must join to the dimension row that was effective at the time of the fact**, not to the current row. This is an **effective-dated join** (also called a point-in-time join).

```sql
-- Join an order to the customer region that was effective when the order was placed
SELECT
  o.order_id,
  o.order_ts,
  d.region AS region_at_order_time
FROM orders o
JOIN dim_customer_scd2 d
  ON o.customer_id = d.customer_id
 AND o.order_ts >= d.effective_from
 AND o.order_ts < d.effective_to;
```

The trap is a join that uses only `customer_id` and returns the *current* region for a historical order — that is wrong for a Type 2 dimension, because the region may have changed since the order was placed. If the question says "the customer's region changed last year; what region should a 2025 order report?" the answer is the region effective in 2025, via an effective-dated join. If the question says the dimension is SCD Type 1 (only the current value is kept), then a simple `customer_id` join is correct, because there is no history to join to. The join type follows the SCD type — that is the link the exam tests between D1 and D9.

A second trap is the open-ended current row: in SCD2, the current row often has `effective_to = NULL` or a far-future date (for example, `9999-12-31`). The join condition must handle it — `o.order_ts < d.effective_to OR d.effective_to IS NULL` — or the current row will never match. Check the convention the question states, and write the condition to match it.

#### Materialized views and metric views

A **materialized view** (D1) is a precomputed query result, refreshed by a pipeline. In modelling terms, it is the standard way to present a gold layer: a materialized view that joins a fact to its conformed dimensions, applies business rules, and is optimised for dashboard queries. It is the right choice when the query is expensive, the data changes on a schedule (not continuously), and you want fast reads without recomputing on every query.

A **metric view** is a governed, reusable definition of a metric — for example, "revenue is `SUM(amount)` where `status = 'completed'`, grouped by date and region" — that is defined once and reused by every dashboard and query, so that "revenue" means the same thing everywhere. A metric view does not store data; it stores the *definition*. It is the correct answer when the question describes inconsistent metric definitions across dashboards ("the sales dashboard and the finance dashboard show different revenue numbers") — the fix is to define the metric once in a metric view and have both dashboards use it, not to fix each dashboard individually. Do not confuse a metric view with a materialized view: a materialized view stores a precomputed result; a metric view stores a reusable definition. They can be used together — a metric view can be defined over a materialized view — but they solve different problems.

| Object | Stores | Use when |
|---|---|---|
| Materialized view | Precomputed query result | The query is expensive and should be precomputed |
| Metric view | A metric definition (not data) | The same metric must mean the same thing in every dashboard |
| Delta table | Data, directly writable | You need direct writes, MERGE, or manual control |
| Streaming table | Incrementally processed data | The source is a stream or change feed |

#### Table layout and the medallion architecture

The **medallion architecture** (bronze → silver → gold) is the standard layout for a lakehouse, and D9 tests it as a modelling choice:

- **Bronze:** raw data, as ingested, with minimal transformation. Schema is the source schema (plus ingestion metadata). It is the system of record for what arrived, and it is where rescued data and expectations live.
- **Silver:** cleaned, validated, and enriched data, with a consistent schema, deduplicated, and conformed where possible. SCD Type 2 dimensions live here (or in gold, depending on the team's convention — the exam will state the convention if it matters).
- **Gold:** business-ready, modelled data — star schemas, conformed dimensions, and aggregated facts — optimised for dashboards and analysts. Materialized views and metric views live here.

Table layout also includes the physical choices from D2: liquid clustering on the columns that gold queries filter by, partitioning only when it is low-cardinality and always filtered, and predictive optimization for maintenance. A modelling question that asks for a table layout should consider both the logical model (star schema, conformed dimensions) and the physical layout (clustering, file size) — the exam may test either, and a good answer names both.

### Worked example: a star schema with a Type 2 dimension and a semi-additive measure

A retailer needs a gold model for orders and inventory. The design is:

- **Fact:** `fact_orders` — one row per order, with `order_id`, `customer_id`, `product_id`, `order_date`, `amount` (additive), and `quantity` (additive).
- **Dimensions (conformed):** `dim_customer` (SCD Type 2, with `effective_from` / `effective_to` and `region`), `dim_product` (SCD Type 1, current attributes only), `dim_date`.
- **Fact:** `fact_inventory_snapshot` — one row per product per day, with `balance` (semi-additive — do not sum across days).
- **Presentation:** a materialized view `gold_daily_revenue` that joins `fact_orders` to the conformed dimensions with an effective-dated join for the customer, and a metric view `revenue` that defines revenue once so every dashboard agrees on it.

```sql
-- Gold: daily revenue, with the region effective at order time
CREATE OR REFRESH MATERIALIZED VIEW gold_daily_revenue AS
SELECT
  DATE(o.order_ts) AS order_date,
  d.region AS region_at_order_time,
  COUNT(*) AS order_count,
  SUM(o.amount) AS total_revenue
FROM fact_orders o
JOIN dim_customer d
  ON o.customer_id = d.customer_id
 AND o.order_ts >= d.effective_from
 AND (o.order_ts < d.effective_to OR d.effective_to IS NULL)
GROUP BY DATE(o.order_ts), d.region;
```

Why this is correct: the fact is additive (revenue can be summed), the dimension join is effective-dated (so historical orders report the historical region), the dimensions are conformed (the same `dim_customer` is used by every fact), and the inventory balance is kept separate as a semi-additive snapshot that is never summed across time. If a question changed the customer dimension to SCD Type 1, the effective-dated join would be replaced by a simple `customer_id` join — the model follows the SCD type.

### Common traps in D9

1. **Joining a fact to a Type 2 dimension on key alone.** Use an effective-dated join, or you will report the current attribute for a historical fact.
2. **Forgetting the open-ended current row in an SCD2 join.** Handle `effective_to IS NULL` (or the far-future date) explicitly.
3. **Summing a semi-additive measure across time.** A balance summed across days is meaningless. Take the snapshot or the average.
4. **Averaging averages.** Calculate an average from its components at query time, not by averaging daily averages.
5. **Using a separate, non-conformed dimension per fact.** Conform the dimension so facts can be compared.
6. **Snowflaking a gold model without a reason.** A star schema is simpler and is the expected answer for a gold layer.
7. **Confusing a metric view with a materialized view.** A metric view defines a metric; a materialized view stores a precomputed result.
8. **Putting raw, unvalidated data in gold.** Gold is business-ready and modelled; raw data belongs in bronze.
9. **Ignoring physical layout in a modelling question.** A gold table should also be clustered on its common filter columns (D2).
10. **Using SCD Type 2 when history does not matter.** If history has no analytical value, SCD Type 1 is simpler and cheaper — do not version every change.

---

## How to Use These Notes on Exam Day

1. **Read the scenario first, the options second.** The scenario tells you the requirement, the tolerance, and the constraint. The options are often all plausible in isolation; only one matches the scenario's specific requirement.
2. **Name the trade-off.** For every question, ask: what does the correct answer cost, and what does each distractor get wrong? If you cannot name the cost, you are guessing.
3. **Match the mechanism to the need.** Mask vs row filter, `ROWS` vs `RANGE`, streaming table vs materialized view, `parse_json` vs `try_parse_json`, partitioning vs liquid clustering — the exam is, at its core, a test of matching the right mechanism to the stated need.
4. **Do not over-engineer.** The simplest correct answer is usually the right one. If a question can be solved with a broadcast join, do not answer with a cluster resize. If it can be solved with a parameter override, do not answer with a job edit.
5. **Trust the decision rules.** The tables in these notes are the exam in miniature. If you can reproduce the decision rules from memory — when to use each table type, each expectation action, each join, each optimisation — you can answer most questions even if you forget a specific syntax detail.
