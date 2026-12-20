# Mock Exam — 60 Questions, Timed (120 Minutes)

**This is a full timed mock of the Databricks Certified Data Engineer Professional exam, built from the 60 original questions in `practice-questions.md`, reordered into exam-mixed order. All questions are original — NOT real exam questions, NOT copied from ExamTopics, Udemy, or any dump.**

## How to take it

- **120 minutes, one sitting, no notes, no docs, no AI.** Set a timer. ~2 minutes per question.
- Do all 60 in order. Flag questions you are unsure about and move on — come back only if time remains.
- Do **not** look at the answer key until you have finished all 60.
- Score yourself with the key at the end, then fill in the domain tracker. Review every miss (and every guess) in `practice-questions.md`, where each question has a full explanation.
- Databricks does not publish a passing score. Treat **75% (45/60)** as ready, **65–74% (39–44)** as close — drill your two weakest domains, **below 65%** as not ready — re-do Days 9–10 of the 14-day plan.

## Scoring guide

| Score | Verdict | Next step |
|---|---|---|
| 51–60 (85–100%) | Exam-ready | Light review only (Day 13), then exam day |
| 45–50 (75–84%) | Ready, with a weak spot | Drill your weakest domain for one day, then a fresh mock |
| 39–44 (65–74%) | Close | Two days on your two weakest domains (Days 9–10), re-test |
| 30–38 (50–64%) | Gaps | Re-read `domain-notes.md` for your weakest domains, do the labs in `labs.md` |
| Below 30 (<50%) | Not ready | Restart Week 1 of the 14-day plan — do not book yet |

**Domain tracker — fill this in after scoring (target % in brackets):**

| Domain | Correct / Total | % | Target |
|---|---|---|---|
| Developing Code | / 14 | | 75%+ |
| Cost & Performance | / 9 | | 75%+ |
| Data Ingestion | / 7 | | 70%+ |
| Data Manipulation | / 7 | | 70%+ |
| Monitoring | / 6 | | 70%+ |
| Debugging/Deploying | / 6 | | 70%+ |
| Security | / 5 | | 70%+ |
| Governance | / 3 | | 67%+ |
| Modeling | / 3 | | 67%+ |
| **Total** | **/ 60** | | **75%+** |

---

## The 60 questions

**M1. [Original Q1 — Developing Code (23%)]** A team runs a nightly job that reads new files from cloud storage. Files arrive continuously with no reliable manifest, and re-reading the whole folder each night is getting slower. Which approach should they use?

- A. List the folder in Python each run and read every file
- B. Use Auto Loader (`cloudFiles`) or Lakeflow `read_files` with stored progress
- C. Copy all files into a Delta table once a week
- D. Use a streaming table with a fixed 24-hour trigger and no checkpoint

**M2. [Original Q2 — Developing Code (23%)]** A Lakeflow Declarative Pipeline has a silver table with an expectation that quarantines bad rows. A pipeline run fails an expectation, but the Spark stages otherwise complete. Where should the engineer look first to find the violated rule?

- A. The driver stdout log only
- B. The pipeline event log — quality / error records for the expectation
- C. The Jobs list, without any execution records
- D. The table comment on the silver table

**M3. [Original Q8 — Cost & Performance (15%)]** A Unity Catalog managed Delta table needs clustering keys to adjust automatically as filters change; manually chosen permanent keys are disallowed. Which choice fits?

- A. Partition permanently by one high-cardinality identifier
- B. Use a ZORDER clause together with active liquid clustering
- C. Use `CLUSTER BY AUTO` on the eligible managed table with predictive optimization
- D. Partition by date and add ZORDER on every column

**M4. [Original Q13 — Data Ingestion (12%)]** A partner supplies CSV invoices with embedded commas and quotation marks. Which reader behaviour must be configured?

- A. Read the objects as plain text records and split on commas in code
- B. Use the CSV parser with the appropriate quote and escape rules
- C. Read the table using Delta Lake format
- D. Ingest as JSON with schema inference

**M5. [Original Q17 — Data Manipulation (12%)]** A report must compare each shipment's delay with the immediately preceding shipment for the same route. Which function fits?

- A. `sum` over a customer-partitioned window
- B. `lag` in a route-partitioned, timestamp-ordered window
- C. `dense_rank` for the ordering
- D. A self-join on shipment ID

**M6. [Original Q21 — Monitoring (10%)]** Security is investigating who accessed a protected table last week. Which system data is relevant?

- A. Cluster CPU counters
- B. Query Unity Catalog audit events in `system.access.audit`
- C. Table comment strings
- D. Billing list-price records

**M7. [Original Q24 — Debugging/Deploying (10%)]** Workers fail while one high-cardinality aggregation holds too much state per task. What should the engineer inspect first?

- A. Increase only the driver's memory
- B. Inspect executor logs and partition / aggregation memory pressure before tuning
- C. Remove job email notifications
- D. Check whether worker CPUs reached 100%

**M8. [Original Q27 — Security (8%)]** A team must enforce that only analysts with a specific governed tag can see a PII column, and the policy must apply automatically to new columns with that tag. Which mechanism fits?

- A. Add a table comment saying "PII — do not share"
- B. Use attribute-based access control (ABAC) with governed tags, plus column masking where needed
- C. Create a separate copy of the table for each analyst
- D. Filter PII in every dashboard query manually

**M9. [Original Q29 — Governance (5%)]** A table's purpose is unclear and analysts repeatedly misuse a timestamp column. What addition most directly explains its intended meaning?

- A. Attach a standardized governed tag to the table
- B. Add a descriptive table and column comment
- C. Grant SELECT to more users
- D. Rename the table with a longer name

**M10. [Original Q30 — Modeling (5%)]** Finance and marketing need identical definitions for "region" across several fact datasets. Account balances may be summed across accounts but must not be summed across daily snapshots. Which implementation satisfies both?

- A. Give every fact table a separate conflicting region lookup; sum every daily balance across the month
- B. Use a shared conformed region dimension with governed keys/definitions; model balance as a semi-additive measure with end-of-period aggregation
- C. Replace region with the current user's location; sum daily balances
- D. Use a conformed dimension but sum balances across time as total monthly assets

**M11. [Original Q3 — Developing Code (23%)]** Customer updates must replace prior attribute values without retaining historical versions. Which CDC design fits?

- A. AUTO CDC with SCD Type 2
- B. AUTO CDC keyed by customer ID with SCD Type 1
- C. Full overwrite of the dimension every hour
- D. Append-only Bronze with no CDC

**M12. [Original Q4 — Developing Code (23%)]** A notebook imports a team's reusable transformation package on Jobs compute, but the package only exists on a developer's laptop. What is the right fix?

- A. Paste the package source into each notebook cell
- B. Build and attach a versioned Python wheel to the job environment
- C. Install the package on the developer's laptop again
- D. Run the job on the developer's personal all-purpose cluster

**M13. [Original Q9 — Cost & Performance (15%)]** Incremental writes have produced many tiny Delta files and scans spend time opening them. A popular identifier also causes one shuffle partition to dominate a join. Which pair fixes both?

- A. Run VACUUM alone; increase the result row limit
- B. Run eligible OPTIMIZE compaction (or rely on automatic compaction); enable/tune AQE skew-join handling
- C. Run VACUUM alone; force a broadcast join of the large fact table
- D. Delete the table and reload it daily

**M14. [Original Q14 — Data Ingestion (12%)]** Analysts need governed read access to a supported external database without copying all its tables. Which approach fits?

- A. Replicate every table as CSV before any query
- B. Create a Unity Catalog connection and foreign catalog with scoped source credentials (Lakehouse Federation)
- C. Give analysts the database password directly
- D. Copy the database nightly into Delta

**M15. [Original Q18 — Data Manipulation (12%)]** A ranking report should assign tied sellers the same position and leave a gap before the next rank. Which function has that rule?

- A. `dense_rank`
- B. `row_number`
- C. `rank`
- D. `ntile(4)`

**M16. [Original Q22 — Monitoring (10%)]** A warehouse team must find slow or failing SQL statements over the past week. A dashboard query is also slow and operators suspect many files are scanned despite selective filters. Which pair is defensible?

- A. Inspect query history / system query records; inspect the query profile for scan, pruning and data-skipping metrics
- B. Examine a jobs list only; read the final result table
- C. Use table comments as the performance log
- D. Restart the warehouse and re-run

**M17. [Original Q25 — Debugging/Deploying (10%)]** A release pipeline must catch invalid bundle resource schemas before updating a workspace. Which step fits the preflight stage?

- A. Run `databricks bundle run` before validating
- B. Run `databricks bundle validate` for the selected target
- C. Deploy directly and fix errors in production
- D. Copy notebook cells into the production job

**M18. [Original Q28 — Security (8%)]** A customer exercises the right to erasure. Which approach actually removes their data?

- A. Filter the customer out in a view
- B. Run a Delta `DELETE` (or equivalent erasure) against the underlying table(s), including any copies / snapshots in scope
- C. Rename the customer's ID in the dashboard
- D. Revoke the customer's login

**M19. [Original Q57 — Governance (5%)]** A team grants SELECT on a schema to an analyst group, expecting it to cover tables created in that schema next month. Separately, a manager asks whether granting SELECT at the catalog level would be equivalent. Which statement is correct?

- A. A schema-level grant covers existing tables only; future tables need individual grants, and a catalog grant is identical in scope
- B. Privileges granted on a schema are inherited by the objects within it, including tables created later, while a catalog-level grant is broader and would expose every schema in the catalog
- C. Grants never inherit in Unity Catalog; every new table needs its own grant
- D. A catalog-level grant is narrower than a schema-level grant

**M20. [Original Q59 — Modeling (5%)]** A team needs two things: a single governed definition of "monthly active users" that every dashboard reuses, and a precomputed daily revenue aggregate that dashboards query for speed. The orders fact table holds one row per order line item. Which pairing fits, and what is the fact's grain?

- A. A metric view for both, since metric views store precomputed results
- B. A materialized view for both, since materialized views define governed metrics
- C. A materialized view for the metric definition and a metric view for the precomputed aggregate; the grain is one row per order
- D. A metric view to define the reusable metric centrally, and a materialized view to precompute and store the daily aggregate; the fact grain is one row per order line item

**M21. [Original Q5 — Developing Code (23%)]** A transformation should be composed and unit-tested without writing to production tables. Which design fits?

- A. Couple all logic to a hard-coded `saveAsTable` call
- B. Implement a pure DataFrame-to-DataFrame function and invoke it with `DataFrame.transform`
- C. Test only by running the full production job
- D. Write to a temporary production table and delete it after

**M22. [Original Q6 — Developing Code (23%)]** A scheduled ETL must not depend on analysts keeping a shared interactive cluster running. What should be implemented?

- A. Attach the job to a developer's personal all-purpose cluster indefinitely
- B. Run the ETL task on dedicated Jobs compute with an appropriate workload lifecycle
- C. Replace the job with a pinned dashboard refresh
- D. Pin the interactive cluster so it never terminates

**M23. [Original Q10 — Cost & Performance (15%)]** A query shows huge shuffle bytes despite joining a tiny lookup dimension. What should the engineer check first?

- A. Count the colours on the dashboard chart
- B. Inspect the physical join strategy / query profile and evaluate a broadcast join or better statistics
- C. Add more worker nodes and re-run
- D. Cache the large fact table

**M24. [Original Q15 — Data Ingestion (12%)]** An imaging feed includes raw binary objects and requires bytes plus file metadata. How should it be ingested?

- A. Read the images as delimited CSV rows
- B. Read input with Spark's `binaryFile` source (or a supported binary-file ingestion format)
- C. Read as JSON records
- D. Load the file paths only, without the bytes

**M25. [Original Q19 — Data Manipulation (12%)]** A small fraction of source JSON strings is malformed and must be quarantined rather than abort the load. Which parsing approach fits?

- A. `parse_json` and assume invalid documents are silently ignored
- B. `try_parse_json` and route NULL parse results to a reject path
- C. Cast the string to VARIANT with no error handling
- D. Drop the whole batch if any row is malformed

**M26. [Original Q23 — Monitoring (10%)]** A Lakeflow pipeline fails an expectation. Which statement best describes how to distinguish that from a Spark execution failure?

- A. Check whether worker CPUs reached 100%
- B. Inspect the pipeline event log — quality/error records identify the violated rule; Spark stages completing normally points to a data-quality rejection, not a physical failure
- C. Increase driver memory and re-run
- D. Delete the pipeline and recreate it

**M27. [Original Q26 — Debugging/Deploying (10%)]** A deployment has different development and production users, but both need consistent access to a declared Lakeflow job. Which identity design is appropriate?

- A. Use each developer's personal token for deployment
- B. Execute deployment through a dedicated CI service principal
- C. Share one developer's password
- D. Deploy manually from a personal laptop each time

**M28. [Original Q54 — Security (8%)]** Analysts in each sales region must see only their own region's rows, and nobody outside HR may see actual salary values — though they may see that a salary column exists. A new column is later added to the table and tagged PII. Which mechanisms fit?

- A. A table comment warning analysts not to look at other regions or salaries
- B. A row filter to restrict rows by region and a column mask to redact salary values; because the masking policy is tag-based (ABAC), it applies automatically to the new PII-tagged column
- C. A column mask to restrict rows by region and a row filter to redact salary values
- D. A separate table copy per region, with salary deleted from every copy

**M29. [Original Q58 — Governance (5%)]** After an `ALTER TABLE ... ADD COLUMN` adds a `loyalty_tier` column, analysts keep misinterpreting it as a discount percentage. The column was added without any documentation. What should the engineer do?

- A. Add or update the column comment (and table comment if needed) to document what `loyalty_tier` means, since comments are the catalog's record of business semantics and must be maintained after schema changes
- B. Grant SELECT to fewer users so fewer people can misread it
- C. Attach a governed tag, which automatically writes the explanation
- D. Rename the table so the column name is self-explanatory

**M30. [Original Q60 — Modeling (5%)]** The customer dimension must preserve history: when a customer changes region, analysts need to report using both the old and the new region. The same customer key must also join consistently to both the sales and support fact tables. Which design fits?

- A. Overwrite the region in place (SCD Type 1) and use a different customer key in each fact table
- B. Model the customer as a slowly changing dimension Type 2, adding a new row with effective dates and a current flag for each change, and share a conformed customer key across the sales and support facts
- C. Append every change to the bronze table with no dimension at all, and join facts on customer name
- D. Use SCD Type 2 but generate a fresh surrogate key per fact table so each fact has its own customer identity

**M31. [Original Q7 — Developing Code (23%)]** A streaming aggregation must eventually evict state for late windows. Which setting is required?

- A. Keep unlimited aggregation state with no watermark
- B. Set an event-time watermark with a justified lateness threshold
- C. Use append mode with no watermark
- D. Increase driver memory

**M32. [Original Q31 — Developing Code (23%)]** A team receives click events continuously in cloud storage and must process each new event once, with low latency, into a silver table. A second team needs a precomputed daily revenue aggregate that refreshes once each morning. Which pairing is correct?

- A. Streaming table for both, with the aggregate refreshed by a manual notebook run
- B. Materialized view for both, with a 5-second refresh trigger on each
- C. Streaming table for the click events; materialized view for the daily aggregate
- D. Materialized view for the click events; streaming table for the daily aggregate

**M33. [Original Q11 — Cost & Performance (15%)]** A managed table does not yet have predictive optimization enabled, and engineers waste time scheduling statistics, cleanup and compaction manually. What should they do?

- A. Disable background maintenance and hand-run the same script hourly
- B. Enable / use supported predictive optimization for eligible Unity Catalog managed tables
- C. Convert the table to an unmanaged CSV directory
- D. Schedule VACUUM every hour

**M34. [Original Q16 — Data Ingestion (12%)]** A cleanup job removes old Delta log and data files, and auditors later cannot time-travel to required dates. Which setting should have been coordinated?

- A. The cluster's auto-termination timeout
- B. VACUUM retention, aligned with required history and recovery windows
- C. The dashboard refresh interval
- D. The notebook's widget defaults

**M35. [Original Q20 — Data Manipulation (12%)]** A dashboard must see revised window totals after each trigger, even while windows remain open. Which output mode serves it?

- A. Append mode
- B. Complete mode
- C. Update mode
- D. Ignore mode

**M36. [Original Q48 — Monitoring (10%)]** Finance asks which team is driving the Databricks bill. Each team's jobs and clusters are tagged with a `cost_center` custom tag, but the billing export shows only total spend. How should the engineer attribute cost?

- A. Split the total bill evenly across teams
- B. Query `system.billing.usage` and group by the custom tag recorded on the usage records, which carries the `cost_center` through to billing
- C. Estimate each team's share from cluster CPU counters
- D. Read the workspace audit log, which stores list prices per team

**M37. [Original Q51 — Debugging/Deploying (10%)]** One stage of a job runs far slower than the others. In the Spark UI, most tasks in the stage finish in seconds, but a single task takes twenty minutes. The driver log shows no errors. Where is the problem, and where should the engineer look next?

- A. The job's email notifications are misconfigured, which slows the stage
- B. The driver is out of memory; increase driver memory and re-run
- C. The stage suffers from data skew — one task holds far more data than the rest — so inspect the executor logs for that task's worker and the stage's task-duration distribution before tuning
- D. The cluster needs more nodes; skew is always caused by too few workers

**M38. [Original Q55 — Security (8%)]** The Unity Catalog owner of a production schema leaves the company. Their successor needs full control of the schema, including the ability to grant access to others. What is the correct action?

- A. Transfer ownership of the schema to the successor (or a group) in Unity Catalog, since ownership carries full control including granting privileges
- B. Grant the successor SELECT on every table and leave ownership with the departed account
- C. Recreate the schema under a new name owned by the successor
- D. Share the departed owner's personal access token with the successor

**M39. [Original Q32 — Developing Code (23%)]** A Lakeflow Declarative Pipeline has an expectation on an orders table: order amounts must be positive. The team wants invalid rows removed from the output so downstream reports never see them, but the pipeline should keep running. Which expectation action fits, and how does it differ from failing?

- A. `expect_or_fail` — invalid rows are dropped and the run continues
- B. `expect_or_drop` — invalid rows are excluded from the output and the pipeline continues; `expect_or_fail` would stop the run on the first violation
- C. Plain `expect` — invalid rows are dropped and an alert is sent
- D. `expect_or_fail` — invalid rows are kept but flagged in a quarantine table

**M40. [Original Q33 — Developing Code (23%)]** A Lakeflow Job has three tasks: extract, transform, and load, plus a notify task that must run only if the load fails, and a cleanup task that must run no matter what happens. Which dependency configuration is correct?

- A. Run all four tasks in parallel with no dependencies so nothing blocks anything
- B. Set the notify task to run only on success and the cleanup task to run only on failure
- C. Chain all tasks with the default run condition and add a second copy of the notify task
- D. Set the notify task's run condition to run if at least one dependency failed, and the cleanup task's run condition to run when all dependencies are done regardless of outcome

**M41. [Original Q12 — Cost & Performance (15%)]** A large fact table joins a reliably small reference dimension on an equijoin key. Which join strategy is best?

- A. Force a sort-merge shuffle of both sides
- B. Use a broadcast join of the small dimension where memory allows
- C. Repartition both inputs by key before joining
- D. Use a cross join and filter afterwards

**M42. [Original Q42 — Data Ingestion (12%)]** A Structured Streaming job consumes a Kafka topic. After a restart, the team notices some records processed twice and others skipped, and they suspect offset handling. What is the correct offset behaviour?

- A. Set the starting position to "latest" on every restart so no record is ever reprocessed
- B. Disable the checkpoint, since Kafka already stores consumer offsets durably
- C. Manually commit offsets to Kafka after each batch and delete the checkpoint to keep them in sync
- D. Let Structured Streaming track offsets in its checkpoint location and rely on the checkpoint plus an idempotent Delta sink for exactly-once processing; do not manage offsets by hand

**M43. [Original Q45 — Data Manipulation (12%)]** An analyst writes a running total ordered by `event_time` using `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, but the totals jump unexpectedly on rows that share the same timestamp, and rows with a null `event_time` appear first in the results. What explains both?

- A. `ROWS` frames include all peer rows; nulls sort last in ascending order by default
- B. The window needs a `PARTITION BY` on `event_time` to fix the ties
- C. Running totals cannot be computed over timestamps at all
- D. `RANGE` frames include all peer rows with the same ordering value, so tied timestamps are totalled together; and in Spark SQL, nulls sort first in ascending order by default

**M44. [Original Q49 — Monitoring (10%)]** A Lakeflow pipeline feeds a morning dashboard, and the team wants two things: an alert the moment a pipeline update fails or expectation violations spike, and a script that lists recent job runs to correlate failures with deployments. Which pair fits?

- A. A dashboard refresh for the alert, and the pipeline event log for the script
- B. Email notifications on the cluster for both needs
- C. The Jobs API for the alert and a Lakehouse alert for listing runs
- D. A Lakehouse alert on pipeline health/metrics for the notification, and the Jobs API list-runs operation for the programmatic run history

**M45. [Original Q52 — Debugging/Deploying (10%)]** A team deploys a Databricks Asset Bundle that has `dev` and `prod` targets. A release must go to `prod`, but the default target in the bundle is `dev`. Meanwhile, the Git folder backing the bundle shows a merge conflict after two engineers edited the same workflow file. What should they do?

- A. Deploy with the default target and rename `dev` to `prod` in the workspace
- B. Deploy with the target overridden to `prod` (for example, `databricks bundle deploy -t prod`), and resolve the merge conflict in the Git folder before deploying, since a conflicted file cannot be deployed cleanly
- C. Deploy to `dev` and manually copy the resources to `prod` afterwards
- D. Delete the Git folder and redeploy, which clears the conflict automatically

**M46. [Original Q56 — Security (8%)]** A customer exercises the right to erasure. The engineer deletes the customer's rows from the silver table, but the customer's data also exists in the raw bronze table and in a gold aggregate, and their email address appears in a job's driver logs. What remains to be done?

- A. Filter the customer out of the gold dashboard and rename their ID in bronze
- B. Revoke the customer's workspace login, which erases their data everywhere
- C. Nothing — deleting from silver is sufficient, since gold and bronze are derived views
- D. Delete the customer's data from bronze and silver and rebuild or correct the affected gold aggregates, and remove or redact the PII from logs, since erasure must cover every copy and every layer that holds the data

**M47. [Original Q34 — Developing Code (23%)]** A team needs a vectorized Python function that applies a complex row-wise calculation over a large DataFrame, and they want to unit-test the transformation logic on a small in-memory fixture before deploying. Which combination is best?

- A. A pandas UDF (Arrow-based, vectorized) inside a pure DataFrame-to-DataFrame transform, tested with a small fixture that includes nulls and duplicate keys
- B. A SQL UDF for the complex Python logic, with no fixture testing
- C. A plain Python UDF, because it processes rows one at a time and is therefore fastest
- D. A plain Python UDF applied directly inside the production notebook, tested only by running the full job

**M48. [Original Q35 — Developing Code (23%)]** A notebook uses `dbutils.widgets` dropdowns so analysts can pick a run date interactively. The same notebook is now scheduled as a production job, and the team needs the run date versioned in source control and triggerable from the Jobs API. What should change?

- A. Move the widget definitions into a second notebook that the job calls first
- B. Keep the widgets; the API can set widget values at runtime
- C. Replace the interactive widgets with job/task parameters, which are declared in the job definition, versioned with the bundle, and settable per run or via the API
- D. Hard-code the run date in the notebook so every run uses the same value

**M49. [Original Q38 — Cost & Performance (15%)]** A Delta table receives frequent `DELETE` and `MERGE` operations that remove individual rows, and each delete rewrites whole files, making the operation slow. A downstream team also wants to read only the rows that changed since yesterday. Which feature serves which need?

- A. Run VACUUM daily; both needs are solved by compaction
- B. Disable CDF, because it prevents deletion vectors from working
- C. Enable Change Data Feed (CDF) to speed up the deletes; use deletion vectors for the downstream incremental read
- D. Enable deletion vectors so deletes mark rows without rewriting files; enable CDF so downstream readers can consume row-level changes

**M50. [Original Q43 — Data Ingestion (12%)]** A team receives JSON events in two ways: files landing continuously in cloud storage, and a Kinesis stream. New fields start appearing in the JSON, and the team wants the new fields captured rather than silently dropped or failing the load. Which approach fits?

- A. Use Auto Loader (`cloudFiles`) for the landing files and the Kinesis Structured Streaming source for the stream, with a rescued data column capturing unexpected fields for schema evolution
- B. Use the Kinesis source for the files and Auto Loader for the stream
- C. Disable schema inference entirely and hard-code the original schema
- D. Use Auto Loader for both the files and the Kinesis stream, and let new fields fail the job

**M51. [Original Q46 — Data Manipulation (12%)]** A report needs two things for each customer: the amount of their next order after each order, and a quartile bucket (1–4) ranking customers by total spend. Which pair of window functions fits?

- A. `NTILE(4)` for the next order and `LEAD` for the quartile
- B. `LAG` for the next order and `RANK` for the quartile
- C. `LEAD` for the next order's amount and `NTILE(4)` to split customers into four roughly equal quartile buckets
- D. `LEAD` for the next order and `DENSE_RANK` for the quartile

**M52. [Original Q50 — Monitoring (10%)]** Operators suspect one specific SQL warehouse is running slow queries, but the query history page shows statements from every warehouse in the workspace. How should they isolate the problem warehouse?

- A. Filter query history (or `system.query.history`) by that warehouse's ID, then sort by duration to find its slowest statements
- B. Check the billing table, which lists slow queries per warehouse
- C. Filter by the user who owns the warehouse, since warehouse ownership determines query speed
- D. Restart all warehouses and see which one recovers

**M53. [Original Q53 — Debugging/Deploying (10%)]** A job fails after a library upgrade introduced a dependency conflict: two packages require incompatible versions of the same transitive dependency. After pinning compatible versions, the team wants to re-run without redoing the tasks that already succeeded. What is the correct sequence?

- A. Delete the job and recreate it, then run everything from the start
- B. Re-run the whole job immediately; the conflict will resolve itself on retry
- C. Pin the versions but re-run every task, since repair runs are not supported for dependency failures
- D. Resolve the conflict by pinning compatible versions in the job environment, then use the job's repair-run capability to re-run only the failed tasks

**M54. [Original Q36 — Developing Code (23%)]** A job runs on serverless compute and needs the team's internal transformation package at exactly version 2.4.1, so that reruns next month produce identical results even if version 2.5.0 is released. How should the package be provided?

- A. Copy the package source into the notebook, because serverless compute cannot install libraries
- B. Install it with `%pip` in the first notebook cell and rely on the session each run
- C. Attach the wheel to a cluster, since serverless compute reuses the same cluster libraries
- D. Declare the pinned wheel (version 2.4.1) in the job's environment specification, so serverless compute installs that exact version on every run

**M55. [Original Q37 — Developing Code (23%)]** A Structured Streaming job reading from Kafka has been running for months. During a workspace cleanup, its checkpoint location is deleted, and the job is restarted. What happens on restart?

- A. The job starts over from the earliest available data (or the configured starting position) and reprocesses records, risking duplicates unless the sink is idempotent
- B. The job fails permanently and the stream must be recreated from scratch
- C. The job skips all data written while it was down and continues from the latest offset
- D. The job resumes exactly where it left off, because offsets are stored in Kafka

**M56. [Original Q39 — Cost & Performance (15%)]** A dashboard query aggregates a large fact table with complex expressions and runs once per hour, while a second dashboard re-runs the exact same small lookup query hundreds of times a day. The team enables Photon expecting both to speed up dramatically. What should they expect?

- A. Photon accelerates the compute-heavy aggregation through vectorized native execution; the repeated identical lookup is better served by caching, and neither helps if the query profile shows shuffle spill
- B. Caching is the only optimization that matters for both queries
- C. Photon and caching are mutually exclusive and cannot be used together
- D. Photon will make the repeated lookup much faster, but not the heavy aggregation

**M57. [Original Q44 — Data Ingestion (12%)]** A company must ingest incremental changes from its operational PostgreSQL database without nightly full snapshots, then share the curated gold table with an external partner who should get governed read access without receiving a copy of the data. Which pairing fits?

- A. Lakeflow Connect for the sharing step and Delta Sharing for the CDC ingestion
- B. Full snapshot loads each night, then email the partner a CSV export
- C. Lakeflow Connect for incremental CDC ingestion from PostgreSQL, and Delta Sharing to grant the partner (as a recipient) governed access to the shared table
- D. Auto Loader on the PostgreSQL database, then copy the gold table into the partner's workspace

**M58. [Original Q47 — Data Manipulation (12%)]** A streaming table ingests semi-structured events stored as VARIANT. The team must extract a nested `user.email` field, generate a short text summary of each event with a model endpoint, and quarantine rows whose event type is missing. Which combination fits?

- A. Use `ai_query` to extract the field and a batch table instead, since streaming tables do not support expectations
- B. `variant_get` to extract the typed field, `ai_generate_text` (or `ai_query` against a serving endpoint) for the summary, and an expectation with a drop action on the streaming table to quarantine bad rows
- C. Cast the whole VARIANT to a string and parse it with regular expressions; use a Python UDF for the summary; skip expectations because streaming tables cannot have them
- D. `variant_get` for the summary and `ai_generate_text` for the field extraction

**M59. [Original Q40 — Cost & Performance (15%)]** An engineer runs `OPTIMIZE` with `ZORDER BY country` on a large events table, but queries filtering by country barely improve, and the command compacts the entire table even though only the last 7 days of data changed. What is wrong?

- A. Z-ordering only helps on low-cardinality columns, so country should have been partitioned instead
- B. Z-ordering benefits columns that are frequently filtered and have many distinct values; a 5-value column gives the skip logic almost nothing to prune with, and `OPTIMIZE ... WHERE` should have narrowed compaction to recent partitions
- C. OPTIMIZE cannot be combined with ZORDER at all
- D. The table should have been VACUUMed first to make Z-ordering effective

**M60. [Original Q41 — Cost & Performance (15%)]** A team manages an external Delta table (data stored outside Unity Catalog managed storage) and proposes two changes: enable liquid clustering with `CLUSTER BY AUTO` so clustering adapts automatically, and run VACUUM with a 2-day retention to reclaim space aggressively. Why is this plan unsafe?

- A. CLUSTER BY AUTO works on external tables but VACUUM requires a 30-day retention
- B. The plan is safe; the 7-day default is only a recommendation for managed tables
- C. Liquid clustering and predictive optimization require Unity Catalog managed tables, so an external table is not eligible; and retention below the 7-day default risks deleting files still needed by long-running readers or time travel
- D. External tables cannot be VACUUMed at all, and liquid clustering is always enabled by default

---

## Answer key — do not look until you have finished all 60

| Mock # | Original Q | Domain | Answer |
|---|---|---|---|

| M1 | Q1 | Developing Code (23%) | **B** |

| M2 | Q2 | Developing Code (23%) | **B** |

| M3 | Q8 | Cost & Performance (15%) | **C** |

| M4 | Q13 | Data Ingestion (12%) | **B** |

| M5 | Q17 | Data Manipulation (12%) | **B** |

| M6 | Q21 | Monitoring (10%) | **B** |

| M7 | Q24 | Debugging/Deploying (10%) | **B** |

| M8 | Q27 | Security (8%) | **B** |

| M9 | Q29 | Governance (5%) | **B** |

| M10 | Q30 | Modeling (5%) | **B** |

| M11 | Q3 | Developing Code (23%) | **B** |

| M12 | Q4 | Developing Code (23%) | **B** |

| M13 | Q9 | Cost & Performance (15%) | **B** |

| M14 | Q14 | Data Ingestion (12%) | **B** |

| M15 | Q18 | Data Manipulation (12%) | **C** |

| M16 | Q22 | Monitoring (10%) | **A** |

| M17 | Q25 | Debugging/Deploying (10%) | **B** |

| M18 | Q28 | Security (8%) | **B** |

| M19 | Q57 | Governance (5%) | **B** |

| M20 | Q59 | Modeling (5%) | **D** |

| M21 | Q5 | Developing Code (23%) | **B** |

| M22 | Q6 | Developing Code (23%) | **B** |

| M23 | Q10 | Cost & Performance (15%) | **B** |

| M24 | Q15 | Data Ingestion (12%) | **B** |

| M25 | Q19 | Data Manipulation (12%) | **B** |

| M26 | Q23 | Monitoring (10%) | **B** |

| M27 | Q26 | Debugging/Deploying (10%) | **B** |

| M28 | Q54 | Security (8%) | **B** |

| M29 | Q58 | Governance (5%) | **A** |

| M30 | Q60 | Modeling (5%) | **B** |

| M31 | Q7 | Developing Code (23%) | **B** |

| M32 | Q31 | Developing Code (23%) | **C** |

| M33 | Q11 | Cost & Performance (15%) | **B** |

| M34 | Q16 | Data Ingestion (12%) | **B** |

| M35 | Q20 | Data Manipulation (12%) | **C** |

| M36 | Q48 | Monitoring (10%) | **B** |

| M37 | Q51 | Debugging/Deploying (10%) | **C** |

| M38 | Q55 | Security (8%) | **A** |

| M39 | Q32 | Developing Code (23%) | **B** |

| M40 | Q33 | Developing Code (23%) | **D** |

| M41 | Q12 | Cost & Performance (15%) | **B** |

| M42 | Q42 | Data Ingestion (12%) | **D** |

| M43 | Q45 | Data Manipulation (12%) | **D** |

| M44 | Q49 | Monitoring (10%) | **D** |

| M45 | Q52 | Debugging/Deploying (10%) | **B** |

| M46 | Q56 | Security (8%) | **D** |

| M47 | Q34 | Developing Code (23%) | **A** |

| M48 | Q35 | Developing Code (23%) | **C** |

| M49 | Q38 | Cost & Performance (15%) | **D** |

| M50 | Q43 | Data Ingestion (12%) | **A** |

| M51 | Q46 | Data Manipulation (12%) | **C** |

| M52 | Q50 | Monitoring (10%) | **A** |

| M53 | Q53 | Debugging/Deploying (10%) | **D** |

| M54 | Q36 | Developing Code (23%) | **D** |

| M55 | Q37 | Developing Code (23%) | **A** |

| M56 | Q39 | Cost & Performance (15%) | **A** |

| M57 | Q44 | Data Ingestion (12%) | **C** |

| M58 | Q47 | Data Manipulation (12%) | **B** |

| M59 | Q40 | Cost & Performance (15%) | **B** |

| M60 | Q41 | Cost & Performance (15%) | **C** |


**How to review:** for every question you missed or guessed, find the same original Q number in `practice-questions.md` and read its full explanation — including why the distractors are wrong. Log each miss as: Domain | Sub-topic | Why I missed it (knowledge / trap / misread). Your two weakest domains are your next study days.


**Repeatability:** this mock uses the same 60 questions as `practice-questions.md`, so a second sitting will be inflated by memory. For a fresh second mock, use a Udemy mock set (see `resources.md` — Bronze 2 Gold, 360Q) or re-take this one after at least a week, focusing on whether you can explain *why* each answer is right.
