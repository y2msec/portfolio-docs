# PII Detection & Redaction Tool

Automated scanning and dynamic masking of Personally Identifiable Information (PII) in PostgreSQL databases, built for compliance with Indian data protection laws — **DPDPA 2023**, **SPDI Rules 2011**, and **IT Act 2000**.

> **About this repository:** This is a public **documentation & showcase** repository. It contains the project overview, screenshots, and usage documentation. The full application source code is maintained in a separate **private** repository and is available on request.

---

## Features

- **42-Pattern PII Scanner** — Detects PII across Aadhaar, PAN, passport, bank accounts, medical records, biometric data, and 36 more categories using a 5-layer detection pipeline (column hints, data-type filtering, regex matching, validation functions, mixed-content detection).
- **Multi-Database Support** — Manage multiple PostgreSQL database connections; scan any or all of them.
- **Dynamic Data Masking** — Role-based masking using `pg_anonymizer`. DB admins see plaintext; all other users see redacted values. Supports both pg_anonymizer v1.x (view-in-schema) and v3.x (transparent dynamic masking).
- **Exception Management** — Grant specific users plaintext access to specific tables (not schema-wide). Revoke exceptions with a single click.
- **Scan Comparison** — Compare two scans side-by-side to see new/removed PII columns, confidence changes, and redaction status changes.
- **Results Dashboard** — Filter by schema, table, PII type, confidence level, and redaction status. Default view shows the latest scan per database. CSV export included.
- **Live Data Preview** — Fetch actual sample values from the database to verify true/false positives.
- **Prerequisites Setup** — One-click installation of `pg_anonymizer` and all dependencies on any PostgreSQL database.
- **Real-time Progress** — Server-Sent Events stream scan progress to the UI in real time.

---

## Screenshots

### Database Connections
Manage multiple PostgreSQL connections, test connectivity, and run one-click prerequisite setup.

![Database Connections](screenshots/connections.png)

### Results Dashboard
Every detected PII column with its type, applicable law, confidence, match ratio, mixed-content and redaction status — filterable and CSV-exportable.

![PII Detection Results](screenshots/results-dashboard.png)

### Manage Exceptions
Grant specific users plaintext access on a per-table basis. Exceptions are strictly table-scoped and revocable.

![Manage Masking Exceptions](screenshots/manage-exceptions.png)

### Remove Redaction
Select masked columns and lift dynamic masking — generate the SQL or apply it directly on the database.

![Remove Redaction](screenshots/remove-redaction.png)

### Compare Scans
Diff two scans of the same database: PII changes, newly masked/unmasked columns, and confidence deltas.

![Compare Scans](screenshots/compare-scans.png)

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python 3.11/3.12, FastAPI, SQLAlchemy 2.0 (async), asyncpg, psycopg2 |
| Frontend | React 18, Vite 8, Tailwind CSS 3.4, Axios, Lucide Icons |
| Database | PostgreSQL 16 |
| Masking | pg_anonymizer (v1.x / v3.x) |
| Containerization | Docker, Docker Compose |

---

## Prerequisites

### Host (to run the tool)

Choose **one** of the following:

- **Docker Desktop / Docker Engine + Docker Compose** — the only requirement for the recommended path. Works identically on macOS, Linux, and Windows.
- **For local development without Docker:** Python **3.11 or 3.12**, Node.js **20.19+**, and PostgreSQL **16**.

> The database schema is created automatically by the backend on first start (SQLAlchemy `create_all`). No manual migration step is required for a fresh install.

### Target database (to connect, scan, redact, and manage exceptions)

These requirements apply to the **PostgreSQL account configured in each Connection** and to the target server itself — they are separate from the host prerequisites above.

**A privileged (superuser) role is required for masking and exception workflows.** `pg_anonymizer` enforces masking with `SECURITY LABEL FOR anon`, and applying those labels — as well as installing the extension, renaming tables / creating masking views (v1.x), and rebuilding views during grant/revoke — requires a PostgreSQL **superuser**. The tool's "Setup Prerequisites" step explicitly verifies superuser and will refuse to proceed otherwise.

| Operation | Minimum privilege on the target database |
|-----------|------------------------------------------|
| **Test connection** | A login role that can open a session to the database |
| **Scan for PII** | `CONNECT` on the database, `USAGE` on scanned schemas, and `SELECT` on scanned tables (a read-only role is sufficient — masking is **not** required just to scan) |
| **Setup Prerequisites** (install `pg_anonymizer`) | **Superuser** — runs `CREATE EXTENSION anon CASCADE` and `anon.init()` |
| **Apply / Remove Redaction** | **Superuser** — sets `SECURITY LABEL FOR anon` on columns and roles; for v1.x also renames tables (`__<table>_pii_data`) and creates masking views |
| **Grant / Revoke Exceptions** | **Superuser** — updates column labels / the `_pii_exceptions` registry and rebuilds masking views |

**Server-level requirements:**

- **PostgreSQL 12 or newer** (`pg_anonymizer` minimum; the project targets PostgreSQL 16).
- `shared_preload_libraries` must include **`anon`** in `postgresql.conf`. Changing this requires a **PostgreSQL server restart** — a host/configuration action that cannot be performed over a SQL connection. Without it, masking activation may fail at runtime.

**How roles behave once masking is applied:**

- **Superusers** always see plaintext (they bypass masking — this is how a DB admin reviews real data).
- **Non-superuser login roles** are labeled `MASKED` and see redacted values by default.
- **Exception users** see plaintext **only** on the specific tables they were granted, and remain masked everywhere else.

> **Recommendation:** Use a superuser role (e.g. `postgres`) on the connection that will run redaction and exception management. If a given connection is only ever used for scanning, a least-privilege read-only role is enough and safer.

---

## How It Works

The tool ships as three containers wired together by Docker Compose — a PostgreSQL "results" database (scan history/results), the FastAPI backend (scan engine + API + SSE progress), and the React/Vite frontend.

| Service | URL | Description |
|---------|-----|-------------|
| Frontend | http://localhost:3000 | React dashboard |
| Backend API | http://localhost:8000/docs | FastAPI Swagger docs |
| Results DB | localhost:5433 | PostgreSQL for scan-result storage |

A local (non-Docker) development setup is also supported: a PostgreSQL results database, the FastAPI backend (`uvicorn`), and the Vite dev server (`npm run dev`), with the dev server proxying `/api` to the backend.

---

## Configuration

All settings are driven by `config.yaml` and overridable by environment variables (prefix `PII_TOOL_`).

| Variable | Description | Default |
|----------|-------------|---------|
| `PII_TOOL_RESULTS_DB_HOST` | Results DB host | `localhost` |
| `PII_TOOL_RESULTS_DB_PORT` | Results DB port | `5432` |
| `PII_TOOL_RESULTS_DB_NAME` | Results DB name | `pii_results` |
| `PII_TOOL_RESULTS_DB_USER` | Results DB user | `postgres` |
| `PII_TOOL_RESULTS_DB_PASSWORD` | Results DB password | `postgres` |
| `PII_TOOL_RESULTS_DB_URL` | Full async SQLAlchemy URL (overrides the parts above) | *(built from parts)* |
| `PII_TOOL_CORS_ORIGINS` | Allowed CORS origins (comma-separated) | `http://localhost:5173,http://localhost:3000` |
| `PII_TOOL_SECRET_KEY` | Key used to encrypt stored DB credentials at rest | *(auto-generated)* |
| `PII_TOOL_LOG_LEVEL` | Logging level | `INFO` |

**Precedence:** environment variables → `config.yaml` → built-in defaults.

---

## Security Notes

- **No secrets in the repository.** Database credentials are supplied at runtime via environment variables or the Connections UI.
- **Dependencies** are pinned and scanned. The frontend reports **0 known vulnerabilities** (`npm audit`) and the backend reports **no known vulnerabilities** (`pip-audit`).
- **Encryption-at-rest for credentials.** Target-database usernames and passwords entered in the Connections UI are encrypted with Fernet (AES-128-CBC + HMAC) before being written to the results database, and decrypted only when a connection is opened. The encryption key is derived from `PII_TOOL_SECRET_KEY`.

---

## Usage Guide

### 1. Add a Connection

Go to **Connections** and add your target PostgreSQL database (host, port, database name, username, password). Click **Test** to verify connectivity.

> Use a **superuser** role here if you intend to apply redaction or manage exceptions. A read-only role is sufficient for scan-only connections.

### 2. Run Prerequisites (First Time)

Click **Setup Prerequisites** on the connection card. This installs the `pg_anonymizer` extension and configures `shared_preload_libraries` on the target database.

### 3. Run a Scan

Go to **Scans**, select the connection, and click **Run New Scan**. Choose full database or specific schemas/tables. Progress streams in real time.

### 4. Review Results

The **Results Dashboard** shows the latest scan results per database by default. Use filters to narrow by schema, table, PII type, confidence level, or redaction status. Click **Live Preview** to fetch actual sample data.

### 5. Apply Dynamic Masking

Go to **Redaction**, select PII columns to mask, and click **Execute on DB**. This applies `SECURITY LABEL` rules and sets up role-based masking so non-admin users see redacted values.

> **Note (pg_anonymizer v1.x):** v1 implements masking by renaming `your_table` to `__your_table_pii_data` and creating a VIEW called `your_table` in its place. No data is copied — only the table name changes, so there is no storage overhead. Removing redaction drops the VIEW and renames the base table back to its original name.

### 6. Manage Exceptions

In the **Manage Exceptions** tab, grant specific users plaintext access to specific tables. Exceptions are strictly **table-scoped** — granting access to `tableA` does not affect `tableB`. Revoke access per-table using the Revoke button, or click **Fix Unmasked Users** to revoke all exceptions globally.

### 7. Compare Scans

Go to **Compare**, select two scans from the same database, and see detailed differences: new PII, removed PII, confidence changes, and which columns were redacted between scans.
