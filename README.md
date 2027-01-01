# Reporting Read Model – Food & Beverage

> **Status:** Day 1 — Project Initialization & Workspace Setup Complete (No application logic, database schemas, sync pipelines, or reports implemented yet.)

---

## 1. Project Name

**Reporting Read Model – Food & Beverage** (`reporting-read-model-food-beverage`)

---

## 2. Project Overview

This project builds a dedicated, separate **reporting read model** (analytical data store) for a Food & Beverage cloud-kitchen network operating **12 outlets**.

The core purpose of this architecture is to **isolate analytical and management reporting workloads from the primary transactional (OLTP) database**, ensuring that live kitchen order ingestion, Kitchen Display System (KDS) updates, and payment workflows remain fast and predictable while management teams run multi-outlet, historical, and aggregated analytical queries.

---

## 3. Business Problem

Across a 12-outlet cloud-kitchen network, day-to-day operations generate continuous transactional writes (customer orders, order items, delivery aggregator dispatches, settlements, refunds, and kitchen preparation status changes).

When management reports—such as outlet-wise net revenue rollups, item/category velocity analyses, peak-hour fulfillment metrics, and multi-day reconciliation summaries—execute directly against the primary OLTP database:

- Heavy `JOIN`s, full-table scans, and `GROUP BY` aggregations consume CPU, memory, and disk I/O needed by live checkout and kitchen operations.
- Long-running analytical read transactions cause lock contention, buffer-pool eviction, and tail-latency spikes during peak lunch and dinner rushes.
- Normalized OLTP tables optimized for write integrity are suboptimal for read-heavy management reporting.

---

## 4. Project Objectives

1. **Workload Isolation:** Establish a separate reporting data store dedicated strictly to read-heavy analytical queries so transactional database performance is unaffected by reporting workloads.
2. **Reliable Data Synchronization:** Implement a structured synchronization mechanism (CDC, database triggers, or scheduled incremental ETL) to keep the reporting read model updated from the transactional source.
3. **Management Reporting:** Deliver three actionable management reports tailored to multi-outlet cloud-kitchen operations.
4. **Data Consistency Verification:** Build automated source-to-reporting-store consistency checks (row counts, financial totals, and outlet-level reconciliation) to detect drift or missed records.
5. **India-Locale Formatting:** Format monetary values in Indian Rupees (`₹` with Indian numbering system `##,##,###.##`), IST (`Asia/Kolkata`) timestamps/dates, and Indian numerical conventions consistently across reports.
6. **Empirical Performance Validation:** Conduct before-and-after load testing comparing transactional latency under concurrent reporting load before isolation vs. after offloading reports to the dedicated read model, with documented metrics.

---

## 5. Proposed High-Level Architecture

> **Note:** The architecture below represents the **planned** target design to be implemented across Days 2–9. Nothing in this pipeline is implemented yet.

```text
+----------------------------------+         +----------------------------------+
|   12 Cloud-Kitchen Outlets       |         |   Management & Analytics Users   |
|   (POS / Aggregators / KDS)      |         |   (Daily / Weekly / Audit)       |
+----------------+-----------------+         +----------------+-----------------+
                 |                                            ^
                 | High-frequency OLTP writes                 | Read-only analytical queries
                 v                                            |
+----------------------------------+         +----------------+-----------------+
|   Primary Transactional DB       |         |   Separate Reporting Read Store  |
|   (OLTP — Normalized Schema)     |         |   (Denormalized / Summary Model) |
|                                  |         |                                  |
|   * Isolated from heavy scans    |         |   * Optimized for aggregations   |
|   * Low-latency writes & lookups |         |   * Serves 3 management reports  |
+----------------+-----------------+         +----------------+-----------------+
                 |                                            ^
                 |   Synchronization Layer (Planned)          |
                 +---> [ CDC / Triggers / Scheduled ETL ] ----+
                                     |
                                     v
                     +-------------------------------+
                     | Automated Consistency Checker |
                     | (Source vs. Reporting Audit)  |
                     +-------------------------------+
```

**How Isolation Works:**
- **Transactional Store (`app/source/`):** Handles operational OLTP workloads exclusively. Management report queries will **not** target this database once the read model is active.
- **Synchronization Layer (`app/sync/`):** Propagates committed changes asynchronously/incrementally from the source store to the reporting store using checkpointed batches, triggers, or CDC.
- **Reporting Store (`app/reporting/`):** Maintains reporting-optimized tables/projections designed for fast filtering and aggregation across all 12 outlets.
- **Reports & Formatting (`app/reports/`):** Generates three management reports formatted for Indian business conventions (`INR`, `en_IN` grouping, IST dates).
- **Consistency Engine (`app/consistency/`):** Periodically verifies parity between source OLTP records and the reporting read model.

---

## 6. Planned Technology Stack

> **Note:** These technologies are **planned** for upcoming project days. On Day 1, only minimal baseline Python metadata and configuration placeholders exist.

| Layer | Planned Technology | Purpose |
| :--- | :--- | :--- |
| **Language & Runtime** | Python 3.11+ (verified local: 3.13.6) | Core application, sync pipeline, reporting, and verification scripts |
| **Database Engines** | PostgreSQL (via Docker) / SQLite (local dev option) | Separate instances for Transactional (OLTP) and Reporting Read Store |
| **Data Access & Migrations** | SQL / Psycopg / SQLAlchemy (to be finalized on Day 2) | Schema management, parameterized queries, and connection isolation |
| **Sync Mechanism** | Scheduled incremental ETL / Triggers / CDC (to be selected & built in Day 5) | Source-to-reporting propagation |
| **India-Locale Formatting** | Python standard library / `babel` (planned) | `₹` currency formatting, `##,##,###` grouping, IST timestamps |
| **Testing & QA** | `pytest` (unit, integration, performance suites) | Automated correctness, consistency, and benchmark validation |
| **Load Testing** | Python concurrency harness / `locust` (planned) | Before-and-after OLTP vs. reporting workload benchmarking |

---

## 7. Planned Project Deliverables

1. **Separate Reporting Database Schema** tailored for multi-outlet Food & Beverage analytics.
2. **Data Synchronization Pipeline** connecting the source transactional store to the reporting store with idempotency and failure handling.
3. **Three Management Reports** (e.g., outlet revenue & order volume summary, menu/category performance, peak-hour fulfillment & cancellation/discount breakdown).
4. **Automated Consistency Check Suite** validating totals, counts, and reconciliation invariants between source and reporting databases.
5. **India-Locale Formatting Module** ensuring accurate `₹` monetary, date, and numeric presentation.
6. **Before-and-After Load Testing Report** demonstrating reduced transactional contention and improved read/write isolation with reproducible scripts and metrics.

---

## 8. Nine-Day Development Roadmap

| Day | Focus Area | Status |
| :--- | :--- | :--- |
| **Day 1** | Project initialization, environment inspection, repository structure, baseline documentation, Git setup | **In Progress / Completing Today** |
| **Day 2** | Architecture specification, OLTP vs. Reporting schema design, local database environment setup | Planned |
| **Day 3** | Realistic 12-outlet cloud-kitchen sample dataset & transactional workload simulation | Planned |
| **Day 4** | Baseline ("Before") load testing with reporting queries hitting the transactional DB directly | Planned |
| **Day 5** | Synchronization mechanism implementation (CDC / triggers / incremental ETL) | Planned |
| **Day 6** | Reporting read model population & implementation of the three management reports | Planned |
| **Day 7** | India-locale-aware money (`₹`), date (IST), and numeric formatting integration | Planned |
| **Day 8** | Automated source-to-reporting-store consistency checks & discrepancy alerts | Planned |
| **Day 9** | Post-isolation ("After") load testing, comparative performance documentation & final review | Planned |

---

## 9. Initial Setup Instructions

These instructions prepare a clean local development workspace for Day 1 and upcoming days:

1. **Clone the repository (once pushed to GitHub):**
   ```bash
   git clone https://github.com/<your-username>/reporting-read-model-food-beverage.git
   cd reporting-read-model-food-beverage
   ```

2. **Create and activate a Python virtual environment:**
   - **Windows (PowerShell):**
     ```powershell
     python -m venv .venv
     .\.venv\Scripts\Activate.ps1
     ```
   - **macOS / Linux:**
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```

3. **Install baseline dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Create local environment configuration:**
   - **Windows (PowerShell):**
     ```powershell
     Copy-Item .env.example .env
     ```
   - **macOS / Linux:**
     ```bash
     cp .env.example .env
     ```
   Update `.env` with local development values when database services are provisioned in Day 2+. Never commit `.env` to version control.

---

## 10. Current Development Status

**Current Phase:** Day 1 — Project Initialization Only.

- Completed:
  - Environment inspection (`Python`, `Git`, `pip`, `pytest`, `Docker`).
  - Clean modular repository skeleton (`app/`, `tests/`, `docs/`, `scripts/`, `data/`).
  - Repository hygiene files (`.gitignore`, `.env.example`, `pyproject.toml`, `requirements.txt`, `LICENSE`).
  - Initial architecture overview, roadmap, and setup documentation in `README.md`.
- **Not Yet Implemented (Planned for Days 2–9):**
  - Transactional or reporting database schemas and models.
  - Data synchronization / CDC / trigger / ETL pipelines.
  - Management reports and India-locale formatting utilities.
  - Automated consistency checks and before/after load tests.

---

## License

This project is licensed under the [MIT License](LICENSE).
