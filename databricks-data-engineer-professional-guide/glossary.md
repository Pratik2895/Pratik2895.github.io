# Databricks Certified Data Engineer Professional — Glossary

70+ terms, alphabetical. Each definition is written in the Databricks exam context: what the term means, when it matters, and — where a confusion is likely — what not to mistake it for. Definitions are 1–3 sentences; a "Don't confuse with" note is added where the exam commonly tests the distinction.

## A

**ABAC (Attribute-Based Access Control)** — Access control driven by attributes rather than by named lists of users and tables, in Databricks implemented with governed tags and policies (for example, users with a `finance` attribute may read tables tagged `department: finance`). It scales better than granting access table by table when the rule should apply to any object carrying a given attribute. Don't confuse with role-based access control, which grants permissions to a named role or group regardless of an object's attributes.

**Adaptive Query Execution (AQE)** — Spark's runtime optimiser, enabled by default in Databricks Runtime, which adjusts a query plan during execution based on actual data sizes, for example by coalescing shuffle partitions, switching to a broadcast join when a side turns out small, or splitting skewed partitions. It is the mechanism that fixes many join and skew problems automatically. Don't confuse with Photon, which is the execution engine; AQE is the planner that adapts the plan Photon (or the JVM engine) then runs.

**Additive measure** — A measure that can be summed meaningfully across every dimension, including time, such as revenue, quantity, or amount. Summing revenue across days, regions, and customers gives a correct total. Don't confuse with a semi-additive measure, which cannot be summed across time.

**All-purpose compute** — An interactive cluster that stays running for notebooks, exploration, and ad-hoc analysis, billed for the whole time it is up, including idle time. It is the right choice for interactive work and the wrong choice for a scheduled production job. Don't confuse with Jobs compute, which starts for a run and terminates when it finishes.

**AUTO CDC** — The declarative change-data-capture feature of Lakeflow Declarative Pipelines, implemented with `APPLY CHANGES`, which applies inserts, updates, and deletes from a change feed to a target table and maintains an SCD Type 1 or Type 2 dimension. You declare the keys, the sequence column, and the SCD type, and the engine handles ordering and history. Don't confuse with Change Data Feed (CDF), which is a Delta table property that records changes; AUTO CDC is the pipeline operation that consumes a change feed.

**Auto Loader** — Databricks' incremental file-ingestion service (`cloudFiles` in Python, `read_files` in SQL) that discovers new files in cloud storage as they arrive, infers their schema, and processes only the new files. It is the standard way to build a bronze layer from files, replacing a manual list-and-read loop. Don't confuse with a batch read, which re-reads the whole location on every run.

## B

**Backfill** — Reprocessing historical data for a past period, for example rerunning a job for a missed date or correcting a period after a bug fix. In Lakeflow Jobs it is normally done with a parameter override on a rerun, not by editing the job definition. Don't confuse with a full refresh, which reprocesses a pipeline's entire history rather than a single period.

**Broadcast join** — A join in which the smaller side (typically under 10 MB by default) is sent to every executor so the large side does not need to be shuffled. Use it with `broadcast()` in Python or the `/*+ BROADCAST(t) */` hint in SQL only when you know the broadcast side is small and will stay small. Don't confuse with a sort-merge join, which shuffles both sides and is the default for large-to-large joins.

**Bronze / Silver / Gold (medallion architecture)** — The three-layer lakehouse layout: bronze holds raw data as ingested, silver holds cleaned, validated, and enriched data, and gold holds business-ready, modelled data such as star schemas and aggregates. Each layer has a different quality and modelling contract, and data moves bronze → silver → gold. Don't confuse a layer with a table type: a gold layer can contain materialized views, Delta tables, and metric views.

## C

**Change Data Feed (CDF)** — A Delta Lake feature, enabled with `delta.enableChangeDataFeed = true`, that records row-level inserts, updates, and deletes so downstream consumers can read only what changed between two versions with `table_changes()`. It is a property of a Delta table, not a pipeline object. Don't confuse with AUTO CDC, which is the pipeline operation that applies a change feed to a target.

**Checkpoint** — The durable state a streaming query or streaming table keeps (offsets, progress, and watermark state) so that it resumes from where it stopped instead of reprocessing all history after a restart or failure. Losing or changing the checkpoint location forces a restart from the configured starting offset. Don't confuse with a schema location, which stores an inferred schema; a checkpoint stores processing progress.

**Clean Room** — A governed, isolated environment in which two or more parties can run agreed queries over shared data without exposing their raw data to each other, so only the governed output leaves the room. It is used for cross-organisation collaboration, such as an advertiser and a publisher measuring overlap. Don't confuse with Delta Sharing, which shares data with a recipient; a clean room lets parties compute together without sharing raw records.

**cloudFiles** — The Python Structured Streaming format name for Auto Loader (`.format("cloudFiles")`), used with options such as `cloudFiles.format`, `cloudFiles.schemaLocation`, and `cloudFiles.schemaEvolutionMode`. It is the Python spelling of the same service that SQL calls `read_files`. Don't confuse with a plain `parquet` or `json` format read, which is a batch read, not incremental ingestion.

**CLUSTER BY AUTO** — The liquid-clustering declaration that lets Databricks choose and adapt a table's clustering keys automatically based on observed query patterns, instead of requiring you to name the keys. It is the recommended default for most new tables. Don't confuse with an explicit `CLUSTER BY (col1, col2)`, where you fix the keys yourself.

**Column mask** — A masking function applied to a specific column that transforms its values for users who should not see the full value, for example showing only the last four digits of a card number, while keeping the row visible. It is the column-level application of masking in Unity Catalog. Don't confuse with a row filter, which hides entire rows rather than transforming a column value.

**Conformed dimension** — A dimension that is shared consistently, with the same keys and attributes, across multiple fact tables, so measures from different facts can be compared and joined by that dimension. If two facts use different customer dimensions, their measures cannot be compared meaningfully. Don't confuse with a fact table, which holds measurements; a conformed dimension holds the shared descriptive context.

## D

**DABs (Declarative Automation Bundles)** — The standard code-first way to define Databricks resources (jobs, pipelines, notebooks, dashboards) as YAML in a `databricks.yml` bundle, version it in Git, and deploy it with `databricks bundle validate`, `deploy`, and `run`. The bundle is the source of truth, so a UI edit to a deployed resource is overwritten by the next deploy. Don't confuse with Git folders, which sync workspace files to Git; a bundle declares resources, while Git folders version files.

**Data skipping** — Delta Lake's ability to skip files that cannot contain matching rows, using file statistics (min/max values) and, for clustered tables, clustering metadata. It is why a filter on a clustering or partition column can avoid scanning a whole table. Don't confuse with partitioning, which skips whole partitions; data skipping works at file level within any layout.

**Databricks Runtime** — The managed Spark runtime that runs notebooks, jobs, and pipelines on Databricks, including Photon, Delta Lake, and Unity Catalog integrations, in versioned releases (for example, a Long Term Support release). Library compatibility is judged against the runtime version, which is why dependency conflicts are often runtime conflicts. Don't confuse with a SQL warehouse, which is a compute endpoint for SQL workloads; the runtime is the engine that runs the code.

**Declarative pipeline** — A Lakeflow Declarative Pipeline, in which you declare datasets and their dependencies and the engine decides execution order, incremental processing, and recovery, rather than you writing imperative orchestration code. Its datasets are streaming tables, materialized views, and (via `APPLY CHANGES`) CDC targets. Don't confuse with a Lakeflow Job, which orchestrates tasks; a pipeline declares data transformations.

**Deletion vector** — A small auxiliary file that marks which rows inside a Delta data file have been deleted, so a `DELETE`, `UPDATE`, or `MERGE` that touches only a few rows does not have to rewrite the whole file. Deletion vectors make frequent small deletes and updates much faster. Don't confuse with `VACUUM`, which removes unreferenced files; a deletion vector marks rows inside a live file.

**Delta cache** — The disk cache on a cluster's local SSDs that keeps copies of Parquet data read from cloud storage, so repeated scans of the same data are faster. It is automatic on compatible compute and helps only repeated reads of unchanged data. Don't confuse with the result cache, which caches whole query results on a SQL warehouse.

**Delta Lake** — The open-source storage layer that adds transactions, schema enforcement, time travel, and change data feed to Parquet files in cloud storage, and is the default table format in Databricks. Every managed table, streaming table, and materialized view discussed in this exam is a Delta table underneath. Don't confuse with Parquet alone, which is only a file format with no transactions or versioning.

**Delta Sharing** — The open protocol for securely sharing Delta tables and other data with recipients outside your workspace, without copying the data, with row and column filtering on the shared data. The provider grants access; the recipient reads the shared table through Databricks or an open connector. Don't confuse with Lakehouse Federation, which queries a live external database; Delta Sharing shares lakehouse data outward.

**dense_rank** — A window function that assigns a rank with no gaps after ties: two rows tied for rank 1 are followed by rank 2. Use it when the ranking must be consecutive, for example assigning tiers 1, 2, 3. Don't confuse with `rank`, which leaves a gap after a tie, or with `row_number`, which never ties.

**Dimension table** — A table of descriptive context in a star schema, such as customer, product, or date, holding the attributes you filter and group by. Dimensions are joined to a fact table by foreign keys. Don't confuse with a fact table, which holds measurements.

**Driver** — The Spark process that runs the main program, builds the query plan, and coordinates executors; it is also the process that runs out of memory when you `collect()` a large result to it. A driver OOM is fixed by not collecting large data, not by adding executors. Don't confuse with an executor, which runs the tasks that process data partitions.

**Driver OOM** — See **Driver** and **Executor OOM**; a driver out-of-memory error is caused by driver-side materialisation (a large `collect()`, a large broadcast, or a driver-side operation), and is fixed on the driver side.

## E

**Effective-dated join** — A join from a fact to an SCD Type 2 dimension that matches the dimension row whose effective date range contains the fact's timestamp, so a historical fact reports the attribute value that was current at that time. It requires a condition such as `fact_ts >= effective_from AND (fact_ts < effective_to OR effective_to IS NULL)`. Don't confuse with a plain key-only join, which returns the current dimension row for every fact.

**Executor** — A Spark process on a worker node that runs tasks and holds data partitions in memory or on disk. An executor OOM is caused by a task that processes too much data at once, often from skew or a large partition. Don't confuse with the driver, which coordinates the job but does not process partitions.

**Executor OOM** — An executor out-of-memory error, caused by a single task holding too much data (skew, a large partition, a large sort or join, or a cache that does not fit). It is fixed by fixing the skew, reducing partition size, or increasing executor memory — not by changing driver memory. Don't confuse with a driver OOM, which is caused by collecting data to the driver.

**Expectation** — A declarative data-quality rule attached to a dataset in a Lakeflow Declarative Pipeline, with an action on violation: `FAIL UPDATE` (stop the update), `DROP ROW` (drop the violating row and continue), or `WARN` (keep the row and record the violation). Expectations are how quality is enforced as code, and their results appear in the pipeline event log. Don't confuse with a `CHECK` constraint on a plain table, which is a different enforcement mechanism.

## F

**Fact table** — The central table in a star schema that holds measurements (for example, order amount and quantity) and foreign keys to dimension tables. Facts are where additive measures live. Don't confuse with a dimension table, which holds descriptive attributes.

**For-each task** — A Lakeflow Job task that iterates over a list of values (for example, one run per region) without duplicating the job definition. It is the correct way to run the same logic for many values in one job. Don't confuse with duplicating a task once per value, which is unmaintainable.

**Foreign catalog** — A Unity Catalog catalog that maps to an external database through Lakehouse Federation, letting you query that database's tables from Databricks without copying the data. It is a pointer to live external data, not a copy of it. Don't confuse with a managed catalog, which holds lakehouse tables.

**Full refresh** — A pipeline update that reprocesses all history from the beginning, ignoring checkpoints and incremental state. It is used after a logic change that affects historical data, or to recover from a corrupted checkpoint. Don't confuse with a repair run, which reruns only failed tasks.

## G

**Git folders** — The workspace feature (formerly Repos) that syncs a workspace folder to a Git repository, so notebooks and files are versioned, branched, and reviewed like code. A Git folder is linked to a branch and supports commit, push, and pull from the workspace. Don't confuse with DABs, which declare Databricks resources as code; Git folders version files.

**Governed tag** — A tag whose allowed keys and values are defined and controlled by an administrator, so it is consistent and can be relied on in ABAC policies. Only authorised users can apply a governed tag. Don't confuse with a free-form tag, which any authorised user can add and which cannot be relied on for access control.

## I

**Idempotent** — A property of an operation that produces the same result whether it runs once or many times, for example a `MERGE` that upserts by key or a write that overwrites a partition. Idempotency is what makes a repair run and a retry safe. Don't confuse with a plain append, which duplicates data if it runs twice.

## J

**Jobs compute** — A dedicated cluster that starts for a Lakeflow Job run and terminates when the run finishes, giving an isolated, cost-efficient environment for scheduled work. It is the right compute for production jobs. Don't confuse with all-purpose compute, which stays running for interactive work, or with serverless compute, which is fully managed with no cluster to configure.

## L

**Lakeflow Connect** — Databricks' managed connector for ingesting from operational databases (MySQL, PostgreSQL, SQL Server, Oracle) and SaaS applications (Salesforce, Workday) with an initial snapshot followed by ongoing CDC. Use it instead of a custom JDBC polling loop when it supports the source. Don't confuse with Lakehouse Federation, which queries a live external database without ingesting it.

**Lakeflow Declarative Pipelines** — The current name for Databricks' declarative pipeline product (formerly Delta Live Tables), in which you declare streaming tables, materialized views, expectations, and AUTO CDC, and the engine manages execution, incremental processing, and recovery. Don't confuse with Lakeflow Jobs, which orchestrate tasks; a declarative pipeline declares data transformations.

**Lakeflow Jobs** — Databricks' job orchestrator, which runs a DAG of tasks (notebooks, SQL, Python files, pipeline updates, dbt, and other jobs) on a schedule or on demand, with dependencies, conditional runs, retries, and repair. It is the scheduler and orchestrator for production work. Don't confuse with a declarative pipeline, which is one kind of task a job can run.

**Lakehouse alert** — A scheduled SQL query that sends a notification (email, Slack, webhook, or another destination) when the query returns rows meeting a condition, for example when dropped rows exceed a threshold or a table has not been refreshed. The query should return rows only when there is a problem, or the alert will fire constantly and be ignored. Don't confuse with a pipeline expectation, which enforces quality inside the pipeline; an alert notifies a human after the fact.

**Lakehouse Federation** — The ability to query data in an external database from Databricks, through a foreign catalog, without copying the data into the lakehouse. It is for live access, exploration, and joining external data to lakehouse data, not for repeated high-volume analytics. Don't confuse with Delta Sharing, which shares lakehouse data outward, or with Lakeflow Connect, which ingests external data.

**Lineage** — The recorded history of where a table came from and what depends on it, captured automatically in Unity Catalog for tables, notebooks, jobs, and dashboards. Lineage lets a user trace a gold table back to its bronze source and see what will break if a source changes. Don't confuse with a comment, which documents meaning; lineage documents provenance.

**Liquid clustering** — Delta Lake's adaptive data layout, declared with `CLUSTER BY`, in which Databricks continuously reorganises data on write and during optimisation without requiring a full rewrite when the clustering keys change. It is the recommended default layout for new tables, replacing partitioning and Z-ordering in most cases. Don't confuse with partitioning, which physically separates files by a fixed column, or with Z-ordering, which requires a full rewrite to change keys.

## M

**Managed table** — A table whose data files are managed by Databricks (stored in the catalog's managed location) and deleted when the table is dropped. In Unity Catalog this is the default for tables created without an external location. Don't confuse with an external table, whose files live in a location you control and survive dropping the table.

**Masking** — The Unity Catalog mechanism that transforms the value of a column for a user who should not see its full value, for example showing only the last four digits of a card number or replacing an email with a masked value, while keeping the row visible. It is implemented with a masking function applied to the column. Don't confuse with a row filter, which hides entire rows; masking hides part of a value.

**Materialized view** — A precomputed query result in a declarative pipeline that is refreshed incrementally when possible (or fully when the query requires it) and is always derived from other datasets by a query. It is the standard presentation object for silver and gold layers. Don't confuse with a streaming table, which processes new data incrementally from a source, or with a Delta table, which you can write to directly; you never insert into a materialized view directly.

**Medallion architecture** — The bronze → silver → gold lakehouse layout: bronze holds raw data as ingested, silver holds cleaned and validated data, and gold holds business-ready modelled data. Each layer has a different quality and modelling contract. Don't confuse a layer with a table type, since a gold layer can contain materialized views, Delta tables, and metric views.

**MERGE** — The Delta Lake `MERGE INTO` statement that upserts data: it inserts new rows, updates matching rows, and optionally deletes rows, in a single atomic operation keyed by a match condition. It is the standard way to apply a change feed to a Delta table outside AUTO CDC. Don't confuse with a plain `INSERT`, which only adds rows and cannot update existing ones.

**Metric view** — A governed, reusable definition of a metric (for example, revenue as `SUM(amount)` where `status = 'completed'`) that is defined once and used by every dashboard and query, so the metric means the same thing everywhere. A metric view stores a definition, not data. Don't confuse with a materialized view, which stores a precomputed result.

## N

**Non-additive measure** — A measure that cannot be summed across any dimension, such as a ratio, a percentage, or an average, which must be calculated from its components at query time. Averaging daily averages does not give the monthly average unless weighted. Don't confuse with an additive measure, which can be summed, or a semi-additive measure, which can be summed across some dimensions but not time.

## O

**OPTIMIZE** — The Delta Lake command that compacts small files into larger ones and, for liquid-clustered tables, applies clustering. It rewrites files but does not delete data. Don't confuse with `VACUUM`, which deletes unreferenced files; `OPTIMIZE` compacts, `VACUUM` reclaims.

## P

**Parameter override** — A value supplied when a job is run or repaired that replaces a job parameter for that run only, without editing the job definition, for example a different run date for a backfill. It is the correct way to do a one-off rerun with different inputs. Don't confuse with editing the job, which changes the definition for every future run.

**Partitioning** — The physical separation of a Delta table's files by the values of one or more partition columns (`PARTITIONED BY`), so queries that filter on the partition column can skip whole partitions. It works best for a low-cardinality column that is almost always filtered, and creates a small-files problem for high-cardinality columns. Don't confuse with liquid clustering, which adapts without a fixed partition layout.

**Photon** — Databricks' native vectorised query engine, written in C++, that accelerates SQL and DataFrame workloads on compatible compute. It is enabled by default where supported and requires no code changes, but it does not accelerate arbitrary Python UDFs. Don't confuse with AQE, which adapts the query plan; Photon is the engine that executes it.

**Pipeline event log** — The per-pipeline event log for a Lakeflow Declarative Pipeline, recording update start and success or failure, flow progress, and data-quality expectation results (how many rows passed, dropped, or failed each expectation). It is the first place to look when a pipeline fails or drops rows. Don't confuse with a system table, which is workspace-wide; the event log is per-pipeline.

**Predictive optimization** — A Unity Catalog managed service that automatically runs `OPTIMIZE` and `VACUUM` on tables that need it, based on observed usage, so routine compaction and vacuuming do not need manual jobs. It handles maintenance, not query design or clustering-column choice. Don't confuse with predictive clustering, which is the automatic choice of clustering keys under `CLUSTER BY AUTO`; predictive optimization is the maintenance service.

**PySpark** — The Python API for Apache Spark, used in Databricks notebooks and jobs to write DataFrame and Structured Streaming code. It is the Python side of the D1 exam, alongside Spark SQL. Don't confuse with plain Python: PySpark code builds a distributed plan that runs on executors, and operations such as `collect()` move data to the driver.

## Q

**Query profile** — The per-query execution report in the SQL editor and the Spark UI's SQL tab, showing the physical plan, time spent in each operator, rows and bytes read, and whether data spilled to disk. It is the primary tool for diagnosing a slow or failing query: read it before optimising. Don't confuse with the Spark UI's Stages tab, which shows job and stage progress; the query profile shows a single query's plan and operators.

## R

**rank** — A window function that assigns a rank with gaps after ties: two rows tied for rank 1 are followed by rank 3. Use it when the rank must reflect how many rows are ahead. Don't confuse with `dense_rank`, which has no gaps, or with `row_number`, which never ties.

**read_files** — The SQL table-valued function that is Auto Loader's SQL form, used inside a streaming table definition to incrementally ingest files (for example, `SELECT * FROM STREAMING read_files('/Volumes/landing/orders', format => 'json')`). It supports the same schema-inference and evolution options as `cloudFiles`. Don't confuse with a plain file read, which is a batch read.

**Repair run** — A rerun of a failed Lakeflow Job run that reruns only the failed tasks and their downstream dependents, skipping tasks that already succeeded. It is the correct recovery for a mid-job failure. Don't confuse with a full rerun, which reprocesses every task, or with a full refresh, which reprocesses a pipeline's history.

**Rescued data** — Data that does not match the expected schema (extra columns, type mismatches, malformed fields) captured in the `_rescued_data` column by Auto Loader or by a read with a rescued-data column enabled, instead of being dropped or failing the job. Monitoring `_rescued_data` is how you detect schema drift without losing rows. Don't confuse with an expectation's dropped rows, which are counted in the event log but not stored as data.

**Result cache** — The SQL warehouse cache that returns an identical query's previous result instantly, provided the underlying data has not changed and the query text is identical. It helps repeated identical queries, not first runs or queries over changing data. Don't confuse with the Delta cache, which caches data files on disk.

**Row filter** — A Unity Catalog row-level security mechanism that controls which rows a user can see, for example a regional manager seeing only rows where `region = 'Ontario'`. Filtered rows are invisible to that user. Don't confuse with masking, which hides part of a column value but keeps the row visible.

**row_number** — A window function that assigns a unique sequential number within a partition, arbitrarily breaking ties. It is the correct function for deduplication (`ROW_NUMBER() = 1` per key), because it guarantees exactly one row per partition. Don't confuse with `rank` or `dense_rank`, which can assign the same rank to tied rows.

**run_if** — A Lakeflow Job task setting that runs a task only when its upstream tasks finish with a specified outcome, for example `ALL_FAILED` for a failure-notification task. It is how conditional branches are built inside a job. Don't confuse with `depends_on`, which only says a task runs after its upstream tasks; `run_if` adds the outcome condition.

## S

**SCD Type 1** — A slowly changing dimension that overwrites history: the target holds only the current value, and a change replaces the old value with no record of what it was. Use it for corrections and for attributes whose history has no analytical value. Don't confuse with SCD Type 2, which preserves history as a new row.

**SCD Type 2** — A slowly changing dimension that preserves history: each change creates a new row with an effective date range, and the old row is closed rather than overwritten. Use it when history matters, such as a customer's region at the time of an order, and join to it with an effective-dated join. Don't confuse with SCD Type 1, which keeps only the current value.

**Schema evolution** — The handling of a change in a source's schema (a new column, a removed column, or a type change) during ingestion, controlled in Auto Loader by `schemaEvolutionMode` (`addNewColumns`, `failOnNewColumns`, `rescue`, or `none`). The mode decides whether a new column is added, fails the pipeline, is rescued, or is silently ignored. Don't confuse with schema inference, which is the initial guessing of a schema from sample data.

**Schema inference** — The process of guessing a table's schema from a sample of its data, used by Auto Loader and by CSV/JSON reads when no explicit schema is given. It is convenient but can be wrong when later data differs from the sample, so production pipelines should pin the schema or use rescued data. Don't confuse with schema evolution, which is how a known schema handles later changes.

**Semi-additive measure** — A measure that can be summed across some dimensions but not across time, such as an account balance or inventory level: summing balances across customers at a point in time is meaningful, but summing a balance across days double-counts it. Handle it as a snapshot (for example, the month-end balance) or an average, not a sum across time. Don't confuse with an additive measure, which can be summed across time, or a non-additive measure, which cannot be summed at all.

**Serverless compute** — Fully managed compute that scales automatically, bills per second of use, and requires no cluster configuration, used by default for Lakeflow Declarative Pipelines, SQL warehouses, and Lakeflow Jobs. It is the right choice when you want no cluster management and fast startup. Don't confuse with Jobs compute, which is a dedicated cluster you configure for a run.

**Service principal** — A non-human application identity used by CI, automation, and production jobs to authenticate to Databricks, instead of a personal user account, with permissions scoped to exactly what the automation needs. Using one means a deployment does not break when a person leaves. Don't confuse with a user account, which belongs to a person and should not own production automation.

**Skew** — A condition in which one join key or partition holds far more rows than the others, so one task runs far longer than the rest and can run out of memory. Symptoms are one slow task in the query profile; fixes are AQE (which can split skewed partitions), salting, or handling the skewed key separately. Don't confuse with a generally large table, which is slow everywhere; skew is slow in one place.

**Snowflake schema** — A normalised star schema in which dimensions are split into multiple related tables (for example, product → category → department). It saves a little storage but makes queries more complex, and the exam generally prefers a star schema for a gold layer. Don't confuse with the Snowflake platform, which is a different data warehouse product.

**Spark UI** — The web interface for a running or completed Spark application, with Jobs, Stages, Storage, Executors, and SQL tabs, used to diagnose failures and slowness. The Stages tab shows failed tasks; the SQL tab shows the query profile. Don't confuse with the query profile alone, which is one tab's view of a single query.

**Star schema** — The standard analytical model with a central fact table surrounded by dimension tables, used for gold layers because it is simple to query and efficient for aggregations. Don't confuse with a snowflake schema, which normalises dimensions into multiple tables.

**Streaming table** — A Lakeflow Declarative Pipeline dataset that processes new data incrementally from an append-only or change-feed source, maintaining a checkpoint so it resumes where it stopped. It is the right object for bronze ingestion from Auto Loader, Kafka, or a CDC feed. Don't confuse with a materialized view, which is a precomputed query result, or with a Delta table, which you write to directly.

**Structured Streaming** — Spark's streaming API, used in Databricks to read unbounded sources (files via Auto Loader, Kafka, Kinesis) and process them incrementally with watermarks and checkpoints. Streaming tables are built on it. Don't confuse with batch processing, which reads a fixed dataset once.

**System tables** — Queryable tables in the `system` catalog that record workspace activity, including `system.access.audit` (who did what), `system.billing.usage` (how much each workload cost), and `system.query.history` (which queries ran and how long they took). They are the authoritative source for audit, billing, and query history, but they are not real-time. Don't confuse with the pipeline event log, which is per-pipeline and holds expectation results.

## T

**Task value** — A small value passed from one Lakeflow Job task to a downstream task, for example a file list or a partition date discovered by an upstream task. It lets a job avoid hard-coding values that are only known at runtime. Don't confuse with a job parameter, which is set when the job is triggered.

**Time travel** — Delta Lake's ability to query a table as it was at a past version or timestamp (`VERSION AS OF` or `TIMESTAMP AS OF`), made possible because old file versions are kept until `VACUUM` removes them. It is how you roll back after a bad write and how a right-to-erasure request must be completed by vacuuming. Don't confuse with Change Data Feed, which records row-level changes; time travel reads a whole past snapshot.

## U

**Unity Catalog** — Databricks' unified governance layer for data and AI assets, providing a three-level namespace (catalog → schema → table), centralised permissions, lineage, audit, masking, row filters, and governed tags. All governance in this exam (D7, D8) is Unity Catalog governance. Don't confuse with the legacy Hive metastore, which had workspace-scoped, less centralised governance.

## V

**VACUUM** — The Delta Lake command that deletes files no longer referenced by the current table version and older than the retention threshold (default 7 days), reclaiming storage. It destroys time travel beyond the retention period, so it must never be run with a zero-hour retention in production without a deliberate reason. Don't confuse with `OPTIMIZE`, which compacts files; `VACUUM` deletes unreferenced ones.

**VARIANT** — Databricks' semi-structured data type for JSON-like data, which stores the parsed structure so nested fields can be queried with colon syntax (for example, `payload:customer:id`). It is the preferred way to store JSON with a varying schema in a Delta table. Don't confuse with a `STRING` column holding JSON text, which must be parsed on every read.

## W

**Watermark** — A threshold in Structured Streaming that says how long to wait for late data before considering a window closed, for example `.withWatermark("event_ts", "10 minutes")`. Data arriving later than the watermark for a window is dropped. Don't confuse with a checkpoint, which stores progress; a watermark is a lateness policy.

**Wheel** — A Python package file (`.whl`) used to ship shared code, UDFs, and dependencies to a cluster or a job as a declared library, versioned with the job rather than installed interactively. It is the production alternative to `%pip install` inside a notebook. Don't confuse with a notebook-scoped install, which is per-session and not versioned with the job.

## Z

**Z-order** — A Delta Lake file-layout technique (`OPTIMIZE ... ZORDER BY (col1, col2)`) that co-locates related data within files by sorting on multiple columns, enabling data skipping for multi-dimensional filters. It requires a full `OPTIMIZE` rewrite to take effect or to change keys, and is generally superseded by liquid clustering for new tables. Don't confuse with partitioning, which separates files by column values, or with liquid clustering, which adapts without a full rewrite.
