# 14-Day Study Plan — Databricks Certified Data Engineer Professional

**Exam:** 60 scored MCQs, 120 minutes, USD 200, English only, 9 Oct 2026 version.
**Pace:** 2–3 hours/day. **Mocks:** Day 7, Day 12, Day 14 (timed, 120 min, one sitting, no notes/docs).
**Assumption:** you already hold the Associate and work in Databricks daily. This plan is not beginner theory — it's gap-closing + exam technique.

> Rule: after every study block, write the key code / command from memory once. If you can't, you don't know it yet.

## Week 1 — Learn the Heavy Domains

### Day 1 — Developing Code (23%), Part 1: Pipelines
- Read: official exam guide objectives for Section 1; Databricks docs on Lakeflow Declarative Pipelines (streaming tables vs materialized views vs Delta tables).
- Learn: when each pipeline type fits; expectations (drop / quarantine / fail); Auto Loader `cloudFiles` + `read_files` incremental progress.
- Do: build a bronze → silver → gold pipeline in a workspace (or on paper, end-to-end, with expectations on silver).
- Flashcards: streaming table vs materialized view; AUTO CDC SCD 1 vs SCD 2.

### Day 2 — Developing Code (23%), Part 2: Jobs, UDFs, Testing
- Lakeflow Jobs: task dependencies, run-if conditions, parameter overrides, repair runs.
- Compute: serverless vs Jobs compute vs all-purpose — when scheduled ETL must *not* depend on a shared interactive cluster.
- UDFs: Python / SQL / pandas UDFs, Unity Catalog functions, `dbutils.widgets` vs job parameters.
- Testing: pure DataFrame-to-DataFrame functions + `DataFrame.transform`, wheel packaging, `databricks bundle validate`.
- Do: convert one notebook's logic into a packaged function + a wheel, and a Jobs DAG with a dependency.

### Day 3 — Developing Code (23%), Part 3: Streaming & CDC
- Structured Streaming: watermarks (state eviction for late windows), checkpoints, output modes (append / update / complete), triggers.
- AUTO CDC: ordered change events, SCD Type 1 upsert latest-only, SCD Type 2 history.
- Lakeflow Connect CDC from SQL Server / MySQL / PostgreSQL.
- Do: 10 practice questions on this section (see `practice-questions.md` Q1–Q7). Log every miss by sub-topic.

### Day 4 — Cost & Performance Optimization (15%)
- Liquid clustering: `CLUSTER BY AUTO`, predictive optimization on Unity Catalog managed tables, vs partitioning vs Z-order (alternatives, not combined).
- Delta maintenance: OPTIMIZE (compaction), VACUUM (unused-file removal + time-travel risk), deletion vectors, change data feed.
- Joins at scale: broadcast small dimension, AQE skew-join handling, reading the query profile (shuffle bytes, scan / pruning metrics).
- Do: take a slow query, read its profile on paper — what would you change first? Practice Q8–Q12.

### Day 5 — Ingestion (12%) + Manipulation (12%)
- Ingestion: Auto Loader, Kafka / Kinesis / Pub/Sub, binaryFile, CSV quote/escape, schema inference + rescued data column, Lakehouse Federation (connection + foreign catalog), Delta Sharing / Clean Rooms.
- Manipulation: window functions (`lag`, `rank` vs `dense_rank`, ROWS vs RANGE), `VARIANT` + `parse_json` vs `try_parse_json` + quarantine path, `ai_query`, expectations.
- Do: write from memory — a `lag` query, a `rank` query, a `try_parse_json` + reject-path query. Practice Q13–Q20.

### Day 6 — Monitoring (10%) + Debugging & Deploying (10%)
- Monitoring: system tables — `system.access.audit`, `system.billing.usage`, query history; pipeline event logs; Jobs API / CLI / SDK; Lakehouse alerts.
- Debugging: Spark UI, executor vs driver memory, cluster logs, query profile.
- Deploying: DABs — `databricks.yml` root, `bundle validate` (read-only preflight), `bundle deploy`, Git folders, service principal for CI, dependency-conflict resolution.
- Do: practice Q21–Q26. Rehearse the DABs commands from `cheat-sheet.md` without looking.

### Day 7 — Mock 1 (Timed)
- **60 questions, 120 minutes, one sitting, no notes, no docs.** Use a fresh Udemy mock set (Bronze 2 Gold / Derar practice) — not questions you've already seen.
- Score it. Log every miss in a table: Domain | Sub-topic | Why I missed it (knowledge / trap / misread).
- Rest of the day: review *every* explanation, including questions you got right by guessing.
- Target: don't worry about the score yet — the log is the deliverable.

## Week 2 — Close Gaps, Then Simulate

### Day 8 — Security (8%) + Governance (5%) + Modeling (5%)
- Security: least privilege, ABAC with governed tags, column masking, PII, right-to-erasure (Delta `DELETE`, not a view filter), ownership vs read access.
- Governance: comments (meaning) vs tags (classification), permission inheritance from schema level.
- Modeling: conformed dimensions, semi-additive measures (end-of-period, don't sum snapshots over time), SCD Type 2 effective-dated joins, materialized + metric views, star schema.
- Do: practice Q27–Q30. These three sections are only 18% combined — 2 hours here is enough if you know the distinctions.

### Day 9 — Weak-Domain Deep Dive #1
- Take your Mock 1 log. Spend the whole session on your two weakest domains only.
- Re-read the official docs for those sub-topics (see `resources.md`). Re-do the missed questions from memory, explaining *why* each distractor is wrong out loud.
- Hands-on: reproduce one weak concept in a workspace if you have access (e.g. liquid clustering vs partitioning, or an expectation that quarantines).

### Day 10 — Weak-Domain Deep Dive #2 + Code Recall
- Second-weakest domains + any sub-topic you missed twice.
- Code recall drill (no docs, 45 min): write from memory — Lakeflow pipeline with expectation, AUTO CDC SCD 1, `CLUSTER BY AUTO`, OPTIMIZE/VACUUM, `try_parse_json` quarantine, DABs validate/deploy, system-table audit query, window `lag`/`rank`.
- Check against `cheat-sheet.md`. Anything you couldn't write goes on a one-page "last-night" list.

### Day 11 — Traps & Exam Technique
- Re-read the "Common Traps" section in `README.md` / `index.html`.
- Practice technique: 2 min/question, flag and move on, don't change an answer unless you can name *why* the first choice was wrong, eliminate two distractors before choosing.
- Do 20 mixed questions from `practice-questions.md` again, timed at 40 minutes.
- Prepare your exam-day setup (see `exam-day.md`): run the Kryterion system check, test the dual-camera pairing, pick your stand/tripod spot.

### Day 12 — Mock 2 (Timed)
- **60 fresh questions, 120 minutes, timed, exam conditions.**
- Target: 75%+ on a fresh set. Databricks doesn't publish a passing score — treat 75% as your readiness bar.
- Review the same way as Day 7. If a domain is still <60%, that's your Day 13 focus — nothing else.

### Day 13 — Light Review Only
- No new topics. Seriously.
- Morning: your "last-night" list + Mock 2 misses, 90 min max.
- Afternoon: cheat sheet once through, exam-day checklist, charge devices, confirm ID, confirm exam time/timezone, confirm test-centre vs online choice.
- Evening: stop studying by 8pm. Sleep matters more than one more chapter now.

### Day 14 — Final Mock / Exam Day
- If your exam is later in the day / tomorrow: **Mock 3 in the morning (or a 30-question timed set), then stop.** Review misses for 30 min, then rest.
- If today *is* exam day: no mock. Do the exam-day checklist in `exam-day.md`, start check-in early (Kryterion check-in takes time, especially the second-camera pairing), and go in calm.
- Reschedule rule: online exams must be rescheduled **more than 24 hours ahead** — a setup problem on the day can cost you the sitting.

## Daily Checklist (copy this)

- [ ] 2–3 hrs, one domain only (except mock days)
- [ ] Wrote at least one code snippet / command from memory
- [ ] Logged misses by domain + sub-topic
- [ ] No new topics after Day 12
