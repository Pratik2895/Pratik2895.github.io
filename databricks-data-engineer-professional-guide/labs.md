# Databricks Certified Data Engineer Professional — 5 Hands-On Labs

Exam facts for the current version published 9 October 2026: 60 scored multiple-choice questions, 120 minutes, USD 200, English only. Domain weights are Developing Code in Python and SQL 23%, Cost and Performance 15%, Data Ingestion and Acquisition 12%, Data Manipulation 12%, Monitoring and Alerting 10%, Debugging and Deploying 10%, Security and Compliance 8%, Data Governance 5%, and Data Modeling 5%. All five labs use inline sample data created with VALUES or `spark.createDataFrame`, so no external files are needed. Run the labs in a Databricks workspace with Unity Catalog enabled, a catalog named `main`, and a cluster running Databricks Runtime 15.4 LTS or later with Photon enabled where noted. Create the shared schema once before Lab 1 with the following SQL.

```sql
CREATE SCHEMA IF NOT EXISTS main.exam_labs;
USE CATALOG main;
USE SCHEMA exam_labs;
```

## Lab 1 — Bronze to Silver to Gold Lakeflow Pipeline with Expectations and AUTO CDC SCD Type 1

**Goal:** Build a Lakeflow Declarative Pipelines pipeline that ingests raw customer rows into Bronze, quarantines bad rows with expectations in Silver, applies AUTO CDC as SCD Type 1, and aggregates a Gold summary.

**Time:** 45 minutes

**Prerequisites:** A Databricks workspace with Lakeflow Declarative Pipelines enabled, Unity Catalog, and permission to create a pipeline and tables in `main.exam_labs`. Create a new Python notebook for the pipeline code below and attach it to a cluster only to check syntax; the pipeline itself runs on its own compute.

**Code:** Create a notebook named `lab1_pipeline` and paste the following complete Python code into it. Do not run it as a normal notebook; create a pipeline from it in the next steps.

```python
import dlt
from pyspark.sql.functions import col, current_timestamp

# Bronze: raw rows, created inline so no external file is needed.
@dlt.table(
    name="lab1_bronze_customers",
    comment="Raw customer rows from the inline source"
)
def bronze_customers():
    rows = [
        (1, "Asha Patel", "asha@example.com", "2026-12-01 10:00:00"),
        (2, "Ben Lee", "ben@example.com", "2026-12-01 10:05:00"),
        (3, None, "bad-email", "2026-12-01 10:10:00"),
        (2, "Ben Lee", "ben.lee@example.com", "2026-12-02 09:00:00"),
    ]
    return spark.createDataFrame(
        rows, ["customer_id", "full_name", "email", "updated_at"]
    ).withColumn("updated_at", col("updated_at").cast("timestamp"))

# Silver: expectations quarantine bad rows instead of failing the pipeline.
@dlt.table(
    name="lab1_silver_customers",
    comment="Clean customers; rows with a missing name or a null id are dropped"
)
@dlt.expect_or_drop("valid_id", "customer_id IS NOT NULL")
@dlt.expect_or_drop("valid_name", "full_name IS NOT NULL")
@dlt.expect("valid_email", "email LIKE '%@%'")
def silver_customers():
    return dlt.read("lab1_bronze_customers")

# AUTO CDC SCD Type 1: the newest updated_at wins and overwrites the old row.
dlt.apply_changes(
    target="lab1_customers_scd1",
    source="lab1_silver_customers",
    keys=["customer_id"],
    sequence_by=col("updated_at"),
    stored_as_scd_type="1",
)

# Gold: one row per email domain, built from the SCD Type 1 target.
@dlt.table(
    name="lab1_gold_customers_by_domain",
    comment="Customer count by email domain"
)
def gold_customers_by_domain():
    from pyspark.sql.functions import split
    return (
        dlt.read("lab1_customers_scd1")
        .withColumn("domain", split(col("email"), "@").getItem(1))
        .groupBy("domain")
        .count()
    )
```

**Steps:**

1. In the workspace, create the notebook `lab1_pipeline` with the code above.
2. Go to Workflows, then Pipelines, then Create Pipeline.
3. Name the pipeline `lab1-customers`, set the notebook path to `lab1_pipeline`, set the target catalog to `main` and the target schema to `exam_labs`, and select the Development pipeline mode.
4. Click Start and wait for the update to finish.
5. Open the pipeline graph and click each table to inspect its row counts.
6. Query the Gold table and the SCD Type 1 target with the following SQL.

```sql
SELECT * FROM main.exam_labs.lab1_customers_scd1 ORDER BY customer_id;
SELECT * FROM main.exam_labs.lab1_gold_customers_by_domain ORDER BY domain;
SELECT * FROM main.exam_labs.lab1_bronze_customers ORDER BY customer_id;
```

**What to observe and verify:** The Bronze table holds 4 rows, the Silver table holds 3 rows because the row with a null name is dropped by the `expect_or_drop` rule, and the SCD Type 1 target holds 2 rows because customer 2 appears twice and only the newest email survives. The Gold table aggregates from the SCD Type 1 target, not from Bronze, so it reflects the corrected email. In the pipeline event log, find the expectation result for `valid_email` and confirm the bad email row was recorded but did not fail the update.

**Exam link:** Developing Code in Python and SQL (23%) for the pipeline code and expectations, Data Ingestion and Acquisition (12%) for the Bronze to Silver flow, and Data Modeling (5%) for SCD Type 1. This lab directly practises the traps on expectation failure versus Spark failure, SCD Type 1 versus SCD Type 2, and the pipeline event log versus the driver log.

**Troubleshooting:** If the pipeline fails with a table-already-exists error, drop the four lab tables in `main.exam_labs` and start the pipeline again, because a pipeline update cannot change a table that was created manually with a conflicting definition. If the SCD Type 1 target is empty, check that the Silver table produced rows first, because `apply_changes` reads from Silver and an empty source produces an empty target. If the Gold domain column looks wrong, query Silver directly and confirm the email values before debugging the Gold aggregation.

## Lab 2 — Cost and Performance: Small Files, OPTIMIZE, and CLUSTER BY AUTO Versus Partitioning

**Goal:** Create a Delta table with many tiny files and skewed data, measure a query before and after OPTIMIZE, and compare liquid clustering with partitioning.

**Time:** 40 minutes

**Prerequisites:** A SQL notebook or the SQL editor, permission to create tables in `main.exam_labs`, and a cluster with Photon enabled. No pipeline is needed for this lab.

**Code:** Run the following SQL in order. The Python block inserts many small batches on purpose to create the small-file problem.

```sql
CREATE OR REPLACE TABLE main.exam_labs.lab2_orders (
    order_id BIGINT,
    customer_id BIGINT,
    region STRING,
    order_date DATE,
    amount DOUBLE
) USING DELTA;

INSERT INTO main.exam_labs.lab2_orders VALUES
    (1, 101, 'Ontario', DATE '2026-12-01', 120.50),
    (2, 102, 'Quebec', DATE '2026-12-01', 85.00),
    (3, 101, 'Ontario', DATE '2026-12-02', 210.00),
    (4, 103, 'Alberta', DATE '2026-12-02', 45.25),
    (5, 104, 'Ontario', DATE '2026-12-03', 310.75);
```

```python
# Insert 60 small batches to create many tiny files, plus skewed rows for customer 101.
for batch in range(60):
    spark.sql(f"""
        INSERT INTO main.exam_labs.lab2_orders VALUES
            ({1000 + batch}, 101, 'Ontario', DATE '2026-12-03', 10.00),
            ({2000 + batch}, 105, 'Quebec', DATE '2026-12-03', 20.00)
    """)
print("Inserted 60 small batches")
```

```sql
-- Baseline: file count and size before OPTIMIZE.
DESCRIBE DETAIL main.exam_labs.lab2_orders;
SELECT COUNT(*) AS row_count, COUNT(DISTINCT order_id) AS distinct_orders
FROM main.exam_labs.lab2_orders;

-- Baseline query: filter on region, which is a good clustering candidate.
SELECT region, COUNT(*) AS orders, SUM(amount) AS total_amount
FROM main.exam_labs.lab2_orders
WHERE region = 'Ontario'
GROUP BY region;

-- Compact the small files.
OPTIMIZE main.exam_labs.lab2_orders;

-- Re-check the file layout after OPTIMIZE.
DESCRIBE DETAIL main.exam_labs.lab2_orders;

-- Re-run the same query and compare its profile in the SQL editor.
SELECT region, COUNT(*) AS orders, SUM(amount) AS total_amount
FROM main.exam_labs.lab2_orders
WHERE region = 'Ontario'
GROUP BY region;

-- Liquid clustering: create a clustered copy and compare its layout.
CREATE OR REPLACE TABLE main.exam_labs.lab2_orders_clustered
CLUSTER BY AUTO AS
SELECT * FROM main.exam_labs.lab2_orders;

DESCRIBE DETAIL main.exam_labs.lab2_orders_clustered;
SHOW TBLPROPERTIES main.exam_labs.lab2_orders_clustered;
```

**Steps:**

1. Run the CREATE TABLE and INSERT statements to build the base table.
2. Run the Python loop to insert 60 small batches.
3. Run DESCRIBE DETAIL and record the number of files before OPTIMIZE.
4. Run the Ontario query, open its query profile, and record the scan time and the number of files read.
5. Run OPTIMIZE, then run DESCRIBE DETAIL again and record the new file count.
6. Re-run the Ontario query, open its query profile, and compare scan time and files read with the baseline.
7. Create the CLUSTER BY AUTO copy, run DESCRIBE DETAIL on it, and run the same query against it.

**What to observe and verify:** The file count drops sharply after OPTIMIZE while the row count stays the same, and the second run of the query reads fewer files in its profile. The clustered copy shows clustering metadata in its table properties, and a query filtered on `region` benefits from data skipping. Confirm that OPTIMIZE did not change any row values by comparing the row count and the total amount before and after.

**Exam link:** Cost and Performance (15%) for OPTIMIZE, ZORDER versus liquid clustering, CLUSTER BY AUTO, file layout, and query profiles. This lab directly practises the traps on VACUUM versus OPTIMIZE, ZORDER versus liquid clustering, CLUSTER BY AUTO requirements, partitioning by a high-cardinality ID, and caching a large fact table.

**Troubleshooting:** If DESCRIBE DETAIL shows only a few files before OPTIMIZE, confirm the Python loop ran all 60 iterations, because a single large insert does not create the small-file problem this lab needs. If OPTIMIZE reports no files to compact, the table was already compacted by an earlier run, so drop the table and rebuild it before repeating the measurement. If the query profile shows no improvement, check that the filter is on `region` and that the comparison uses the same query text both times, because a different filter changes how much data is skipped.

## Lab 3 — Ingestion: Auto Loader Style Incremental Read, CSV Quote Handling, and VARIANT Quarantine

**Goal:** Write sample CSV files locally in the workspace, ingest them incrementally with Auto Loader, prove that a restart does not re-read old files, and quarantine bad JSON with VARIANT and `try_parse_json`.

**Time:** 45 minutes

**Prerequisites:** A Python notebook attached to a cluster, permission to create tables in `main.exam_labs`, and permission to write to `/tmp/exam_labs` on the cluster. No external storage account is needed; the CSV files are written by the lab itself.

**Code:** Run the following Python blocks in order in one notebook.

```python
# Step 1: write two CSV files to DBFS with dbutils.fs.put, so the same
# /tmp path is visible to Spark. The second row of file 1 has a comma inside
# a quoted city value, which a plain split on commas would break.
base_path = "/tmp/exam_labs/autoloader_in"

file_1 = """order_id,customer_name,city,amount
1,Asha Patel,"Toronto, ON",120.50
2,Ben Lee,Montreal,85.00
"""

file_2 = """order_id,customer_name,city,amount
3,Cara Diaz,"Vancouver, BC",210.00
4,Dan Kim,Calgary,45.25
"""

dbutils.fs.put(f"{base_path}/orders_1.csv", file_1, True)
dbutils.fs.put(f"{base_path}/orders_2.csv", file_2, True)

print("Wrote orders_1.csv and orders_2.csv to", base_path)
```

```python
# Step 2: Auto Loader incremental read. The checkpoint makes the second
# start read only new files, not the files already processed.
checkpoint = "/tmp/exam_labs/checkpoints/lab3_orders"
schema_location = "/tmp/exam_labs/schema/lab3_orders"

orders_stream = (
    spark.readStream.format("cloudFiles")
    .option("cloudFiles.format", "csv")
    .option("header", "true")
    .option("inferSchema", "true")
    .option("cloudFiles.schemaLocation", schema_location)
    .load("/tmp/exam_labs/autoloader_in")
)

query = (
    orders_stream.writeStream.format("delta")
    .option("checkpointLocation", checkpoint)
    .outputMode("append")
    .toTable("main.exam_labs.lab3_orders")
)

# Wait for the first micro-batch to finish, then stop the stream.
query.processAllAvailable()
query.stop()
print("First Auto Loader run finished")
```

```sql
-- Step 3: verify the CSV quote handling and the row count.
SELECT * FROM main.exam_labs.lab3_orders ORDER BY order_id;
SELECT COUNT(*) AS row_count FROM main.exam_labs.lab3_orders;
```

```python
# Step 4: add one new file, restart the same stream with the same checkpoint,
# and confirm only the new file is processed.
file_3 = """order_id,customer_name,city,amount
5,Eva Ross,Ottawa,99.99
"""
dbutils.fs.put(f"{base_path}/orders_3.csv", file_3, True)

orders_stream_2 = (
    spark.readStream.format("cloudFiles")
    .option("cloudFiles.format", "csv")
    .option("header", "true")
    .option("inferSchema", "true")
    .option("cloudFiles.schemaLocation", schema_location)
    .load("/tmp/exam_labs/autoloader_in")
)
query_2 = (
    orders_stream_2.writeStream.format("delta")
    .option("checkpointLocation", checkpoint)
    .outputMode("append")
    .toTable("main.exam_labs.lab3_orders")
)
query_2.processAllAvailable()
query_2.stop()
print("Second Auto Loader run finished")
```

```sql
-- Step 5: VARIANT quarantine. try_parse_json returns NULL for bad JSON
-- instead of failing the query, so bad rows can be isolated.
CREATE OR REPLACE TABLE main.exam_labs.lab3_raw_events AS
SELECT * FROM VALUES
    (1, '{"event": "purchase", "amount": 120.50}'),
    (2, '{"event": "purchase", "amount": 85.00}'),
    (3, '{not valid json'),
    (4, '{"event": "refund", "amount": 20.00}')
AS t(event_id, raw_json);

CREATE OR REPLACE TABLE main.exam_labs.lab3_good_events AS
SELECT
    event_id,
    try_parse_json(raw_json) AS payload
FROM main.exam_labs.lab3_raw_events
WHERE try_parse_json(raw_json) IS NOT NULL;

CREATE OR REPLACE TABLE main.exam_labs.lab3_quarantine AS
SELECT event_id, raw_json
FROM main.exam_labs.lab3_raw_events
WHERE try_parse_json(raw_json) IS NULL;

SELECT * FROM main.exam_labs.lab3_good_events ORDER BY event_id;
SELECT * FROM main.exam_labs.lab3_quarantine ORDER BY event_id;
```

**Steps:**

1. Run the first Python block to write `orders_1.csv` and `orders_2.csv`.
2. Run the second Python block to start Auto Loader and load the first two files into `lab3_orders`.
3. Run the verification SQL and confirm the city for order 1 is `Toronto, ON` as one value.
4. Run the fourth Python block to add `orders_3.csv` and restart the stream with the same checkpoint.
5. Query `lab3_orders` again and confirm it now holds 5 rows with no duplicates.
6. Run the VARIANT SQL block and confirm the good table holds 3 rows and the quarantine table holds 1 row.

**What to observe and verify:** The city value `Toronto, ON` stays intact because the CSV reader honours quotes, and the row count after the second run is 5 rather than 9, which proves the checkpoint prevented a re-scan of the first two files. The quarantine table holds exactly event 3, the invalid JSON row, while the good table holds the three valid rows. Check the schema location folder to see the inferred schema that Auto Loader stored.

**Exam link:** Data Ingestion and Acquisition (12%) for Auto Loader, incremental progress, and checkpoint behaviour, and Developing Code in Python and SQL (23%) for CSV options and VARIANT handling with `try_parse_json`. This lab directly practises the traps on Auto Loader re-scan versus incremental progress, CSV split versus quote rules, and `parse_json` versus `try_parse_json`.

**Troubleshooting:** If Auto Loader reports that the source path does not exist, confirm the first Python block ran and the files are listed under `/tmp/exam_labs/autoloader_in` before starting the stream. If the second run duplicates rows, stop and check that the checkpoint path in the second run is exactly the same as in the first run, because a new checkpoint path starts a fresh stream. If `try_parse_json` is not recognised, confirm the cluster is on Databricks Runtime 15.4 LTS or later, because VARIANT support and `try_parse_json` need a recent runtime.

## Lab 4 — Windows and Modeling: lag and rank, Semi-Additive Snapshot Balances, SCD Type 2 Join, and a Metric View

**Goal:** Practise window functions, prove that a balance must not be summed across time, build an SCD Type 2 effective-dated join, and centralise a measure in a metric view.

**Time:** 40 minutes

**Prerequisites:** A SQL notebook or the SQL editor, permission to create tables and views in `main.exam_labs`, and the base schema created at the top of this guide. No pipeline or cluster change is needed.

**Code:** Run the following SQL blocks in order.

```sql
-- Daily account balance snapshots: one row per account per day.
CREATE OR REPLACE TABLE main.exam_labs.lab4_balances AS
SELECT * FROM VALUES
    (101, DATE '2026-12-01', 1000.00),
    (101, DATE '2026-12-02', 1200.00),
    (101, DATE '2026-12-03', 1100.00),
    (102, DATE '2026-12-01', 500.00),
    (102, DATE '2026-12-02', 700.00),
    (102, DATE '2026-12-03', 700.00)
AS t(account_id, snapshot_date, balance);

-- Window functions: lag for the previous balance, rank for the largest balance.
SELECT
    account_id,
    snapshot_date,
    balance,
    lag(balance) OVER (PARTITION BY account_id ORDER BY snapshot_date) AS prev_balance,
    balance - lag(balance) OVER (PARTITION BY account_id ORDER BY snapshot_date) AS daily_change,
    rank() OVER (PARTITION BY account_id ORDER BY balance DESC) AS balance_rank,
    dense_rank() OVER (PARTITION BY account_id ORDER BY balance DESC) AS balance_dense_rank
FROM main.exam_labs.lab4_balances
ORDER BY account_id, snapshot_date;

-- Semi-additive trap: summing balances across days double-counts the money.
SELECT SUM(balance) AS wrong_total_balance FROM main.exam_labs.lab4_balances;

-- Correct semi-additive pattern: take only the latest snapshot per account.
SELECT SUM(balance) AS correct_total_balance
FROM (
    SELECT
        account_id,
        balance,
        row_number() OVER (PARTITION BY account_id ORDER BY snapshot_date DESC) AS rn
    FROM main.exam_labs.lab4_balances
) latest
WHERE rn = 1;
```

```sql
-- SCD Type 2 dimension: each row is valid for a date range.
CREATE OR REPLACE TABLE main.exam_labs.lab4_customers_scd2 AS
SELECT * FROM VALUES
    (1, 'Asha Patel', 'Ontario', DATE '2026-01-01', DATE '2026-11-30'),
    (1, 'Asha Patel', 'Quebec', DATE '2026-12-01', DATE '9999-12-31'),
    (2, 'Ben Lee', 'Ontario', DATE '2026-01-01', DATE '9999-12-31')
AS t(customer_id, full_name, region, valid_from, valid_to);

-- Fact table with transaction dates that fall in different SCD Type 2 periods.
CREATE OR REPLACE TABLE main.exam_labs.lab4_orders AS
SELECT * FROM VALUES
    (1001, 1, DATE '2026-10-15', 120.50),
    (1002, 1, DATE '2026-12-05', 210.00),
    (1003, 2, DATE '2026-12-05', 85.00)
AS t(order_id, customer_id, order_date, amount);

-- Effective-dated join: match the order date to the dimension row valid then.
SELECT
    o.order_id,
    o.order_date,
    c.full_name,
    c.region AS region_at_order_time,
    o.amount
FROM main.exam_labs.lab4_orders o
JOIN main.exam_labs.lab4_customers_scd2 c
    ON o.customer_id = c.customer_id
    AND o.order_date >= c.valid_from
    AND o.order_date <= c.valid_to
ORDER BY o.order_id;
```

```sql
-- Metric view: one central definition of total revenue by region and date.
CREATE OR REPLACE METRIC VIEW main.exam_labs.lab4_revenue_metrics (
    DIMENSIONS order_date, region_at_order_time,
    MEASURES total_revenue AS SUM(amount), order_count AS COUNT(*)
) AS
SELECT
    o.order_date,
    c.region AS region_at_order_time,
    o.amount
FROM main.exam_labs.lab4_orders o
JOIN main.exam_labs.lab4_customers_scd2 c
    ON o.customer_id = c.customer_id
    AND o.order_date >= c.valid_from
    AND o.order_date <= c.valid_to;

-- Query the metric view through its measures.
SELECT order_date, region_at_order_time, total_revenue, order_count
FROM main.exam_labs.lab4_revenue_metrics
ORDER BY order_date, region_at_order_time;
```

**Steps:**

1. Create the balance snapshot table and run the window function query.
2. Compare the `rank` and `dense_rank` columns for account 102, where two days share the same balance of 700.00.
3. Run the wrong `SUM(balance)` query, then run the latest-snapshot query, and record both totals.
4. Create the SCD Type 2 dimension and the orders fact table.
5. Run the effective-dated join and confirm order 1001 shows Ontario while order 1002 shows Quebec for the same customer.
6. Create the metric view and query it by date and region.

**What to observe and verify:** The `lag` column is NULL on the first row per account because there is no previous snapshot, and the daily change is NULL on that row as well. For account 102, `rank` returns 1, 1, and 3 for the three balances, while `dense_rank` returns 1, 1, and 2, which shows the gap behaviour. The wrong balance total is 5200.00, while the correct latest-snapshot total is 1800.00, which is the sum of 1100.00 for account 101 and 700.00 for account 102. The SCD Type 2 join returns Ontario for the October order and Quebec for the December order, proving the join used the date range and not just the current region.

**Exam link:** Data Manipulation (12%) for window functions and joins, Data Modeling (5%) for snapshot facts, semi-additive measures, SCD Type 2, and metric views, and Data Governance (5%) for centralising a measure in one governed definition. This lab directly practises the traps on `lag`, `rank` versus `dense_rank`, semi-additive summing, and SCD Type 1 versus SCD Type 2.

**Troubleshooting:** If the `lag` result looks shuffled, check that the window includes both PARTITION BY `account_id` and ORDER BY `snapshot_date`, because a window without ORDER BY has no defined previous row. If the SCD Type 2 join returns no rows, check the date ranges, because an order date outside every `valid_from` to `valid_to` range matches nothing. If the metric view creation fails, confirm the cluster runtime supports metric views and that the DIMENSIONS and MEASURES names match columns in the SELECT, because a measure name that does not exist in the query is rejected.

## Lab 5 — Deploy and Monitor: DABs Project Structure, Jobs Repair with a Parameter Override, and System Tables

**Goal:** Build a Declarative Automation Bundle, validate and deploy it, repair a failed job run with a parameter override, and answer audit and cost questions from system tables.

**Time:** 45 minutes

**Prerequisites:** A workspace with Databricks CLI version 0.205 or later installed on your local machine, a service principal or user with permission to create jobs and bundles in the target workspace, and permission to query `system.access.audit`, `system.billing.usage`, and `system.query.history`. The Lab 1 pipeline tables are useful but not required for this lab.

**Code:** Create a local project folder named `lab5-bundle` with the following structure and files. The job runs the Lab 4 window query as a SQL task, with a date parameter that the repair step will override.

```
lab5-bundle/
  databricks.yml
  src/
    lab5_daily_report.sql
```

`databricks.yml`:

```yaml
# yaml-language-server: $schema=https://github.com/databricks/cli/releases/download/v0.205.0/bundle.schema.json
bundle:
  name: lab5-daily-report

variables:
  catalog:
    default: main
  schema:
    default: exam_labs

resources:
  jobs:
    lab5_daily_report:
      name: lab5-daily-report
      tasks:
        - task_key: daily_report
          sql_task:
            query:
              file_path: ../src/lab5_daily_report.sql
          job_cluster_key: lab5_cluster
      job_clusters:
        - job_cluster_key: lab5_cluster
          new_cluster:
            spark_version: 15.4.x-scala2.12
            node_type_id: Standard_DS3_v2
            num_workers: 0
            single_user_name: "{{workspace.current_user.userName}}"
      parameters:
        - name: report_date
          default: "2026-12-03"
```

`src/lab5_daily_report.sql`:

```sql
-- Daily report: latest balance per account as of the report_date parameter.
-- The parameter is passed by the job; change it on a repair run to re-run
-- the report for a different date without editing the job.
SELECT
    account_id,
    balance AS latest_balance
FROM (
    SELECT
        account_id,
        balance,
        row_number() OVER (PARTITION BY account_id ORDER BY snapshot_date DESC) AS rn
    FROM main.exam_labs.lab4_balances
    WHERE snapshot_date <= DATE '{{job.parameters.report_date}}'
) latest
WHERE rn = 1
ORDER BY account_id;
```

System table queries for monitoring, run in the SQL editor:

```sql
-- Audit: who ran what in the last 7 days, most recent first.
SELECT
    event_time,
    user_identity.email AS user_email,
    service_name,
    action_name
FROM system.access.audit
WHERE event_time >= current_timestamp() - INTERVAL 7 DAYS
ORDER BY event_time DESC
LIMIT 20;

-- Billing: usage cost by SKU for the current month, highest first.
SELECT
    usage_date,
    sku_name,
    SUM(usage_quantity) AS total_usage,
    SUM(usage_quantity * list_price) AS estimated_cost
FROM system.billing.usage
WHERE usage_date >= date_trunc('month', current_date())
GROUP BY usage_date, sku_name
ORDER BY estimated_cost DESC
LIMIT 20;

-- Query history: slowest queries in the last 24 hours.
SELECT
    statement_id,
    user_name,
    start_time,
    total_duration_ms,
    execution_status,
    LEFT(statement_text, 120) AS statement_preview
FROM system.query.history
WHERE start_time >= current_timestamp() - INTERVAL 24 HOURS
ORDER BY total_duration_ms DESC
LIMIT 20;
```

**Steps:**

1. Create the `lab5-bundle` folder and the two files above on your local machine.
2. From inside `lab5-bundle`, run `databricks bundle validate` and fix any error it reports.
3. Run `databricks bundle deploy` and confirm the job `lab5-daily-report` appears in Workflows, then Jobs.
4. Run the job once from the UI and confirm it succeeds with the default `report_date` of 2026-12-03.
5. Edit the SQL file locally to introduce a deliberate error, for example by changing the table name to `lab4_balances_missing`, then run `databricks bundle deploy` and run the job again so it fails.
6. Restore the correct table name, run `databricks bundle deploy` again, then open the failed run in the Jobs UI, click Repair run, change the `report_date` parameter to `2026-12-02`, and start the repair.
7. Run the three system table queries above and record what each one answers.

**What to observe and verify:** The `bundle validate` step passes before any resource is created, and the deployed job appears with the parameter `report_date` set to 2026-12-03. The repair run re-runs only the failed task and uses the overridden date of 2026-12-02, so its result reflects balances as of that date rather than the original date. The audit query shows the deploy and run actions with your user identity, the billing query shows usage by SKU for the current month, and the query history shows the failed statement with its error status and duration.

**Exam link:** Debugging and Deploying (10%) for DABs, bundle validate versus bundle run, and Jobs repair with a parameter override, Monitoring and Alerting (10%) for system tables and query history, and Security and Compliance (8%) for the audit table and service principal use. This lab directly practises the traps on `bundle validate` versus `bundle run`, `databricks.yml` root, repair run parameter override, personal token versus service principal, and system tables for audit versus billing versus query history.

**Troubleshooting:** If `databricks bundle validate` reports that it cannot find the bundle, confirm you are running the command from inside the `lab5-bundle` folder, because the CLI looks for `databricks.yml` in the current directory and its parents. If the deploy fails with a permission error, confirm the identity running the CLI has permission to create jobs in the target workspace, and prefer a service principal over a personal token for a shared deployment. If a system table query returns no rows, check that system tables are enabled for the workspace and that the time filter covers the period, because a 24-hour filter returns nothing when no query ran in that window. If the repair run still uses the old date, confirm the override was entered on the repair screen and not only in the job definition, because a repair override applies to that repair run alone.

---

*All content in this guide is original and written for study purposes. It does not reproduce exam questions.*
