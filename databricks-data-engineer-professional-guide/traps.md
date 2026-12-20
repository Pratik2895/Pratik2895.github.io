# Databricks Certified Data Engineer Professional — 50 Common Traps

Exam facts for the current version published 9 October 2026: 60 scored multiple-choice questions, 120 minutes, USD 200, English only. Domain weights are Developing Code in Python and SQL 23%, Cost and Performance 15%, Data Ingestion and Acquisition 12%, Data Manipulation 12%, Monitoring and Alerting 10%, Debugging and Deploying 10%, Security and Compliance 8%, Data Governance 5%, and Data Modeling 5%. Current terminology in this guide is Lakeflow Declarative Pipelines, Lakeflow Jobs, Lakeflow Connect, Declarative Automation Bundles (DABs), Unity Catalog, and Delta Lake. Each trap below states a wrong belief in bold, followed by three sentences explaining why it is wrong and what is correct.

## Delta Lake and Optimization

### 1. **OPTIMIZE and VACUUM do the same job, so running either one cleans up a Delta table**
OPTIMIZE rewrites small files into larger files to improve read performance, while VACUUM deletes old data files that are no longer referenced by the current table version. Running OPTIMIZE alone leaves stale files on storage, and running VACUUM alone leaves many small files in place. Use `OPTIMIZE table_name` for file layout and `VACUUM table_name RETAIN 168 HOURS` for cleanup, in that order when both are needed.

### 2. **ZORDER and liquid clustering are two names for the same clustering feature**
ZORDER is the older clustering method that sorts data inside files by the listed columns with `OPTIMIZE table_name ZORDER BY (col)`, while liquid clustering is the newer method declared with `CLUSTER BY (col)` at table creation or with `ALTER TABLE table_name CLUSTER BY (col)`. Liquid clustering adapts automatically as data changes and supports `CLUSTER BY AUTO`, whereas ZORDER needs repeated manual OPTIMIZE runs to stay effective. Choose liquid clustering for new tables and do not apply ZORDER to a table that already uses CLUSTER BY.

### 3. **CLUSTER BY AUTO works on any table, in any state, with no prerequisites**
CLUSTER BY AUTO requires liquid clustering to be enabled on the table and works only when predictive optimization is enabled for the catalog or schema, or when the table was created with `CLUSTER BY AUTO`. A table created with explicit `CLUSTER BY (col)` does not automatically become AUTO, and a table with no clustering declaration gets no automatic clustering at all. Enable it explicitly with `ALTER TABLE table_name CLUSTER BY AUTO` and confirm the setting with `DESCRIBE TABLE table_name`.

### 4. **Partitioning by a high-cardinality ID column such as order_id makes queries faster**
Partitioning by a high-cardinality column creates a huge number of tiny partitions, and each partition becomes a separate set of files that the query engine must list and skip. The result is slow metadata operations, many small files, and worse performance than an unpartitioned table in most cases. Partition only by low-cardinality columns used in filters, such as a date or region, and use liquid clustering or ZORDER for high-cardinality filter columns instead.

### 5. **A table can use both PARTITIONED BY and CLUSTER BY at the same time**
A Delta table cannot combine partitioning and liquid clustering, because the two features both control physical data layout and Databricks rejects the combination. Attempting to add CLUSTER BY to a partitioned table, or PARTITIONED BY to a clustered table, fails with an error. Pick one layout strategy per table, and migrate a partitioned table to liquid clustering by creating a new table with `CLUSTER BY` and copying the data.

### 6. **Time travel works forever, so VACUUM retention can be set to zero safely**
Time travel reads an older table version from the Delta log and the data files that version references, so deleting those files with VACUUM makes that version unreadable. The default VACUUM retention is 7 days, and Databricks blocks retention below 7 days unless the retention duration check is explicitly disabled, because shorter retention breaks time travel and concurrent readers. Keep retention at 168 hours or higher when time travel or long-running queries matter, and use `SELECT * FROM table_name VERSION AS OF 3` only for versions inside the retention window.

### 7. **A shallow clone and a deep clone copy the same amount of data**
A shallow clone copies only the Delta log metadata and references the source table's data files, so it is fast and cheap but depends on the source files remaining in place. A deep clone with `CREATE TABLE target DEEP CLONE source` copies all data files into the target location, so it is slower and uses more storage but is fully independent of the source. Use a shallow clone for a quick test copy and a deep clone when the target must survive deletion of the source.

### 8. **Broadcasting the larger table in a join is the fastest option**
A broadcast join sends the smaller side of the join to every executor, so broadcasting the large table copies far more data over the network and can exhaust executor memory. The correct pattern is to broadcast the small dimension table, for example with `SELECT /*+ BROADCAST(dim) */ * FROM fact JOIN dim ON fact.id = dim.id`, and let the large fact table be partitioned normally. Let Spark choose automatically when the small side is under the broadcast threshold, and hint only the small side when you hint at all.

### 9. **Caching a large fact table always speeds up repeated queries**
Caching stores the table in executor memory, so caching a fact table larger than available memory forces eviction, spills to disk, and can make queries slower than reading from Delta with data skipping. Cache only small dimension tables or intermediate results that are reused several times in the same session, using `CACHE TABLE dim_table` or `df.cache()`. Uncache with `UNCACHE TABLE dim_table` when the reuse ends, because cached data is not shared across clusters and disappears when the cluster stops.

### 10. **Adaptive Query Execution fixes every slow query automatically**
Adaptive Query Execution, enabled with `spark.sql.adaptive.enabled` set to true, adjusts join strategies and partition sizes at runtime based on actual data sizes. It cannot fix a bad data layout, a missing filter, a skewed key, or a query that scans far more data than it needs. Treat AQE as a runtime safety net and still fix the underlying problem with filtering, clustering, partitioning, or a better join key.

### 11. **Predictive optimization means you still need scheduled OPTIMIZE and VACUUM scripts**
Predictive optimization automatically runs OPTIMIZE and VACUUM on Unity Catalog managed tables when it predicts they will help, so manual scheduled scripts for those tables are redundant. It applies to managed tables in Unity Catalog and does not cover external tables or tables outside Unity Catalog in the same way. Remove manual OPTIMIZE and VACUUM jobs for managed tables once predictive optimization is enabled, and keep manual runs only for external tables or special cases.

## SQL, Modeling, and Data Quality

### 12. **parse_json and try_parse_json behave the same on bad JSON**
The function `parse_json` raises an error when the input is not valid JSON, so one bad row fails the whole query. The function `try_parse_json` returns NULL for invalid JSON instead of failing, so bad rows can be quarantined with a filter such as `WHERE try_parse_json(raw) IS NULL`. Use `parse_json` when invalid JSON must fail loudly, and use `try_parse_json` when bad rows must be isolated without stopping the load.

### 13. **rank and dense_rank return the same numbers for tied rows**
Both functions give tied rows the same rank, but `rank` leaves a gap after a tie while `dense_rank` does not. For values 100, 100, and 90, `rank` returns 1, 1, and 3, while `dense_rank` returns 1, 1, and 2. Choose `dense_rank` when the next rank must follow immediately, and choose `rank` when the gap must reflect how many rows were ahead.

### 14. **lag returns the previous row in the table without any ordering**
The function `lag` returns a value from a previous row only within the ordering defined by the window specification, for example `lag(balance) OVER (PARTITION BY account_id ORDER BY snapshot_date)`. Without an ORDER BY inside the OVER clause, the previous row is undefined and the result is not reliable. Always include ORDER BY in the window, and use the third argument of `lag` for a default value such as `lag(balance, 1, 0) OVER (...)`.

### 15. **SCD Type 1 and SCD Type 2 handle a changed attribute in the same way**
SCD Type 1 overwrites the old value in place with no history, so the previous value is lost permanently. SCD Type 2 keeps history by closing the old row with an end date and inserting a new row with a start date, so both values remain queryable over time. Use Type 1 for corrections where history does not matter, and use Type 2 when the question is what the value was on a given date.

### 16. **A semi-additive measure such as an account balance can be summed across time**
A semi-additive measure can be summed across dimensions such as region or account type, but it cannot be summed across time because adding daily balances double-counts the same money. The correct aggregation for a balance over a period is the latest snapshot value, usually the value on the last date in the period. Build snapshot fact tables with one row per account per day, and aggregate balances with a latest-value pattern instead of `SUM(balance)`.

### 17. **A view filter is enough to erase personal data for a deletion request**
A view filter only hides rows from queries against that view, while the underlying Delta table still stores the personal data and still returns it through any other path. A true erasure requires a `DELETE FROM table_name WHERE customer_id = 123` against the base table, followed by VACUUM to remove the old files that still contain the deleted rows. Use views and row filters for access control, and use DELETE plus VACUUM for actual data removal.

### 18. **MERGE updates every row in the target, including rows with no match in the source**
A MERGE statement only acts on rows covered by its clauses, so `WHEN MATCHED THEN UPDATE` affects only target rows that match a source row on the merge condition. Rows with no match are untouched unless a `WHEN NOT MATCHED THEN INSERT` clause adds them, and a `WHEN NOT MATCHED BY SOURCE THEN DELETE` clause is needed to remove target rows absent from the source. Write each clause explicitly, because MERGE never inserts, updates, or deletes a row that no clause covers.

### 19. **Columns that do not match the declared schema are silently dropped on read**
When schema evolution is off, a file column that is not in the table schema is not dropped silently but is captured in the special `_rescued_data` column as a string. That rescued data is queryable, so it can be inspected and later promoted into a proper column with an explicit schema change. Check `_rescued_data` after a load that may carry new fields, and do not assume an unexpected column simply disappeared.

### 20. **A regular view stores data and refreshes itself like a table**
A regular view stores only a query definition and computes its result every time it is queried, so it never stores rows and never needs a refresh. A materialized view stores its result physically and refreshes on a schedule or on demand, while a streaming table stores its result and updates incrementally from a streaming source. Use a regular view for a reusable query, a materialized view for an expensive result that is read often, and a streaming table for incremental ingestion.

### 21. **A window function result can be filtered in the same SELECT with a WHERE clause**
Window functions are evaluated after the WHERE clause, so a WHERE clause in the same SELECT cannot reference a window function result such as a rank or a lag value. Filtering on a window result requires a subquery or a common table expression, for example `SELECT * FROM (SELECT *, rank() OVER (...) AS r FROM t) WHERE r = 1`. Put the window function in an inner query and the filter in the outer query, because no single SELECT can do both in one step.

## Ingestion, Streaming, and Lakeflow Pipelines

### 22. **Auto Loader re-scans the whole source directory on every run**
Auto Loader tracks which files it has already processed in its checkpoint location, so a normal restart reads only new files and does not re-scan the whole directory. A full re-scan happens only when the checkpoint is deleted, the checkpoint path changes, or the stream is started with a fresh checkpoint. Keep the checkpoint location stable with `option("checkpointLocation", "/tmp/exam_labs/checkpoints/orders")`, and never delete it to fix a problem unless a full reprocessing is intended.

### 23. **A watermark deletes late data immediately and needs no state**
A watermark is a threshold on event time, for example `withWatermark("event_time", "10 minutes")`, that tells Spark when it can safely drop old aggregation state. Late data arriving within the watermark delay is still processed, while data later than the watermark is dropped, and state is kept until the watermark passes. Set the watermark from the real lateness of the source, because a watermark that is too short drops valid late rows and a watermark that is too long holds state in memory.

### 24. **Append, update, and complete output modes produce the same result for a streaming aggregation**
Append mode outputs only new rows and works only for queries with no updates to earlier results, while update mode outputs rows that changed and complete mode outputs the entire result table on every trigger. A streaming aggregation that updates earlier windows cannot use append mode, because its earlier results change as new data arrives. Choose append mode for simple row-by-row streams, update mode for aggregations where only changed rows matter, and complete mode when the sink must always hold the full result.

### 25. **COPY INTO and Auto Loader are interchangeable for every incremental load**
COPY INTO is a one-time bulk load that tracks loaded files in the Delta log and skips files it has already loaded, but it must be run again explicitly to pick up new files. Auto Loader is a continuous streaming source that discovers new files as they arrive and supports schema inference and schema evolution. Use COPY INTO for a scheduled batch load of known files, and use Auto Loader for continuous ingestion where new files arrive unpredictably.

### 26. **Splitting a CSV line on commas is a safe way to parse it**
A CSV line can contain commas inside quoted fields, so splitting on commas breaks a quoted value such as `"Toronto, ON"` into two wrong fields. A proper CSV reader honours quotes, escapes, and the delimiter together, for example with `option("quote", "\"")` and `option("escape", "\"")` in a Spark CSV read. Never parse CSV with a plain string split, and always let the CSV reader handle quoting.

### 27. **binaryFile and CSV reads handle a folder of mixed files the same way**
A CSV read expects every file to follow the same delimited text format, while the `binaryFile` format reads each file as one binary record with its path, length, and content. The `binaryFile` format is the correct choice for images, PDFs, or other non-text files, and for discovering file metadata before deciding how to parse the content. Use `spark.read.format("binaryFile").load("/path/to/files")` for binary content, and use the CSV format only when every file is delimited text.

### 28. **A streaming checkpoint can be reused for a different query or a changed query**
A checkpoint stores the exact query plan, source offsets, and state of one specific streaming query, so pointing a different query at the same checkpoint corrupts its state or fails to start. Changing the query logic, the source, or the sink requires a new checkpoint location, while restarting the same unchanged query reuses its existing checkpoint safely. Give every streaming query its own checkpoint path, and start a new checkpoint whenever the query definition changes.

### 29. **A failed expectation in a Lakeflow pipeline is the same as a Spark job failure**
An expectation such as `@dlt.expect_or_fail("valid_id", "id IS NOT NULL")` fails the pipeline update when the condition is violated, while `@dlt.expect_or_drop` drops the bad rows and lets the pipeline continue. A Spark failure is an error in the code or the cluster, such as an out-of-memory error, and it stops the job for a different reason. Read the failure type first, because a data-quality failure is fixed in the data or the expectation, while a Spark failure is fixed in the code or the compute.

### 30. **The pipeline event log and the driver log show the same information**
The pipeline event log is a Delta table of pipeline lifecycle events, including flow progress, expectation results, and data-quality counts, and it is queried with SQL. The driver log is the Spark driver stdout and stderr for one cluster, and it holds stack traces and executor messages for debugging code errors. Check the event log first for data-quality and flow questions, and check the driver log first for code errors and stack traces.

### 31. **Lakehouse Federation copies source data into Databricks before querying it**
Lakehouse Federation queries an external database such as PostgreSQL or MySQL in place through a foreign catalog, and it does not copy the source data into Databricks storage. The query is pushed down to the source system where possible, so the source remains the system of record and the data stays fresh. Use federation for live queries against a source you do not own, and use ingestion into Delta Lake when you need local performance, history, or offline access.

## Jobs, Deployment, and Development

### 32. **bundle validate and bundle run do the same thing in a DABs project**
The command `databricks bundle validate` checks the bundle configuration and the `databricks.yml` file for errors without deploying or running anything. The command `databricks bundle run` deploys the bundle and then runs the named workflow, which creates real resources and consumes compute. Validate first to catch configuration errors cheaply, and run only after validation passes and the target workspace is correct.

### 33. **databricks.yml can live anywhere in the project and the CLI will find it**
The Databricks CLI looks for `databricks.yml` in the current working directory or in a parent directory, and it treats the directory containing that file as the bundle root. A bundle file in a nested folder is not found when the command runs from the project root, and resources are resolved relative to the bundle root. Keep `databricks.yml` at the project root, run bundle commands from that directory, and confirm the root with `databricks bundle validate` before deploying.

### 34. **Git folders sync a notebook exactly like a normal Git checkout**
Git folders in Databricks sync notebooks and files with a remote Git repository, but notebook cells, outputs, and Databricks-specific metadata are handled differently from plain text files. A notebook saved as a source file loses its cell outputs on sync, and conflicts must be resolved in the Git provider rather than by editing both copies in the workspace. Commit and pull through the Git folders interface, and do not expect cell outputs or run history to travel with the sync.

### 35. **A wheel file and pasted notebook cells are equivalent ways to ship library code**
A wheel file is a packaged Python library installed on a cluster or job, so it is versioned, reusable across notebooks, and testable outside Databricks. Pasted cells live only in one notebook, cannot be imported by another notebook, and change silently when the notebook is edited. Package shared code as a wheel for jobs and production pipelines, and keep pasted cells only for exploration in a single notebook.

### 36. **An interactive cluster and Jobs compute behave the same for a scheduled job**
An interactive all-purpose cluster stays running, is shared by users, and is billed while it is up, while Jobs compute is created for one job run and terminated when the run finishes. Jobs compute gives each run a clean environment and a predictable cost, whereas an interactive cluster can carry state, installed libraries, and cached data from earlier work. Run scheduled production jobs on Jobs compute, and reserve interactive clusters for development and ad-hoc analysis.

### 37. **A repair run re-runs the whole job with the original parameters**
A repair run re-runs only the failed tasks and their downstream dependents, not the tasks that already succeeded. It also allows parameter overrides for the repaired tasks, so a failed task can be retried with a corrected value without changing the job definition. Use repair with an override when one task failed for a parameter reason, and use a full re-run only when the successful tasks must also be repeated.

### 38. **Task order in a Lakeflow Job follows the order tasks are listed in the definition**
Task order in a Lakeflow Job is controlled only by explicit dependencies declared with `depends_on`, and tasks with no dependency run in parallel. The order tasks appear in the YAML file or the UI does not create any execution order by itself. Declare `depends_on` for every task that must wait for another task, and leave independent tasks without dependencies so they can run concurrently.

### 39. **Job parameters and notebook widgets are interchangeable in every context**
Job parameters are passed to a job run and are available to tasks through the job configuration, while notebook widgets are interactive inputs created with `dbutils.widgets` inside a notebook. A widget value set interactively does not automatically become a job parameter, and a job parameter must be read explicitly in the notebook code. Use job parameters for scheduled runs, and use widgets only for interactive testing in a notebook.

### 40. **%run in a notebook is the same as a separate task in a workflow**
The `%run` command executes another notebook inline in the same session, sharing variables, Spark context, and cluster state with the calling notebook. A separate workflow task runs in its own isolated execution with its own parameters and its own success or failure status. Use `%run` for shared helper code inside one notebook session, and use separate tasks when steps need independent retries, parameters, or monitoring.

## Security, Governance, and Monitoring

### 41. **A personal access token and a service principal are interchangeable for production jobs**
A personal access token is tied to one user, inherits that user's permissions, and stops working when the user leaves or the token expires. A service principal is a separate identity for automation with its own permissions, and it is the correct identity for production jobs, pipelines, and CI pipelines. Create a service principal for every automated workload, grant it only the permissions it needs, and reserve personal tokens for short-lived interactive use.

### 42. **A comment and a tag do the same thing on a Unity Catalog object**
A comment is a free-text description stored on a table, column, or other object, for example with `COMMENT ON TABLE table_name IS 'Daily orders'`. A tag is a structured key-value label used for discovery, filtering, and governance, for example with `ALTER TABLE table_name SET TAGS ('owner' = 'data-team')`. Use comments to explain what an object is, and use tags to classify and find objects consistently across the catalog.

### 43. **A column mask and a row filter protect data in the same way**
A column mask transforms the values in one column, for example replacing an email with a masked value, while a row filter restricts which rows a user can see at all. The two controls can apply to the same table at the same time, with the row filter limiting rows first and the mask transforming the remaining values. Apply a mask when a column must be visible but not readable in full, and apply a row filter when whole rows must be hidden from a user or group.

### 44. **Delta Sharing copies the shared data into the recipient's account**
Delta Sharing shares live data without copying it, because the recipient queries the provider's data through a secure share and the provider can revoke access at any time. The recipient sees the shared tables in their own Unity Catalog, but the data remains in the provider's storage and no duplicate copy is created. Use Delta Sharing when the provider must keep control of the data, and use a physical copy only when the recipient needs an independent snapshot.

### 45. **The system tables for audit, billing, and query history all hold the same events**
The audit table `system.access.audit` records who did what and when, including logins, grants, and table access. The billing table `system.billing.usage` records resource consumption and cost by workspace, SKU, and time. The query history table `system.query.history` records SQL statements, their duration, and their status. Query the audit table for security questions, the billing table for cost questions, and the query history table for performance questions.

### 46. **The Jobs list and the query history show the same runs**
The Jobs list shows job runs, their tasks, and their run status, including runs that failed before any SQL was executed. The query history shows individual SQL statements, their duration, and their status, including ad-hoc queries that were never part of a job. Check the Jobs list first for a failed scheduled run, and check the query history first for a slow SQL statement.

### 47. **A driver out-of-memory error and an executor out-of-memory error have the same cause**
A driver out-of-memory error happens on the driver, usually because a `collect` call, a large broadcast, or a large local variable pulled too much data into one process. An executor out-of-memory error happens on a worker, usually because of data skew, a large shuffle, or a task that holds too much data in memory. Fix a driver error by removing the `collect` call or increasing driver memory, and fix an executor error by fixing skew, reducing shuffle, or increasing executor memory.

### 48. **A grant on a catalog automatically gives the same access to every table in it**
Unity Catalog grants are hierarchical, so a grant on a catalog or schema is inherited by objects below it unless a more specific grant or a deny overrides it. A user with SELECT on a schema can read its tables, but a table-level grant or a row filter can still restrict that access further. Grant at the highest level that is safe, and check effective access with `SHOW GRANTS ON TABLE table_name` before assuming a user can or cannot read a table.

### 49. **Dropping a managed table and dropping an external table delete data in the same way**
Dropping a managed table deletes both the table metadata and the underlying data files, because Unity Catalog owns the storage location. Dropping an external table deletes only the metadata, and the data files remain in their external location for reuse. Use managed tables when Databricks should own the lifecycle of the data, and use external tables when the data must survive a table drop.

### 50. **The Delta log keeps every table version forever, so history never expires**
The Delta log retains table versions for 30 days by default, and older versions are removed by log cleanup even when the data files are still present. Time travel to a version older than the log retention period fails, regardless of the VACUUM retention setting. Check the available versions with `DESCRIBE HISTORY table_name` before relying on an old version, and do not assume a version from months ago is still reachable.

---

*All content in this guide is original and written for study purposes. It does not reproduce exam questions.*
