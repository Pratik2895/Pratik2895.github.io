# Databricks Certified Data Engineer Professional — Study Guide

**Based on the October 9, 2026 exam guide.**

**Unofficial, original study material. Not affiliated with, endorsed by, or sponsored by Databricks, Inc. Not exam dumps — all practice questions are original, written from the published exam guide.**

Live site: enable GitHub Pages on this repository (Settings → Pages → Deploy from branch, root folder). The site is `index.html` — a single-file static page, no build step.

## Exam at a Glance — Current Version (published 9 October 2026)

| Item | Detail |
|---|---|
| Exam | Databricks Certified Data Engineer Professional |
| Questions | 60 scored multiple-choice, plus unscored items you won't be told about |
| Time | 120 minutes (~2 min / question) |
| Fee | USD 200, plus applicable taxes |
| Languages | English only (per Oct 9, 2026 exam guide PDF; recheck before booking) |
| Delivery | Online proctored (Kryterion / Webassessor) or test centre |
| Validity | 2 years; recertification = retake the current live exam |
| Prerequisite | None formally required; 1+ year hands-on experience recommended |

> Check the official exam guide again two weeks before your exam, as Databricks recommends. The guide and the certification web page have disagreed in the past on section count / weights — this guide follows the **9 Oct 2026 exam guide PDF (9 sections)**.

## Weightage — Where the Marks Are

Source: [Databricks Certified Data Engineer Professional — Exam Guide, 9 Oct 2026 (PDF)](https://www.databricks.com/sites/default/files/2026-10/Databricks-Certified-Data-Engineer-Professional-Exam-Guide-9-Oct-2026.pdf)

**Question counts are approximate.** The ~Qs column is derived from the percentages against 60 scored questions — percentages do not guarantee exact domain counts in every exam form.

| # | Section | Weight | ~Qs / 60 |
|---|---|---|---|
| 1 | Developing Code for Data Processing using Python and SQL | 23% | ~14 |
| 2 | Cost & Performance Optimization | 15% | ~9 |
| 3 | Data Ingestion & Acquisition | 12% | ~7 |
| 4 | Data Manipulation | 12% | ~7 |
| 5 | Monitoring and Alerting | 10% | ~6 |
| 6 | Debugging and Deploying | 10% | ~6 |
| 7 | Ensuring Data Security and Compliance | 8% | ~5 |
| 8 | Data Governance | 5% | ~3 |
| 9 | Data Modeling | 5% | ~3 |

**Top 4 sections = 62% of the exam.** Code (23%) + Cost/Performance (15%) + Ingestion (12%) + Manipulation (12%). If you are short on time, protect those four first. Breadth still matters — the three smallest sections are 18% combined, enough to fail on if ignored.

## How This Site Works — Self-Contained

**You do not need to go anywhere else to prepare for this exam.** Everything required is in this site: full notes for all 9 domains (`domain-notes.md`, also inside `index.html`), a 14-day plan, 60 original practice questions, a timed 60-question mock, 5 hands-on labs, a 50-trap list, a 92-term glossary, a per-domain cheat sheet, and an exam-day checklist. External links in `resources.md` are **optional further reading only** — no section in this site says "read the docs to learn this" without also explaining it here.

## Files in This Repo

- `index.html` — the full study site (open it locally or via GitHub Pages): exam facts, weightage bars, 14-day plan, full domain notes (900+ words per domain), glossary, 50 traps, syntax quick-reference, lab summaries, and the full 60-question mock with revealable answers
- `domain-notes.md` — full notes, 1,500+ words per domain (18,872 words total)
- `glossary.md` — 92 terms, alphabetical, exam-context definitions
- `traps.md` — 50 common traps, grouped by domain
- `labs.md` — 5 hands-on labs with complete runnable code (inline sample data, no external files)
- `14-day-plan.md` — day-by-day 14-day plan, 2–3 hrs/day, mocks on Days 7, 12, 14, with daily checklists
- `practice-questions.md` — 60 original scenario-style practice questions, with answers + explanations
- `mock-exam.md` — the same 60 questions in exam-mixed order, timed 120 min, with answer key + scoring guide + domain tracker
- `cheat-sheet.md` — per-domain cheat sheet: Delta, Spark, Lakeflow, Unity Catalog, DABs, exact syntax
- `exam-day.md` — Kryterion check-in, dual-camera setup, ID, reschedule rule
- `resources.md` — optional further reading: official guide, Academy, Udemy picks

## The 9 Domains in One Paragraph Each

### 1. Developing Code for Data Processing using Python and SQL — 23%
Build, test and package pipelines. Python project structure for Declarative Automation Bundles (DABs), UDFs (Python, SQL, pandas / Unity Catalog functions), streaming with Lakeflow Declarative Pipelines, Auto Loader, AUTO CDC (SCD Type 1 / 2), Lakeflow Jobs control flow (task dependencies, run-if conditions, parameter overrides), compute choices (serverless vs Jobs compute vs all-purpose), unit testing with pure DataFrame-to-DataFrame functions and `DataFrame.transform`. This is the biggest section — and the most code-heavy. Know when to use a streaming table vs a materialized view vs a plain Delta table.

### 2. Cost & Performance Optimization — 15%
Delta optimisation for an access pattern, and reading a query profile. Liquid clustering (`CLUSTER BY AUTO`, predictive optimization) vs partitioning vs Z-order — they are alternatives, not to be combined on one table. Deletion vectors, change data feed, OPTIMIZE / VACUUM (VACUUM deletes unused files, it does *not* compact live data), Photon, caching, broadcast joins, AQE skew-join handling, reading the physical plan / shuffle bytes. Managed Unity Catalog tables + predictive optimization select maintenance from workload signals.

### 3. Data Ingestion & Acquisition — 12%
Pick the ingestion route for a source: files (Auto Loader `cloudFiles` / Lakeflow `read_files`, incremental with stored progress), message buses (Kafka, Kinesis, Pub/Sub), database CDC via Lakeflow Connect (SQL Server, MySQL, PostgreSQL) and AUTO CDC, binaryFile for raw binary, CSV quote/escape handling, schema inference / rescue (`rescuedDataColumn`), Lakehouse Federation (Unity Catalog connection + foreign catalog, no full copy) and Delta Sharing / Open Sharing / Clean Rooms. Sharing and Federation now sit inside this section, not as a separate section.

### 4. Data Manipulation — 12%
Transformations in SQL and PySpark at scale. Window functions (`lag`, `rank` vs `dense_rank`, ROWS vs RANGE frames), joins at scale (broadcast small dimension, skew), `VARIANT` type with `parse_json` (strict, fails on bad JSON) vs `try_parse_json` (returns NULL, route to a reject/quarantine path), `ai_query` / AI functions, data-quality expectations in Lakeflow Declarative Pipelines (drop / quarantine / fail bad rows), and what an expectation does to a bad row.

### 5. Monitoring and Alerting — 10%
Know which surface answers which question: system tables (`system.access.audit` for who accessed what, `system.billing.usage` for cost, query history), pipeline event logs, Jobs UI / REST API / CLI / SDK, Lakehouse alerts, and the Jobs API. Don't confuse a jobs list with query history, or table comments with a performance log.

### 6. Debugging and Deploying — 10%
Diagnose a failure from evidence: Spark UI, cluster logs, query profile, executor vs driver memory (executor OOM is not fixed by more driver memory). Repair runs with parameter overrides. Deploy with DABs: `databricks.yml` at the project root, `databricks bundle validate` (read-only preflight, catches invalid references without deploying), `databricks bundle deploy`, Git folders, service principals for CI (not a personal token), versioned wheels for reusable code, and resolving dependency conflicts before deployment.

### 7. Ensuring Data Security and Compliance — 8%
Least privilege, ABAC with governed tags, column masking, PII handling, right-to-erasure deletes (Delta `DELETE` / GDPR erasure, not just filtering in a view), ownership separated from read access, and Unity Catalog audit. Know the difference between a tag (classification) and a comment (human explanation), and between masking and row filtering.

### 8. Data Governance — 5%
Tags, comments, permission inheritance (schema-level grants inherited by child objects including future objects), ownership, and discoverability. Small section, quick wins: comments explain meaning, governed tags enable consistent searchable classification and policy automation.

### 9. Data Modeling — 5%
Table layout for large tables and access patterns, dimensional models, conformed dimensions, semi-additive measures (balances sum across accounts, not across daily snapshots — use end-of-period aggregation), SCD Type 2 effective-dated joins (join the version whose interval contains the event date), materialized views and metric views, and star-schema design.

## 14-Day Plan (Summary)

2–3 hours/day. Mocks on Day 7, Day 12, Day 14. See `14-day-plan.md` for the full day-by-day version.

| Days | Focus |
|---|---|
| 1–3 | Developing Code (23%) — Lakeflow Pipelines, AUTO CDC, Jobs, UDFs, testing |
| 4 | Cost & Performance (15%) — liquid clustering, OPTIMIZE/VACUUM, query profile, AQE |
| 5 | Ingestion (12%) + Manipulation (12%) — Auto Loader, Lakeflow Connect, VARIANT, windows |
| 6 | Monitoring (10%) + Debugging/Deploying (10%) — system tables, DABs, Git folders, repairs |
| 7 | **Mock 1 (60Q, timed 120 min)** — review every explanation, log weak domains |
| 8 | Security (8%) + Governance (5%) + Modeling (5%) — ABAC, masking, erasure, SCD, metric views |
| 9–10 | Weak-domain deep dive from Mock 1 + hands-on labs in a workspace |
| 11 | Second pass: code snippets from `cheat-sheet.md` from memory, no docs |
| 12 | **Mock 2 (60Q, timed)** — target 75%+ on a fresh set |
| 13 | Light review only: traps, formulas, exam-day checklist. No new topics. |
| 14 | **Mock 3 / final review (morning) + exam-day setup check** — system check, dual-camera test, ID ready |

## Common Traps

- **VACUUM ≠ OPTIMIZE.** VACUUM removes unused files; OPTIMIZE compacts live files. VACUUM too aggressively breaks time travel.
- **ZORDER + liquid clustering are alternatives.** Don't set both on one table. `CLUSTER BY AUTO` + predictive optimization is the managed-table path.
- **Partitioning by high-cardinality ID** creates many small files. Prefer liquid clustering for changing filter patterns.
- **`parse_json` fails on malformed JSON; `try_parse_json` returns NULL.** Quarantine the NULLs, don't silently drop them.
- **Driver memory does not fix executor OOM.** Look at executor logs, partition / aggregation state size first.
- **A jobs list is not query history.** Slow SQL → query history + query profile.
- **A table comment is not a performance log, and a tag is not a comment.** Comments explain meaning; tags classify.
- **SCD Type 1 = latest state only. SCD Type 2 = history, join on effective interval.**
- **`rank` leaves a gap after ties; `dense_rank` does not.**
- **A second camera is mandatory online from 1 Dec 2026.** See `exam-day.md` — or book a test centre instead.

## Disclaimer

This is independent, unofficial preparation material. All practice questions are original and written from the publicly available exam guide and Databricks documentation. They do not reproduce real exam content. Databricks, Delta Lake, Lakeflow, Unity Catalog and related names are trademarks of Databricks, Inc. Verify the current exam guide on Databricks' site before booking — Databricks can change the exam, and the guide is the authority.
