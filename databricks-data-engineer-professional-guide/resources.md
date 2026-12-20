# Resources — Databricks Certified Data Engineer Professional

Curated, weightage-first. Start with the official guide — it is the authority. Everything else is preparation for it.

## Official — Read First

- **Databricks Certified Data Engineer Professional — Exam Guide (9 Oct 2026, PDF)**
  https://www.databricks.com/sites/default/files/2026-10/Databricks-Certified-Data-Engineer-Professional-Exam-Guide-9-Oct-2026.pdf
  The 9-section outline, 60 questions, 120 minutes, USD 200. Re-check this two weeks before your exam.

- **Databricks Certification — Data Engineer Professional (certification page)**
  Search Databricks Learn / Certification for "Data Engineer Professional" — the page and the PDF have disagreed on section count/weights in the past; follow the PDF above for the current version.

- **Databricks Documentation (home)**
  https://docs.databricks.com/en/index.html
  Use the docs search for the topic you need rather than a guessed deep link. Key topics to search: *Lakeflow Declarative Pipelines, Lakeflow Jobs, Lakeflow Connect, AUTO CDC, Delta Lake OPTIMIZE VACUUM, liquid clustering, predictive optimization, Unity Catalog, attribute-based access control, system tables, Declarative Automation Bundles, query profile*.

- **Databricks Academy — Advanced Data Engineering with Databricks**
  Free / account-required self-paced courses in Databricks Academy (sign in with your Databricks account). Look for the Advanced Data Engineering learning path and the certification-prep labs — these are the closest official hands-on material to the Professional exam.

- **Databricks Certification FAQ**
  On the Databricks certification site — covers registration, Webassessor, results, and recertification (2 years).

## Exam Delivery — Kryterion

- **Kryterion — Online Proctored Dual Camera Requirement (official support page)**
  https://support.kryterion.com/en_us/online-proctored-dual-camera-requirement-rJJnB8Jo1l
  Primary webcam 720p/30fps, secondary phone/tablet Android 13–16 / iOS 16–18, Chrome, stable Wi-Fi, stand/tripod positioning, DND + auto-lock off. See `exam-day.md` for the full checklist.

- **Kryterion Webassessor — System Check / Readiness Exam**
  Run this in Webassessor before exam day, on the exact computer and network you'll use, including QR pairing for the second camera.

## Udemy — Best Picks (checked Dec 2026)

These are the two best-reviewed, current-guide options. Prices on Udemy change constantly — list price is often $89.99, sale price is typically $11.99–$15.99. Don't pay full price; wait for a sale.

1. **Derar Alhussein — Databricks Certified Data Engineer Professional - Preparation**
   https://www.udemy.com/course/databricks-certified-data-engineer-professional/
   Video course, ~6 hours, 89 lectures, 4.5 stars (5,500+ ratings, ~44,600 students), updated V9 Oct 2026 for the new guide. Hands-on, exam-focused. Best single video course for this exam, especially if you already hold the Associate.

2. **Bronze 2 Gold — [New] Databricks Certified Data Engineer Professional (practice exams)**
   https://www.udemy.com/course/databricks-certified-data-engineer-professional-bronze-to-gold/
   6 full practice exams, 360 questions, 9 Oct 2026 outline, refreshed Nov 2026, all answers explained, 4.7 stars. Covers the new topics: Lakeflow Connect, CDC, VARIANT, ABAC, Metric Views, system tables, Declarative Automation Bundles. Use for Mocks on Days 7 / 12 / 14.

   Alternative practice set: Derar Alhussein's *Practice Exams: Databricks Data Engineer Professional* (4.7 stars, 1,500+ ratings) — pair it with his prep course above.

## How to Use These Resources in 2 Weeks

| Day | Use |
|---|---|
| 1–3 | Exam guide objectives + Derar video (Sections 1–3) + Academy labs |
| 4–6 | Docs search per weak topic + cheat sheet recall |
| 7 | Mock 1 — Bronze 2 Gold, timed |
| 8–11 | Re-watch / re-read only your weak domains |
| 12 | Mock 2 — fresh set, timed |
| 13–14 | Cheat sheet + exam-day checklist only |

## What NOT to Rely On

- **ExamTopics / dump sites.** Free Q1–10 are 2023-era questions; answers are community-voted and disputed. Later mirror sets are rewritten and more current, but they are not official, not timed, and not weighted by domain. Use only as extra reps after the Udemy mocks — never as your sole prep, and never memorise them expecting the same questions.
- **Old courses / practice sets** that still show 10 sections, 59 questions, or "Delta Live Tables / Asset Bundles" as the primary names. The current names are Lakeflow Declarative Pipelines and Declarative Automation Bundles (DABs). If a course doesn't mention Lakeflow Connect, VARIANT, ABAC, Metric Views, or system tables, it's pre-Oct 2026.
- **Any site claiming "real / actual exam questions."** Databricks does not publish real questions. Those sites violate the candidate agreement and their answers are unreliable.

## A Note on Links

Docs URLs change as Databricks renames products (Delta Live Tables → Lakeflow Declarative Pipelines, Asset Bundles → Declarative Automation Bundles). If a deep docs link 404s, go to https://docs.databricks.com/en/index.html and search the topic name — the content is there under the new name. The exam guide PDF, the Kryterion dual-camera page, and the two Udemy links above were the links verified for this guide in Dec 2026.
