# NIRANTARA - Every absence is a signal

**An attendance-led early-warning and response system for preventing school dropout, child marriage and
child-protection risk in rural and small-town middle schools (Grades 6-8).**

| | |
|---|---|
| **Fellow** | Anusha Shadakshari Swamy |
| **Programme** | AICW Fellowship 2026 - Phase 2, Student Fellowship |
| **Focus area** | Education, child protection, responsible AI |
| **SDG alignment** | SDG 4.1 - SDG 5.3 - SDG 8.7 - SDG 16.2 |

---

## Contents
1. [The problem](#the-problem) 2. [The solution](#the-solution) 3. [How detection works](#how-detection-works)
4. [Response protocol](#response-protocol) 5. [Results](#results) 6. [Governance and law](#governance-and-law)
7. [Repository structure](#repository-structure) 8. [Getting started](#getting-started) 9. [Screenshots and demo](#screenshots-and-demo)
10. [Limitations](#limitations) 11. [References](#references)

## The problem
Enrolment in India is close to universal; *attendance* is not. Children in village schools fade out one absence at a time,
and the steepest loss comes at the move from Grade 8 to Grade 9. UDISE+ 2025-26 reports middle-stage dropout of 3.6% (the only
stage where it rose) and secondary retention of 51.9%. In high-prevalence districts of northern Karnataka nearly one in three
women aged 20-24 married before 18 (NFHS-6, as reported), and NCRB recorded 34,878 cases against juveniles in 2024 (+11.2%).

These harms share one early, observable antecedent: **the pattern of absence**. The register records it every day, but it is
aggregated monthly, reported annually and never reaches an official who can act. The problem is not missing data; it is
missing consequence.

## The solution
NIRANTARA closes the loop from register to response:

![Architecture](docs/figures/architecture.png)

- **Capture** - a digital daily register (about a minute per class), welfare notes, assessment scores.
- **Store** - attendance ledger, student/school masters, case files and an append-only audit log (SQLite; PostgreSQL-ready).
- **Detect** - 7 legally anchored rules + 3 interpretable risk models with plain-language reason codes.
- **Respond** - every alert gets an owner, an action and a deadline (48 h / 7 days / 24 h).
- **Monitor** - role-gated dashboards for the class teacher, head teacher, Block Education Officer and District Child Protection Officer.

## How detection works
| Rule | Condition | Tier |
|---|---|---|
| R1 / R2 | Continuous absence of 7 / 15 school days | 1 / 2 |
| R3 | Attendance below 70% in the last 30 school days | 1 |
| R4 | Girl aged 12+ absent 5+ days with a marriage-risk marker | 3 |
| R5 | Attendance cliff: fall of 25+ points vs previous 60 days | 1 |
| R6 | Labour indicator with attendance below 80% | 2 |
| R7 | 3+ behavioural incidents with repeated absence spells | 2 |

Three **glass-box logistic models** (dropout; child marriage for girls 11+; care-and-protection need under JJ Act s. 2(14))
use 18 household/school features and 6 attendance-pattern features. Thresholds are **capacity-calibrated**: top 7% High,
next 10% Medium; the Tier 3 child-marriage band is limited to the top 3% of eligible girls.

## Response protocol
| Tier | Owner | Deadline | Action |
|---|---|---|---|
| 1 - School | Class teacher | 48 h | Call/visit guardian, record reason, re-check |
| 2 - Cluster/Block | Head teacher + CRP + SDMC | 7 days | Home visit, entitlements (scholarship, bicycle, hostel, bridge classes), counselling, CWC referral via DCPU |
| 3 - Child protection | DCPO / Child Marriage Prohibition Officer | 24 h | Discreet verification, Childline 1098, preventive action under PCMA 2006 - restricted |

Support before sanction: no flag can withhold a transfer certificate, meal or scholarship; no child is labelled "delinquent".

## Results
Temporal validation: trained on the 2025-26 cohort (features frozen 30 Nov, outcomes 31 Mar), tested on a 30% hold-out, then
applied to the live 2026-27 cohort.

| Track | AUC glass-box | AUC gradient boosting | Recall in top 17% |
|---|---|---|---|
| Dropout | 0.88 | 0.88 | 72% |
| Child marriage | 0.93 | 0.93 | 88% |
| Care & protection | 0.93 | 0.89 | 86% |

**Fairness audit:** caste category is never a model input; it is used only to audit. The audit found lower dropout recall for
General-category students (small group), so the category-blind attendance rules serve as a safety net and the audit is re-run each term.

## Governance and law
Built on Art. 21A, RTE Act 2009 (ss. 8-9), PCMA 2006 (ss. 13, 16), JJ Act 2015 (ss. 2(14), 3, 27, 74), the Child and Adolescent
Labour Act 1986, and the DPDP Act 2023 with the DPDP Rules 2025 (Fourth Schedule, Part A - processing limited to educational
activities and child safety). Every field passes the *Puttaswamy* proportionality test. See [`knowledge_base/`](knowledge_base/).

## Repository structure
```text
NIRANTARA-AI/
├── app.py                         # Streamlit dashboard (7 views, 4 roles)
├── src/
│   ├── config.py                  # thresholds, tiers, feature lists
│   ├── generate_data.py           # synthetic cohorts (2025-26 training, 2026-27 live)
│   ├── features.py                # attendance-pattern features
│   ├── risk_engine.py             # rules, reason codes, tiers, actions, scoring
│   └── train.py                   # training, benchmarking, fairness audit, case seeding
├── data/                          # nirantara.db, students/schools CSV, attendance CSV.gz, training CSV
├── models/                        # trained models, metrics.json, coefficients.csv
├── knowledge_base/                # legal framework, response protocol, data dictionary, SMS templates
├── docs/                          # report, synopses (Oct, Nov), presentation, figures
├── screenshots/                   # application screenshots
└── video/                         # demo walkthrough + narration script
```

## Getting started
```bash
git clone https://github.com/<your-username>/NIRANTARA-AI.git
cd NIRANTARA-AI
pip install -r requirements.txt
python -m src.generate_data      # optional: regenerate the synthetic data
python -m src.train              # optional: retrain and rescore
streamlit run app.py
```
Use the sidebar to switch roles and see how access changes.

## Screenshots and demo
| | |
|---|---|
| ![](screenshots/01_district_overview.png) | ![](screenshots/02_early_warning_register.png) |
| ![](screenshots/03_student_case_file_dcpo.png) | ![](screenshots/04_restricted_view_teacher.png) |
| ![](screenshots/05_mark_attendance.png) | ![](screenshots/07_model_fairness.png) |

Demo video: [`video/NIRANTARA_Demo_Walkthrough.mp4`](video/NIRANTARA_Demo_Walkthrough.mp4)

## Limitations
All data are synthetic (no real child data is used, by design); results show the pipeline and design are sound, not real-world
accuracy, which requires a pilot. Household fields depend on honest recording. Detection cannot replace the services it routes
children to.

## References
UDISE+ 2024-25 and 2025-26 (Ministry of Education); NFHS-5 and NFHS-6 (IIPS); NCRB *Crime in India 2024*; Balfanz, Herzog &
Mac Iver (2007), *Educational Psychologist* 42(4); RTE Act 2009; PCMA 2006; JJ Act 2015; DPDP Act 2023 and Rules 2025;
*Justice K.S. Puttaswamy v. Union of India* (2017) 10 SCC 1; *Independent Thought v. Union of India* (2017) 10 SCC 800;
*Society for Enlightenment and Voluntary Action v. Union of India* (SC, 2024).

---
*All student names, schools and places are fictional. This is a research prototype, not an official government system.*
