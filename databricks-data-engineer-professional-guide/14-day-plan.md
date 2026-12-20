# 14-Day Study Plan — Databricks Certified Data Engineer Professional

**Exam:** 60 scored MCQs, 120 minutes, USD 200, English only, 9 Oct 2026 version.
**Pace:** 2–3 hours/day. **Mocks:** Day 7, Day 12, Day 14 (timed, 120 min, one sitting, no notes/docs).
**Assumption:** you already hold the Associate and work in Databricks daily. This plan is gap-closing + exam technique, not beginner theory.
**Everything you need is in this site** — each day names the exact file and section to read here. External links in `resources.md` are optional further reading only.

> Rule: after every study block, write the key code / command from memory once. If you can't, you don't know it yet.

## Week 1 — Learn the Heavy Domains

### Day 1 — Developing Code (23%), Part 1: Pipelines
- **Read in this site:** `domain-notes.md` §1.1–1.3 (Lakeflow Declarative Pipelines, streaming table vs materialized view vs Delta table, expectations) and `index.html` §1.
- **Exact topics:** streaming table (incremental, append-only) vs materialized view (full refresh, queryable) vs plain Delta table (UPDATE/DELETE/MERGE); expectations — fail / drop / quarantine / warn; Auto Loader `cloudFiles` + `read_files` incremental progress + checkpoint.
- **Hands-on:** Lab 1 in `labs.md` (Bronze → Silver → Gold pipeline with an expectation that quarantines bad rows). If no workspace, write the pipeline on paper end-to-end.
- **Practice:** `practice-questions.md` Q1, Q2, Q31, Q32.
- **Checklist:** - [ ] Can state when to use streaming table vs materialized view vs Delta table, from memory - [ ] Wrote a pipeline with an expectation from memory - [ ] Logged misses by sub-topic

### Day 2 — Developing Code (23%), Part 2: Jobs, UDFs, Testing
- **Read in this site:** `domain-notes.md` §1.4–1.6 (Lakeflow Jobs, UDFs, testing/packaging) and `cheat-sheet.md` §1.
- **Exact topics:** Jobs task dependencies, `run_if`, parameter overrides, repair runs; serverless vs Jobs compute vs all-purpose — scheduled ETL must *not* depend on a shared interactive cluster; UDFs — SQL vs Python vs pandas vs Unity Catalog functions; `dbutils.widgets` vs job parameters; pure DataFrame-to-DataFrame functions + `DataFrame.transform`; versioned wheels.
- **Hands-on:** convert one notebook's logic into a packaged function + a wheel; sketch a Jobs DAG with a dependency and a repair path.
- **Practice:** Q4, Q5, Q6, Q33, Q34, Q35.
- **Checklist:** - [ ] Can explain widgets vs job parameters - [ ] Wrote a pure transform + wheel plan from memory - [ ] Logged misses by sub-topic

### Day 3 — Developing Code (23%), Part 3: Streaming & CDC
- **Read in this site:** `domain-notes.md` §1.7–1.8 (Structured Streaming, AUTO CDC) and `glossary.md` (watermark, checkpoint, AUTO CDC, SCD).
- **Exact topics:** watermarks (state eviction for late windows), checkpoints (exactly-once progress), output modes append / update / complete, triggers; AUTO CDC — ordered change events, SCD Type 1 upsert latest-only, SCD Type 2 history; Lakeflow Connect CDC from SQL Server / MySQL / PostgreSQL.
- **Hands-on:** Lab 1, Part 2 (AUTO CDC SCD1) in `labs.md`.
- **Practice:** Q3, Q7, Q36, Q37. Log every miss by sub-topic.
- **Checklist:** - [ ] Can state append vs update vs complete - [ ] Can state SCD1 vs SCD2 and when each fits - [ ] Logged misses by sub-topic

### Day 4 — Cost & Performance Optimization (15%)
- **Read in this site:** `domain-notes.md` §2 (all of it) and `cheat-sheet.md` §2.
- **Exact topics:** liquid clustering `CLUSTER BY AUTO` + predictive optimization on Unity Catalog managed tables, vs partitioning vs Z-order (alternatives, never combined); OPTIMIZE (compaction) vs VACUUM (unused-file removal + time-travel risk, 168h default); deletion vectors; change data feed; Photon; caching (small, reused side); broadcast joins; AQE skew-join handling; reading the query profile (shuffle bytes, scan/pruning, spill).
- **Hands-on:** Lab 2 in `labs.md` (tiny-file table, OPTIMIZE, query-profile comparison, CLUSTER BY AUTO vs partitioning).
- **Practice:** Q8–Q12, Q38–Q41.
- **Checklist:** - [ ] Wrote OPTIMIZE / VACUUM / CLUSTER BY AUTO from memory - [ ] Can explain why VACUUM alone never fixes tiny files - [ ] Logged misses by sub-topic

### Day 5 — Ingestion (12%) + Manipulation (12%)
- **Read in this site:** `domain-notes.md` §3 and §4, and `cheat-sheet.md` §3–4.
- **Exact topics:** Ingestion — Auto Loader, Kafka / Kinesis / Pub/Sub (offsets, exactly-once), binaryFile, CSV quote/escape, schema inference + rescued data column, Lakehouse Federation (connection + foreign catalog), Delta Sharing / Clean Rooms. Manipulation — window functions (`lag`, `lead`, `rank` vs `dense_rank`, `ntile`, ROWS vs RANGE), `VARIANT` + `parse_json` vs `try_parse_json` + quarantine path, `ai_query`, expectations.
- **Hands-on:** Lab 3 in `labs.md` (Auto Loader incremental read, CSV quotes, VARIANT quarantine) and Lab 4, Part 1 (windows).
- **Practice:** Q13–Q20, Q42–Q47.
- **Checklist:** - [ ] Wrote a `lag` query, a `rank` query, and a `try_parse_json` + reject-path query from memory - [ ] Can state Federation vs copy - [ ] Logged misses by sub-topic

### Day 6 — Monitoring (10%) + Debugging & Deploying (10%)
- **Read in this site:** `domain-notes.md` §5 and §6, and `cheat-sheet.md` §5–6.
- **Exact topics:** Monitoring — system tables `system.access.audit` (who), `system.billing.usage` (cost), query history; pipeline event logs; Jobs API / CLI / SDK; Lakehouse alerts. Debugging — Spark UI, executor vs driver memory, cluster logs, query profile. Deploying — DABs: `databricks.yml` root, `bundle validate` (read-only preflight), `bundle deploy`, Git folders, service principal for CI, dependency-conflict resolution, repair runs with parameter overrides.
- **Hands-on:** Lab 5 in `labs.md` (DABs validate/deploy, Jobs repair, system-table queries).
- **Practice:** Q21–Q26, Q48–Q53.
- **Checklist:** - [ ] Rehearsed `bundle validate / deploy / run` without looking - [ ] Wrote the audit + billing queries from memory - [ ] Logged misses by sub-topic

### Day 7 — Mock 1 (Timed)
- **Read in this site:** `mock-exam.md` — instructions + scoring guide. **Do:** the full 60-question mock, 120 minutes, one sitting, no notes, no docs.
- **After:** score it with the answer key. Fill in the domain tracker in `mock-exam.md`. Log every miss in a table: Domain | Sub-topic | Why I missed it (knowledge / trap / misread).
- **Review:** every explanation in `practice-questions.md`, including questions you got right by guessing.
- **Target:** don't worry about the score yet — the log is the deliverable.
- **Checklist:** - [ ] Mock 1 done in 120 min, one sitting - [ ] Domain tracker filled in - [ ] Miss log written, two weakest domains named

## Week 2 — Close Gaps, Then Simulate

### Day 8 — Security (8%) + Governance (5%) + Modeling (5%)
- **Read in this site:** `domain-notes.md` §7–9, `cheat-sheet.md` §7–9, and `glossary.md` (ABAC, governed tag, masking, conformed dimension, semi-additive).
- **Exact topics:** Security — least privilege, ABAC with governed tags, column masking vs row filter, PII, right-to-erasure (Delta `DELETE` across Bronze+Silver+Gold, not a view filter), ownership vs read access. Governance — comments (meaning) vs tags (classification), permission inheritance from schema level (including future objects). Modeling — conformed dimensions, semi-additive measures (end-of-period, don't sum snapshots over time), SCD Type 2 effective-dated joins, materialized + metric views, star schema, fact grain.
- **Hands-on:** Lab 4, Part 2 in `labs.md` (semi-additive balances, SCD Type 2 join, metric view).
- **Practice:** Q27–Q30, Q54–Q60.
- **Checklist:** - [ ] Can state masking vs row filter, tag vs comment, SCD1 vs SCD2 - [ ] Logged misses by sub-topic

### Day 9 — Weak-Domain Deep Dive #1
- **Read in this site:** `domain-notes.md` for your two weakest domains from Mock 1 only — nothing else.
- **Do:** re-do the missed questions from memory, explaining *why* each distractor is wrong out loud. Re-read the relevant traps in `traps.md` (find them by domain group).
- **Hands-on:** reproduce one weak concept in a workspace if you have access (e.g. liquid clustering vs partitioning, or an expectation that quarantines).
- **Checklist:** - [ ] Two weakest domains re-studied - [ ] Missed questions re-done from memory - [ ] One hands-on reproduction done or written out

### Day 10 — Weak-Domain Deep Dive #2 + Code Recall
- **Read in this site:** `domain-notes.md` for your second-weakest domains + any sub-topic you missed twice. `cheat-sheet.md` only to *check* after recall, not to read first.
- **Do — code recall drill (no docs, 45 min):** write from memory — Lakeflow pipeline with expectation, AUTO CDC SCD 1, `CLUSTER BY AUTO`, OPTIMIZE/VACUUM, `try_parse_json` quarantine, DABs validate/deploy, system-table audit query, window `lag`/`rank`.
- **Check:** against `cheat-sheet.md`. Anything you couldn't write goes on a one-page "last-night" list.
- **Checklist:** - [ ] 45-min recall drill done - [ ] "Last-night" list written - [ ] Logged misses by sub-topic

### Day 11 — Traps & Exam Technique
- **Read in this site:** `traps.md` — all 50, out loud. `domain-notes.md` trap lists for your weak domains.
- **Technique:** 2 min/question, flag and move on, don't change an answer unless you can name *why* the first choice was wrong, eliminate two distractors before choosing.
- **Practice:** 20 mixed questions from `practice-questions.md` again, timed at 40 minutes. Pick questions you missed before plus 10 fresh ones.
- **Do:** prepare your exam-day setup (`exam-day.md`): run the Kryterion system check, test the dual-camera pairing, pick your stand/tripod spot.
- **Checklist:** - [ ] All 50 traps read - [ ] 20 mixed questions timed at 40 min - [ ] Dual-camera setup tested

### Day 12 — Mock 2 (Timed)
- **Do:** a fresh 60-question mock, 120 minutes, timed, exam conditions. Use a fresh Udemy mock set from `resources.md` (Bronze 2 Gold, 360Q) — *not* questions you've already seen — or re-take `mock-exam.md` only if at least a week has passed since Day 7.
- **Target:** 75%+ on a fresh set. Databricks doesn't publish a passing score — treat 75% as your readiness bar.
- **Review:** the same way as Day 7. If a domain is still <60%, that's your Day 13 focus — nothing else.
- **Checklist:** - [ ] Mock 2 done, 120 min, exam conditions - [ ] Scored 75%+ OR weakest domain named for Day 13 - [ ] Miss log updated

### Day 13 — Light Review Only
- **Read in this site:** your "last-night" list + Mock 2 misses + `cheat-sheet.md` once through + `traps.md` for your weakest domain only.
- **Do NOT:** start any new topic. Morning: last-night list + Mock 2 misses, 90 min max. Afternoon: cheat sheet once, exam-day checklist in `exam-day.md`, charge devices, confirm ID, confirm exam time/timezone, confirm test-centre vs online choice.
- **Evening:** stop studying by 8pm. Sleep matters more than one more chapter now.
- **Checklist:** - [ ] No new topics started - [ ] Cheat sheet read once - [ ] Exam-day checklist done - [ ] Stopped by 8pm

### Day 14 — Final Mock / Exam Day
- **If your exam is later in the day / tomorrow:** a 30-question timed set in the morning (half of `mock-exam.md`, 60 min), then stop. Review misses for 30 min, then rest.
- **If today *is* exam day:** no mock. Do the exam-day checklist in `exam-day.md`, start check-in early (Kryterion check-in takes time, especially the second-camera pairing), and go in calm.
- **Reschedule rule:** online exams must be rescheduled **more than 24 hours ahead** — a setup problem on the day can cost you the sitting.
- **Checklist:** - [ ] Mock / checklist done as above - [ ] ID ready, devices charged, second camera tested - [ ] Exam time + timezone confirmed

## Daily Checklist (copy this for every day)

- [ ] 2–3 hrs, one domain only (except mock days)
- [ ] Read the named section in this site (not a random web search)
- [ ] Wrote at least one code snippet / command from memory
- [ ] Did the named practice questions and logged misses by domain + sub-topic
- [ ] Hands-on task done (or written out on paper if no workspace)
- [ ] No new topics after Day 12
