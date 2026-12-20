# Practice Questions — 60 Original Questions

**All 60 questions below are original, written for this guide from the published exam guide. They are NOT real exam questions, NOT copied from ExamTopics, Udemy, or any dump. Single-answer MCQ, 4 options, scenario-style like the real exam.**

Distribution (matching the exam weights): Developing Code 14 · Cost & Performance 9 · Ingestion 7 · Manipulation 7 · Monitoring 6 · Debugging/Deploying 6 · Security 5 · Governance 3 · Modeling 3 = **60**.

Try them timed first (120 min for 60, like the real exam), then read the explanations — including for questions you got right. The same 60 questions, in exam-mixed order, are in `mock-exam.md`.

---

## Domain 1 — Developing Code for Data Processing (23%) — Q1–Q7

**Q1.** A team runs a nightly job that reads new files from cloud storage. Files arrive continuously with no reliable manifest, and re-reading the whole folder each night is getting slower. Which approach should they use?
- A. List the folder in Python each run and read every file
- B. Use Auto Loader (`cloudFiles`) or Lakeflow `read_files` with stored progress
- C. Copy all files into a Delta table once a week
- D. Use a streaming table with a fixed 24-hour trigger and no checkpoint

**Answer: B.** Auto Loader / `read_files` discovers new files incrementally and stores progress, so only new arrivals are consumed. A re-scans everything; C loses freshness; D's checkpoint is what makes incremental recovery work — removing it breaks exactly-once progress.

**Q2.** A Lakeflow Declarative Pipeline has a silver table with an expectation that quarantines bad rows. A pipeline run fails an expectation, but the Spark stages otherwise complete. Where should the engineer look first to find the violated rule?
- A. The driver stdout log only
- B. The pipeline event log — quality / error records for the expectation
- C. The Jobs list, without any execution records
- D. The table comment on the silver table

**Answer: B.** Pipeline event logs distinguish data-quality rejection from physical Spark failure and record the violated expectation. Driver logs show execution, not the rule; a jobs list can't isolate the expectation; a comment is metadata, not a log.

**Q3.** Customer updates must replace prior attribute values without retaining historical versions. Which CDC design fits?
- A. AUTO CDC with SCD Type 2
- B. AUTO CDC keyed by customer ID with SCD Type 1
- C. Full overwrite of the dimension every hour
- D. Append-only Bronze with no CDC

**Answer: B.** SCD Type 1 upserts the latest value per business key and intentionally does not preserve history. Type 2 is the history-preserving choice. Full overwrite is wasteful and loses the incremental benefit; append-only never applies updates.

**Q4.** A notebook imports a team's reusable transformation package on Jobs compute, but the package only exists on a developer's laptop. What is the right fix?
- A. Paste the package source into each notebook cell
- B. Build and attach a versioned Python wheel to the job environment
- C. Install the package on the developer's laptop again
- D. Run the job on the developer's personal all-purpose cluster

**Answer: B.** A wheel packages importable code and dependencies for controlled installation on supported compute. Pasting duplicates code; the laptop install never propagates to remote execution; a personal cluster couples production to one person's session.

**Q5.** A transformation should be composed and unit-tested without writing to production tables. Which design fits?
- A. Couple all logic to a hard-coded `saveAsTable` call
- B. Implement a pure DataFrame-to-DataFrame function and invoke it with `DataFrame.transform`
- C. Test only by running the full production job
- D. Write to a temporary production table and delete it after

**Answer: B.** A pure transform isolates logic and can be tested on small in-memory Spark fixtures. A hard-coded write makes the function untestable without mutating a table.

**Q6.** A scheduled ETL must not depend on analysts keeping a shared interactive cluster running. What should be implemented?
- A. Attach the job to a developer's personal all-purpose cluster indefinitely
- B. Run the ETL task on dedicated Jobs compute with an appropriate workload lifecycle
- C. Replace the job with a pinned dashboard refresh
- D. Pin the interactive cluster so it never terminates

**Answer: B.** Jobs compute separates scheduled production execution from interactive sessions. A personal cluster creates operational coupling; a dashboard refresh doesn't run ETL code; pinning an interactive cluster is a cost and reliability anti-pattern.

**Q7.** A streaming aggregation must eventually evict state for late windows. Which setting is required?
- A. Keep unlimited aggregation state with no watermark
- B. Set an event-time watermark with a justified lateness threshold
- C. Use append mode with no watermark
- D. Increase driver memory

**Answer: B.** Watermarks provide event-time bounds for state cleanup and define which very late records can be dropped. Unlimited state grows without bound; driver memory doesn't evict state.

---

## Domain 2 — Cost & Performance Optimization (15%) — Q8–Q12

**Q8.** A Unity Catalog managed Delta table needs clustering keys to adjust automatically as filters change; manually chosen permanent keys are disallowed. Which choice fits?
- A. Partition permanently by one high-cardinality identifier
- B. Use a ZORDER clause together with active liquid clustering
- C. Use `CLUSTER BY AUTO` on the eligible managed table with predictive optimization
- D. Partition by date and add ZORDER on every column

**Answer: C.** `CLUSTER BY AUTO` + predictive optimization adapts clustering from observed query patterns. Permanent partitioning by high-cardinality ID creates many small files; ZORDER and liquid clustering are alternatives, not simultaneous settings for one table.

**Q9.** Incremental writes have produced many tiny Delta files and scans spend time opening them. A popular identifier also causes one shuffle partition to dominate a join. Which pair fixes both?
- A. Run VACUUM alone; increase the result row limit
- B. Run eligible OPTIMIZE compaction (or rely on automatic compaction); enable/tune AQE skew-join handling
- C. Run VACUUM alone; force a broadcast join of the large fact table
- D. Delete the table and reload it daily

**Answer: B.** OPTIMIZE consolidates small files and reduces file-open overhead; AQE can split overly large shuffled partitions when skew is recognised. VACUUM removes unused files, it does not compact live data; a row limit doesn't redistribute join keys.

**Q10.** A query shows huge shuffle bytes despite joining a tiny lookup dimension. What should the engineer check first?
- A. Count the colours on the dashboard chart
- B. Inspect the physical join strategy / query profile and evaluate a broadcast join or better statistics
- C. Add more worker nodes and re-run
- D. Cache the large fact table

**Answer: B.** Plan and shuffle metrics reveal whether a small-side broadcast opportunity was missed. More workers don't fix a bad join strategy; caching the large side is the wrong side to cache.

**Q11.** A managed table does not yet have predictive optimization enabled, and engineers waste time scheduling statistics, cleanup and compaction manually. What should they do?
- A. Disable background maintenance and hand-run the same script hourly
- B. Enable / use supported predictive optimization for eligible Unity Catalog managed tables
- C. Convert the table to an unmanaged CSV directory
- D. Schedule VACUUM every hour

**Answer: B.** Predictive optimization selects useful maintenance operations from workload signals and table state. A fixed script ignores changing patterns; unmanaged CSV loses Delta/Unity Catalog benefits; hourly VACUUM risks time travel.

**Q12.** A large fact table joins a reliably small reference dimension on an equijoin key. Which join strategy is best?
- A. Force a sort-merge shuffle of both sides
- B. Use a broadcast join of the small dimension where memory allows
- C. Repartition both inputs by key before joining
- D. Use a cross join and filter afterwards

**Answer: B.** Broadcasting avoids shuffling the much larger fact input across the cluster. Sort-merge shuffles both sides unnecessarily; repartitioning both is wasteful when one side is tiny; a cross join explodes rows.

---

## Domain 3 — Data Ingestion & Acquisition (12%) — Q13–Q16

**Q13.** A partner supplies CSV invoices with embedded commas and quotation marks. Which reader behaviour must be configured?
- A. Read the objects as plain text records and split on commas in code
- B. Use the CSV parser with the appropriate quote and escape rules
- C. Read the table using Delta Lake format
- D. Ingest as JSON with schema inference

**Answer: B.** The CSV parser handles separators inside quoted values when quote rules match the input. Splitting in code corrupts amounts and addresses; Delta/JSON readers don't parse CSV quoting.

**Q14.** Analysts need governed read access to a supported external database without copying all its tables. Which approach fits?
- A. Replicate every table as CSV before any query
- B. Create a Unity Catalog connection and foreign catalog with scoped source credentials (Lakehouse Federation)
- C. Give analysts the database password directly
- D. Copy the database nightly into Delta

**Answer: B.** Lakehouse Federation queries remote data using connection-level authentication and Unity Catalog controls, with no full duplication. Full copies add freshness and storage costs; sharing passwords violates least privilege.

**Q15.** An imaging feed includes raw binary objects and requires bytes plus file metadata. How should it be ingested?
- A. Read the images as delimited CSV rows
- B. Read input with Spark's `binaryFile` source (or a supported binary-file ingestion format)
- C. Read as JSON records
- D. Load the file paths only, without the bytes

**Answer: B.** Binary-file readers retain file content and metadata rather than assuming line-oriented text. CSV/JSON parsers cannot reliably represent arbitrary binary payloads.

**Q16.** A cleanup job removes old Delta log and data files, and auditors later cannot time-travel to required dates. Which setting should have been coordinated?
- A. The cluster's auto-termination timeout
- B. VACUUM retention, aligned with required history and recovery windows
- C. The dashboard refresh interval
- D. The notebook's widget defaults

**Answer: B.** VACUUM removes unreferenced files beyond the retention period. Retention must cover compliance / streaming-reader windows before aggressive cleanup. The other options don't control file retention.

---

## Domain 4 — Data Manipulation (12%) — Q17–Q20

**Q17.** A report must compare each shipment's delay with the immediately preceding shipment for the same route. Which function fits?
- A. `sum` over a customer-partitioned window
- B. `lag` in a route-partitioned, timestamp-ordered window
- C. `dense_rank` for the ordering
- D. A self-join on shipment ID

**Answer: B.** `lag` retrieves the prior ordered row without a self-join. `sum` is an aggregate, not a prior-row lookup; `dense_rank` ranks, it doesn't return the prior value.

**Q18.** A ranking report should assign tied sellers the same position and leave a gap before the next rank. Which function has that rule?
- A. `dense_rank`
- B. `row_number`
- C. `rank`
- D. `ntile(4)`

**Answer: C.** `rank` assigns equal positions to ties and skips subsequent ordinals. `dense_rank` gives ties the same position but no gap; `row_number` never ties; `ntile` buckets.

**Q19.** A small fraction of source JSON strings is malformed and must be quarantined rather than abort the load. Which parsing approach fits?
- A. `parse_json` and assume invalid documents are silently ignored
- B. `try_parse_json` and route NULL parse results to a reject path
- C. Cast the string to VARIANT with no error handling
- D. Drop the whole batch if any row is malformed

**Answer: B.** `try_parse_json` returns NULL for unparseable input instead of failing; the NULLs can be routed to quarantine. Strict `parse_json` raises an error; silent ignoring loses auditability; dropping the batch loses good rows.

**Q20.** A dashboard must see revised window totals after each trigger, even while windows remain open. Which output mode serves it?
- A. Append mode
- B. Complete mode
- C. Update mode
- D. Ignore mode

**Answer: C.** Update mode emits aggregate rows changed during the latest trigger; consumers must handle revisions. Append mode only emits new rows once a window closes; complete mode rewrites the whole result each trigger.

---

## Domain 5 — Monitoring and Alerting (10%) — Q21–Q23

**Q21.** Security is investigating who accessed a protected table last week. Which system data is relevant?
- A. Cluster CPU counters
- B. Query Unity Catalog audit events in `system.access.audit`
- C. Table comment strings
- D. Billing list-price records

**Answer: B.** Audit records capture operations and identities for governance investigations. CPU counters measure performance, not identity; comments are metadata; billing is cost, not access.

**Q22.** A warehouse team must find slow or failing SQL statements over the past week. A dashboard query is also slow and operators suspect many files are scanned despite selective filters. Which pair is defensible?
- A. Inspect query history / system query records; inspect the query profile for scan, pruning and data-skipping metrics
- B. Examine a jobs list only; read the final result table
- C. Use table comments as the performance log
- D. Restart the warehouse and re-run

**Answer: A.** Query history associates statement timings/outcomes with specific SQL; the profile exposes physical-plan work and can reveal unnecessary scans. A jobs list can't isolate warehouse SQL; comments contain no execution data.

**Q23.** A Lakeflow pipeline fails an expectation. Which statement best describes how to distinguish that from a Spark execution failure?
- A. Check whether worker CPUs reached 100%
- B. Inspect the pipeline event log — quality/error records identify the violated rule; Spark stages completing normally points to a data-quality rejection, not a physical failure
- C. Increase driver memory and re-run
- D. Delete the pipeline and recreate it

**Answer: B.** Declarative pipeline logs distinguish data-quality rejection from physical execution failure. CPU % doesn't identify an expectation; driver memory doesn't fix a bad row; recreating the pipeline hides the evidence.

---

## Domain 6 — Debugging and Deploying (10%) — Q24–Q26

**Q24.** Workers fail while one high-cardinality aggregation holds too much state per task. What should the engineer inspect first?
- A. Increase only the driver's memory
- B. Inspect executor logs and partition / aggregation memory pressure before tuning
- C. Remove job email notifications
- D. Check whether worker CPUs reached 100%

**Answer: B.** Executor OOM occurs on workers and may persist despite extra driver capacity; oversized partitions / working sets must be identified first. Notifications don't affect memory; CPU % doesn't diagnose memory pressure.

**Q25.** A release pipeline must catch invalid bundle resource schemas before updating a workspace. Which step fits the preflight stage?
- A. Run `databricks bundle run` before validating
- B. Run `databricks bundle validate` for the selected target
- C. Deploy directly and fix errors in production
- D. Copy notebook cells into the production job

**Answer: B.** `bundle validate` checks bundle configuration and referenced resources without deploying — it's the read-only CI preflight. `bundle run` executes a workflow; deploying first defeats the preflight purpose.

**Q26.** A deployment has different development and production users, but both need consistent access to a declared Lakeflow job. Which identity design is appropriate?
- A. Use each developer's personal token for deployment
- B. Execute deployment through a dedicated CI service principal
- C. Share one developer's password
- D. Deploy manually from a personal laptop each time

**Answer: B.** A non-human deployment principal provides traceable automated releases with narrowly scoped permissions. Personal tokens tie releases to an employee's lifecycle; sharing passwords violates least privilege and auditability.

---

## Domain 7 — Ensuring Data Security and Compliance (8%) — Q27–Q28

**Q27.** A team must enforce that only analysts with a specific governed tag can see a PII column, and the policy must apply automatically to new columns with that tag. Which mechanism fits?
- A. Add a table comment saying "PII — do not share"
- B. Use attribute-based access control (ABAC) with governed tags, plus column masking where needed
- C. Create a separate copy of the table for each analyst
- D. Filter PII in every dashboard query manually

**Answer: B.** ABAC with governed tags applies policy by classification, including to future tagged columns; masking protects values that are visible in shape but not in content. A comment is not enforcement; per-analyst copies and per-query filters don't scale and are easy to miss.

**Q28.** A customer exercises the right to erasure. Which approach actually removes their data?
- A. Filter the customer out in a view
- B. Run a Delta `DELETE` (or equivalent erasure) against the underlying table(s), including any copies / snapshots in scope
- C. Rename the customer's ID in the dashboard
- D. Revoke the customer's login

**Answer: B.** Erasure must delete the data from storage, not just hide it in one view. Filtering, renaming in a dashboard, and revoking a login all leave the underlying rows intact.

---

## Domain 8 — Data Governance (5%) — Q29

**Q29.** A table's purpose is unclear and analysts repeatedly misuse a timestamp column. What addition most directly explains its intended meaning?
- A. Attach a standardized governed tag to the table
- B. Add a descriptive table and column comment
- C. Grant SELECT to more users
- D. Rename the table with a longer name

**Answer: B.** Comments document business semantics and caveats in the catalog for discoverability. Tags are for structured classification, not rich explanation; grants and renames don't explain meaning.

---

## Domain 9 — Data Modeling (5%) — Q30

**Q30.** Finance and marketing need identical definitions for "region" across several fact datasets. Account balances may be summed across accounts but must not be summed across daily snapshots. Which implementation satisfies both?
- A. Give every fact table a separate conflicting region lookup; sum every daily balance across the month
- B. Use a shared conformed region dimension with governed keys/definitions; model balance as a semi-additive measure with end-of-period aggregation
- C. Replace region with the current user's location; sum daily balances
- D. Use a conformed dimension but sum balances across time as total monthly assets

**Answer: B.** Conformed dimensions enable consistent slicing/joining across subject areas; snapshot balances are additive by entity but summing them over time double-counts the same holdings — end-of-period aggregation is the correct semi-additive treatment.

---

## Domain 1 — Developing Code for Data Processing (23%) — Q31–Q37

**Q31.** A team receives click events continuously in cloud storage and must process each new event once, with low latency, into a silver table. A second team needs a precomputed daily revenue aggregate that refreshes once each morning. Which pairing is correct?

- A. Streaming table for both, with the aggregate refreshed by a manual notebook run
- B. Materialized view for both, with a 5-second refresh trigger on each
- C. Streaming table for the click events; materialized view for the daily aggregate
- D. Materialized view for the click events; streaming table for the daily aggregate

**Answer: C.** A streaming table incrementally processes continuously arriving data exactly once, which fits the click stream. A materialized view precomputes and stores a query result on a refresh schedule, which fits a once-a-morning aggregate. Swapping them forces either batch refresh on a stream or continuous processing of a daily aggregate.

**Q32.** A Lakeflow Declarative Pipeline has an expectation on an orders table: order amounts must be positive. The team wants invalid rows removed from the output so downstream reports never see them, but the pipeline should keep running. Which expectation action fits, and how does it differ from failing?

- A. `expect_or_fail` — invalid rows are dropped and the run continues
- B. `expect_or_drop` — invalid rows are excluded from the output and the pipeline continues; `expect_or_fail` would stop the run on the first violation
- C. Plain `expect` — invalid rows are dropped and an alert is sent
- D. `expect_or_fail` — invalid rows are kept but flagged in a quarantine table

**Answer: B.** `expect_or_drop` quarantines violating rows out of the target while the pipeline keeps running. `expect_or_fail` halts the pipeline update when a violation occurs, and a plain `expect` only records the violation while keeping the rows. Choosing between them is a decision about whether bad data should stop the pipeline or be excluded from it.

**Q33.** A Lakeflow Job has three tasks: extract, transform, and load, plus a notify task that must run only if the load fails, and a cleanup task that must run no matter what happens. Which dependency configuration is correct?

- A. Run all four tasks in parallel with no dependencies so nothing blocks anything
- B. Set the notify task to run only on success and the cleanup task to run only on failure
- C. Chain all tasks with the default run condition and add a second copy of the notify task
- D. Set the notify task's run condition to run if at least one dependency failed, and the cleanup task's run condition to run when all dependencies are done regardless of outcome

**Answer: D.** Lakeflow Jobs support per-task run conditions (`run_if`): a failure-only notification needs "at least one failed," while a cleanup task needs "all done" so it runs after success or failure. The default condition is all dependencies succeeded, which would skip both tasks exactly when they are needed.

**Q34.** A team needs a vectorized Python function that applies a complex row-wise calculation over a large DataFrame, and they want to unit-test the transformation logic on a small in-memory fixture before deploying. Which combination is best?

- A. A pandas UDF (Arrow-based, vectorized) inside a pure DataFrame-to-DataFrame transform, tested with a small fixture that includes nulls and duplicate keys
- B. A SQL UDF for the complex Python logic, with no fixture testing
- C. A plain Python UDF, because it processes rows one at a time and is therefore fastest
- D. A plain Python UDF applied directly inside the production notebook, tested only by running the full job

**Answer: A.** A pandas UDF processes data in Arrow batches and is far faster than a row-at-a-time Python UDF for vectorized logic, while a pure transform keeps the logic testable on a small fixture. The fixture must include edge cases such as nulls and duplicates, since a fixture with only clean rows can pass while production fails. A SQL UDF cannot express arbitrary Python logic.

**Q35.** A notebook uses `dbutils.widgets` dropdowns so analysts can pick a run date interactively. The same notebook is now scheduled as a production job, and the team needs the run date versioned in source control and triggerable from the Jobs API. What should change?

- A. Move the widget definitions into a second notebook that the job calls first
- B. Keep the widgets; the API can set widget values at runtime
- C. Replace the interactive widgets with job/task parameters, which are declared in the job definition, versioned with the bundle, and settable per run or via the API
- D. Hard-code the run date in the notebook so every run uses the same value

**Answer: C.** Widgets are an interactive-notebook mechanism; production jobs should take job or task parameters, which are part of the job definition, can be version-controlled with a bundle, and can be overridden per run or through the API. Hard-coding removes flexibility, and widgets are not a reliable contract for scheduled execution.

**Q36.** A job runs on serverless compute and needs the team's internal transformation package at exactly version 2.4.1, so that reruns next month produce identical results even if version 2.5.0 is released. How should the package be provided?

- A. Copy the package source into the notebook, because serverless compute cannot install libraries
- B. Install it with `%pip` in the first notebook cell and rely on the session each run
- C. Attach the wheel to a cluster, since serverless compute reuses the same cluster libraries
- D. Declare the pinned wheel (version 2.4.1) in the job's environment specification, so serverless compute installs that exact version on every run

**Answer: D.** Serverless compute installs libraries from the job's declared environment, not from a cluster-attached library, so the wheel and its exact version must be pinned in the environment spec for reproducibility. A `%pip` install is session-scoped and not a versioned contract, and copying source into notebooks defeats reuse and versioning.

**Q37.** A Structured Streaming job reading from Kafka has been running for months. During a workspace cleanup, its checkpoint location is deleted, and the job is restarted. What happens on restart?

- A. The job starts over from the earliest available data (or the configured starting position) and reprocesses records, risking duplicates unless the sink is idempotent
- B. The job fails permanently and the stream must be recreated from scratch
- C. The job skips all data written while it was down and continues from the latest offset
- D. The job resumes exactly where it left off, because offsets are stored in Kafka

**Answer: A.** The checkpoint is what records processed offsets and streaming state; losing it means the query has no memory of its progress and restarts from the beginning or the configured starting offset. Offsets are not recovered from Kafka alone, and reprocessing can duplicate output unless the sink handles it idempotently.

---

## Domain 2 — Cost & Performance Optimization (15%) — Q38–Q41

**Q38.** A Delta table receives frequent `DELETE` and `MERGE` operations that remove individual rows, and each delete rewrites whole files, making the operation slow. A downstream team also wants to read only the rows that changed since yesterday. Which feature serves which need?

- A. Run VACUUM daily; both needs are solved by compaction
- B. Disable CDF, because it prevents deletion vectors from working
- C. Enable Change Data Feed (CDF) to speed up the deletes; use deletion vectors for the downstream incremental read
- D. Enable deletion vectors so deletes mark rows without rewriting files; enable CDF so downstream readers can consume row-level changes

**Answer: D.** Deletion vectors record deleted rows as bitmaps so a delete avoids rewriting data files, while CDF logs row-level changes that downstream jobs can read incrementally. The two features solve different problems — write efficiency versus change consumption — and confusing them leads to enabling the wrong one.

**Q39.** A dashboard query aggregates a large fact table with complex expressions and runs once per hour, while a second dashboard re-runs the exact same small lookup query hundreds of times a day. The team enables Photon expecting both to speed up dramatically. What should they expect?

- A. Photon accelerates the compute-heavy aggregation through vectorized native execution; the repeated identical lookup is better served by caching, and neither helps if the query profile shows shuffle spill
- B. Caching is the only optimization that matters for both queries
- C. Photon and caching are mutually exclusive and cannot be used together
- D. Photon will make the repeated lookup much faster, but not the heavy aggregation

**Answer: A.** Photon speeds up CPU-intensive query execution, while caching (result or Delta cache) avoids re-executing identical repeated queries. Applying Photon to a repeated lookup wastes the optimization, and if the query profile shows shuffle spill to disk, the fix is reducing shuffled data rather than either feature.

**Q40.** An engineer runs `OPTIMIZE` with `ZORDER BY country` on a large events table, but queries filtering by country barely improve, and the command compacts the entire table even though only the last 7 days of data changed. What is wrong?

- A. Z-ordering only helps on low-cardinality columns, so country should have been partitioned instead
- B. Z-ordering benefits columns that are frequently filtered and have many distinct values; a 5-value column gives the skip logic almost nothing to prune with, and `OPTIMIZE ... WHERE` should have narrowed compaction to recent partitions
- C. OPTIMIZE cannot be combined with ZORDER at all
- D. The table should have been VACUUMed first to make Z-ordering effective

**Answer: B.** Z-order improves data skipping when the ordered column has high cardinality and appears in filters; a column with only a handful of values creates too few ranges to prune. Separately, `OPTIMIZE ... WHERE` with a predicate restricts compaction to matching files, avoiding a full-table rewrite when only recent data changed.

**Q41.** A team manages an external Delta table (data stored outside Unity Catalog managed storage) and proposes two changes: enable liquid clustering with `CLUSTER BY AUTO` so clustering adapts automatically, and run VACUUM with a 2-day retention to reclaim space aggressively. Why is this plan unsafe?

- A. CLUSTER BY AUTO works on external tables but VACUUM requires a 30-day retention
- B. The plan is safe; the 7-day default is only a recommendation for managed tables
- C. Liquid clustering and predictive optimization require Unity Catalog managed tables, so an external table is not eligible; and retention below the 7-day default risks deleting files still needed by long-running readers or time travel
- D. External tables cannot be VACUUMed at all, and liquid clustering is always enabled by default

**Answer: C.** Automatic clustering and predictive optimization are features of eligible Unity Catalog managed tables, so they do not apply to an external table. VACUUM's default retention is 7 days precisely to protect concurrent readers and time travel, and going below it can break in-flight queries that still reference older files.

---

## Domain 3 — Data Ingestion & Acquisition (12%) — Q42–Q44

**Q42.** A Structured Streaming job consumes a Kafka topic. After a restart, the team notices some records processed twice and others skipped, and they suspect offset handling. What is the correct offset behaviour?

- A. Set the starting position to "latest" on every restart so no record is ever reprocessed
- B. Disable the checkpoint, since Kafka already stores consumer offsets durably
- C. Manually commit offsets to Kafka after each batch and delete the checkpoint to keep them in sync
- D. Let Structured Streaming track offsets in its checkpoint location and rely on the checkpoint plus an idempotent Delta sink for exactly-once processing; do not manage offsets by hand

**Answer: D.** Structured Streaming records Kafka offsets in its checkpoint, which is the source of truth for resume position; manual offset commits can diverge from the checkpoint and cause duplicates or gaps. Exactly-once semantics come from the checkpoint combined with a sink that tolerates replays, not from hand-managed offsets.

**Q43.** A team receives JSON events in two ways: files landing continuously in cloud storage, and a Kinesis stream. New fields start appearing in the JSON, and the team wants the new fields captured rather than silently dropped or failing the load. Which approach fits?

- A. Use Auto Loader (`cloudFiles`) for the landing files and the Kinesis Structured Streaming source for the stream, with a rescued data column capturing unexpected fields for schema evolution
- B. Use the Kinesis source for the files and Auto Loader for the stream
- C. Disable schema inference entirely and hard-code the original schema
- D. Use Auto Loader for both the files and the Kinesis stream, and let new fields fail the job

**Answer: A.** Auto Loader is a file-discovery mechanism for cloud storage, while Kinesis needs its own streaming source; the two are not interchangeable. A rescued data column (for example `_rescued_data`) captures fields that do not match the known schema, so evolution is visible and recoverable instead of failing the load or dropping data.

**Q44.** A company must ingest incremental changes from its operational PostgreSQL database without nightly full snapshots, then share the curated gold table with an external partner who should get governed read access without receiving a copy of the data. Which pairing fits?

- A. Lakeflow Connect for the sharing step and Delta Sharing for the CDC ingestion
- B. Full snapshot loads each night, then email the partner a CSV export
- C. Lakeflow Connect for incremental CDC ingestion from PostgreSQL, and Delta Sharing to grant the partner (as a recipient) governed access to the shared table
- D. Auto Loader on the PostgreSQL database, then copy the gold table into the partner's workspace

**Answer: C.** Lakeflow Connect performs incremental CDC ingestion from operational databases, avoiding full snapshots, and Delta Sharing lets a named recipient query the shared table under Unity Catalog governance without a data copy. Swapping the two tools assigns each to a job it cannot do, and a CSV export loses governance and freshness.

---

## Domain 4 — Data Manipulation (12%) — Q45–Q47

**Q45.** An analyst writes a running total ordered by `event_time` using `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, but the totals jump unexpectedly on rows that share the same timestamp, and rows with a null `event_time` appear first in the results. What explains both?

- A. `ROWS` frames include all peer rows; nulls sort last in ascending order by default
- B. The window needs a `PARTITION BY` on `event_time` to fix the ties
- C. Running totals cannot be computed over timestamps at all
- D. `RANGE` frames include all peer rows with the same ordering value, so tied timestamps are totalled together; and in Spark SQL, nulls sort first in ascending order by default

**Answer: D.** A `RANGE` frame is value-based, so every row sharing the current timestamp is treated as a peer and included at once, which makes totals jump on ties; a `ROWS` frame would advance one physical row at a time. Separately, Spark SQL's default null ordering puts nulls first for ascending sorts, so null timestamps surface at the top unless explicitly handled.

**Q46.** A report needs two things for each customer: the amount of their next order after each order, and a quartile bucket (1–4) ranking customers by total spend. Which pair of window functions fits?

- A. `NTILE(4)` for the next order and `LEAD` for the quartile
- B. `LAG` for the next order and `RANK` for the quartile
- C. `LEAD` for the next order's amount and `NTILE(4)` to split customers into four roughly equal quartile buckets
- D. `LEAD` for the next order and `DENSE_RANK` for the quartile

**Answer: C.** `LEAD` returns a value from the following row in the window, which is the next order's amount, while `NTILE(4)` divides ordered rows into four buckets as evenly as possible. `LAG` looks backward, not forward, and ranking functions assign positions rather than bucketing rows into quartiles.

**Q47.** A streaming table ingests semi-structured events stored as VARIANT. The team must extract a nested `user.email` field, generate a short text summary of each event with a model endpoint, and quarantine rows whose event type is missing. Which combination fits?

- A. Use `ai_query` to extract the field and a batch table instead, since streaming tables do not support expectations
- B. `variant_get` to extract the typed field, `ai_generate_text` (or `ai_query` against a serving endpoint) for the summary, and an expectation with a drop action on the streaming table to quarantine bad rows
- C. Cast the whole VARIANT to a string and parse it with regular expressions; use a Python UDF for the summary; skip expectations because streaming tables cannot have them
- D. `variant_get` for the summary and `ai_generate_text` for the field extraction

**Answer: B.** `variant_get` extracts a typed value from a VARIANT column by path, the AI functions call a model serving endpoint to generate text, and expectations can be declared on streaming tables with a drop action to keep bad rows out of the output. Parsing VARIANT as a string loses its structure, and streaming tables do support expectations.

---

## Domain 5 — Monitoring and Alerting (10%) — Q48–Q50

**Q48.** Finance asks which team is driving the Databricks bill. Each team's jobs and clusters are tagged with a `cost_center` custom tag, but the billing export shows only total spend. How should the engineer attribute cost?

- A. Split the total bill evenly across teams
- B. Query `system.billing.usage` and group by the custom tag recorded on the usage records, which carries the `cost_center` through to billing
- C. Estimate each team's share from cluster CPU counters
- D. Read the workspace audit log, which stores list prices per team

**Answer: B.** `system.billing.usage` records usage with the custom tags attached to the compute that generated it, so grouping by the `cost_center` tag attributes spend to each team. CPU counters measure utilization, not price; the audit log records access, not billing; and an even split ignores actual consumption.

**Q49.** A Lakeflow pipeline feeds a morning dashboard, and the team wants two things: an alert the moment a pipeline update fails or expectation violations spike, and a script that lists recent job runs to correlate failures with deployments. Which pair fits?

- A. A dashboard refresh for the alert, and the pipeline event log for the script
- B. Email notifications on the cluster for both needs
- C. The Jobs API for the alert and a Lakehouse alert for listing runs
- D. A Lakehouse alert on pipeline health/metrics for the notification, and the Jobs API list-runs operation for the programmatic run history

**Answer: D.** A Lakehouse alert watches pipeline metrics or events and notifies when a failure or quality threshold is crossed, while the Jobs API list-runs call returns run history programmatically for correlation with deployments. A dashboard refresh is not an alert, and the two tools serve opposite directions — one pushes notifications, the other is queried.

**Q50.** Operators suspect one specific SQL warehouse is running slow queries, but the query history page shows statements from every warehouse in the workspace. How should they isolate the problem warehouse?

- A. Filter query history (or `system.query.history`) by that warehouse's ID, then sort by duration to find its slowest statements
- B. Check the billing table, which lists slow queries per warehouse
- C. Filter by the user who owns the warehouse, since warehouse ownership determines query speed
- D. Restart all warehouses and see which one recovers

**Answer: A.** Query history records carry the warehouse each statement ran on, so filtering by warehouse ID isolates that warehouse's statements before ranking them by duration. Billing records cost, not statement performance, and restarting everything destroys the evidence instead of isolating it.

---

## Domain 6 — Debugging and Deploying (10%) — Q51–Q53

**Q51.** One stage of a job runs far slower than the others. In the Spark UI, most tasks in the stage finish in seconds, but a single task takes twenty minutes. The driver log shows no errors. Where is the problem, and where should the engineer look next?

- A. The job's email notifications are misconfigured, which slows the stage
- B. The driver is out of memory; increase driver memory and re-run
- C. The stage suffers from data skew — one task holds far more data than the rest — so inspect the executor logs for that task's worker and the stage's task-duration distribution before tuning
- D. The cluster needs more nodes; skew is always caused by too few workers

**Answer: C.** A single long-running task among many fast ones is the signature of skew, not a driver problem, and the driver log is silent because the work happens on executors. The Spark UI's per-task durations confirm the imbalance, and the executor logs on the affected worker show what that task was doing.

**Q52.** A team deploys a Databricks Asset Bundle that has `dev` and `prod` targets. A release must go to `prod`, but the default target in the bundle is `dev`. Meanwhile, the Git folder backing the bundle shows a merge conflict after two engineers edited the same workflow file. What should they do?

- A. Deploy with the default target and rename `dev` to `prod` in the workspace
- B. Deploy with the target overridden to `prod` (for example, `databricks bundle deploy -t prod`), and resolve the merge conflict in the Git folder before deploying, since a conflicted file cannot be deployed cleanly
- C. Deploy to `dev` and manually copy the resources to `prod` afterwards
- D. Delete the Git folder and redeploy, which clears the conflict automatically

**Answer: B.** The bundle deploy command accepts a target override, so a release can go to `prod` without changing the bundle's default. A merge conflict must be resolved in version control first, because deploying from a conflicted state risks shipping a partially merged workflow definition.

**Q53.** A job fails after a library upgrade introduced a dependency conflict: two packages require incompatible versions of the same transitive dependency. After pinning compatible versions, the team wants to re-run without redoing the tasks that already succeeded. What is the correct sequence?

- A. Delete the job and recreate it, then run everything from the start
- B. Re-run the whole job immediately; the conflict will resolve itself on retry
- C. Pin the versions but re-run every task, since repair runs are not supported for dependency failures
- D. Resolve the conflict by pinning compatible versions in the job environment, then use the job's repair-run capability to re-run only the failed tasks

**Answer: D.** Dependency conflicts are fixed by pinning a compatible set of versions in the environment, not by retrying the same broken set. A repair run then re-executes only the failed tasks, preserving the work of the tasks that already succeeded instead of paying to redo them.

---

## Domain 7 — Ensuring Data Security and Compliance (8%) — Q54–Q56

**Q54.** Analysts in each sales region must see only their own region's rows, and nobody outside HR may see actual salary values — though they may see that a salary column exists. A new column is later added to the table and tagged PII. Which mechanisms fit?

- A. A table comment warning analysts not to look at other regions or salaries
- B. A row filter to restrict rows by region and a column mask to redact salary values; because the masking policy is tag-based (ABAC), it applies automatically to the new PII-tagged column
- C. A column mask to restrict rows by region and a row filter to redact salary values
- D. A separate table copy per region, with salary deleted from every copy

**Answer: B.** Row filters control which rows a user can see, while column masks redact values within a column, so the two solve different problems and are used together here. With attribute-based access control, a policy bound to a governed tag applies automatically to any new column carrying that tag, so the new PII column is protected without a manual policy update.

**Q55.** The Unity Catalog owner of a production schema leaves the company. Their successor needs full control of the schema, including the ability to grant access to others. What is the correct action?

- A. Transfer ownership of the schema to the successor (or a group) in Unity Catalog, since ownership carries full control including granting privileges
- B. Grant the successor SELECT on every table and leave ownership with the departed account
- C. Recreate the schema under a new name owned by the successor
- D. Share the departed owner's personal access token with the successor

**Answer: A.** Ownership in Unity Catalog is transferable and carries full control over the securable, including the right to grant privileges on it. SELECT grants alone do not confer grant rights, sharing a token ties access to a departed identity, and recreating the schema would break every downstream reference.

**Q56.** A customer exercises the right to erasure. The engineer deletes the customer's rows from the silver table, but the customer's data also exists in the raw bronze table and in a gold aggregate, and their email address appears in a job's driver logs. What remains to be done?

- A. Filter the customer out of the gold dashboard and rename their ID in bronze
- B. Revoke the customer's workspace login, which erases their data everywhere
- C. Nothing — deleting from silver is sufficient, since gold and bronze are derived views
- D. Delete the customer's data from bronze and silver and rebuild or correct the affected gold aggregates, and remove or redact the PII from logs, since erasure must cover every copy and every layer that holds the data

**Answer: D.** Erasure must remove the data from storage at every layer — bronze raw data, silver, and gold aggregates — because filtering a view or renaming an ID leaves the underlying rows intact. PII that leaked into logs must also be redacted or the logs purged, since logs are another copy of the data.

---

## Domain 8 — Data Governance (5%) — Q57–Q58

**Q57.** A team grants SELECT on a schema to an analyst group, expecting it to cover tables created in that schema next month. Separately, a manager asks whether granting SELECT at the catalog level would be equivalent. Which statement is correct?

- A. A schema-level grant covers existing tables only; future tables need individual grants, and a catalog grant is identical in scope
- B. Privileges granted on a schema are inherited by the objects within it, including tables created later, while a catalog-level grant is broader and would expose every schema in the catalog
- C. Grants never inherit in Unity Catalog; every new table needs its own grant
- D. A catalog-level grant is narrower than a schema-level grant

**Answer: B.** Unity Catalog privileges inherit down the object hierarchy, so a grant on a schema applies to current and future tables in that schema. A catalog-level grant sits higher in the hierarchy and therefore covers all schemas and tables beneath it, which is a much broader scope than the team intends.

**Q58.** After an `ALTER TABLE ... ADD COLUMN` adds a `loyalty_tier` column, analysts keep misinterpreting it as a discount percentage. The column was added without any documentation. What should the engineer do?

- A. Add or update the column comment (and table comment if needed) to document what `loyalty_tier` means, since comments are the catalog's record of business semantics and must be maintained after schema changes
- B. Grant SELECT to fewer users so fewer people can misread it
- C. Attach a governed tag, which automatically writes the explanation
- D. Rename the table so the column name is self-explanatory

**Answer: A.** Comments document the intended meaning of tables and columns in the catalog, and they must be updated when the schema changes or the documentation goes stale. A tag classifies a column for policy, it does not explain it, and restricting access does not fix a misunderstanding.

---

## Domain 9 — Data Modeling (5%) — Q59–Q60

**Q59.** A team needs two things: a single governed definition of "monthly active users" that every dashboard reuses, and a precomputed daily revenue aggregate that dashboards query for speed. The orders fact table holds one row per order line item. Which pairing fits, and what is the fact's grain?

- A. A metric view for both, since metric views store precomputed results
- B. A materialized view for both, since materialized views define governed metrics
- C. A materialized view for the metric definition and a metric view for the precomputed aggregate; the grain is one row per order
- D. A metric view to define the reusable metric centrally, and a materialized view to precompute and store the daily aggregate; the fact grain is one row per order line item

**Answer: D.** A metric view defines governed measures and dimensions centrally without precomputing results, while a materialized view stores a precomputed query result for fast reads. The fact's grain — one row per order line item, not per order — determines what can be summed without double-counting.

**Q60.** The customer dimension must preserve history: when a customer changes region, analysts need to report using both the old and the new region. The same customer key must also join consistently to both the sales and support fact tables. Which design fits?

- A. Overwrite the region in place (SCD Type 1) and use a different customer key in each fact table
- B. Model the customer as a slowly changing dimension Type 2, adding a new row with effective dates and a current flag for each change, and share a conformed customer key across the sales and support facts
- C. Append every change to the bronze table with no dimension at all, and join facts on customer name
- D. Use SCD Type 2 but generate a fresh surrogate key per fact table so each fact has its own customer identity

**Answer: B.** SCD Type 2 preserves history by inserting a new dimension row per change with effective start and end dates and a current flag, so past facts keep the old region. A conformed dimension shares the same key and definitions across subject areas, so sales and support facts join to one consistent customer identity.
