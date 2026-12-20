# Practice Questions — 30 Original Questions

**All 30 questions below are original, written for this guide from the published exam guide. They are NOT real exam questions, NOT copied from ExamTopics, Udemy, or any dump. Single-answer MCQ, 4 options, scenario-style like the real exam.**

Distribution (roughly by weight): Developing Code 7 · Cost & Performance 5 · Ingestion 4 · Manipulation 4 · Monitoring 3 · Debugging/Deploying 3 · Security 2 · Governance 1 · Modeling 1 = **30**.

Try them timed first (60 min for 30), then read the explanations — including for questions you got right.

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
