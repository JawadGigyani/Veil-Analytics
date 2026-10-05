<div align="center">

# Veil Analytics

**Useful answers. Protected people.**

A differentially private analytics platform. Run aggregate queries over
sensitive data without releasing raw records — and without pretending the
answers are exact.

</div>

---

![Workspace overview](docs/screenshots/05-overview.png)

## What it does

Aggregate statistics are not safe by default. Publish enough counts and averages
over the same dataset and the underlying rows can be reconstructed — the US
Census Bureau demonstrated this against its own 2010 published tables.

Veil Analytics replaces that hope with a bound. A data owner uploads a
sensitive dataset and declares how it may be released. Analysts ask aggregate
questions. Every answer comes back with calibrated random noise, an honest
statement of its uncertainty, and a permanent deduction from a finite privacy
budget set by the data owner. When the budget is gone, the dataset stops
answering — extending it is a deliberate, audited owner decision, never a side
effect of querying.

**Core properties**

- **(ε, δ)-differential privacy** — Laplace and Gaussian mechanisms, with
  integer-valued Laplace releases drawn from an exact discrete sampler (free of
  the floating-point leakage that affects naive samplers) and Gaussian noise
  calibrated by the Balle–Wang (2018) analytic method rather than the classical
  bound that silently under-noises above ε = 1; `dp-core` also provides the
  exponential mechanism and report-noisy-max
- **Entity-level privacy** — noise calibrated to a *person*, not a *row*, via
  configurable contribution bounding
- **Enforced budget** — spend is atomic, happens inside a Postgres transaction
  before data is touched, and is never refunded
- **Honest uncertainty** — every release states its error, and a bounded mean
  whose noise swamps its public bounds is flagged as uninformative
- **Non-disclosive audit** — column names and epsilon are recorded; filter
  values never are
- **Server-only execution** — data is encrypted at rest and decrypted only
  inside an isolated Python worker

📖 **[Full user guide with screenshots →](docs/USER_GUIDE.md)**

---

## Screenshots

<p align="center">
  <img src="docs/screenshots/06-composer-grouped-count.png" alt="Composing a grouped-count release" width="760">
</p>
<p align="center">
  <b>Compose a release</b> — cost, privacy unit, and suppression threshold are shown <b>before</b> any budget is spent.
</p>

<br>

<p align="center">
  <img src="docs/screenshots/07-release-grouped-count.png" alt="A released grouped count with per-group uncertainty" width="540">
</p>
<p align="center">
  <b>Released answer</b> — noisy counts with per-group uncertainty and full release provenance.
</p>

---

## Architecture

```
Browser (Next.js 16 · React 19 · TypeScript)
    │  session cookie
    ▼
Next.js API routes ─────────────────► Supabase (Postgres)
    │  authorization, policy checks     identity · roles · permissions
    │  BUDGET RESERVATION (atomic)      policy · ledger · audit events
    │
    │  x-worker-token
    ▼
Python analytics worker (FastAPI · DuckDB · PyArrow)
    │  decrypt → contribution-bound → restrict & filter → aggregate → add noise
    ▼
Encrypted Parquet (Fernet at rest)
```

The web tier never stores or queries raw data: uploads pass straight through
to the worker, which encrypts them before storage. The worker is the only
component that decrypts, and query results leave it only as noisy aggregates.

### Repository layout

| Path | Contents |
| --- | --- |
| `src/` | Next.js app — UI, API routes, auth |
| `services/analytics-worker/` | FastAPI worker — decryption, execution, noise |
| `packages/dp-core/` | DP mechanisms, sensitivity, composition accounting |
| `packages/query-ir/` | Query intermediate representation and SQL compiler |
| `packages/dp-audit/` | Attack simulations — reconstruction, membership inference |
| `supabase/` | SQL schema and migrations |
| `docs/` | Privacy model, user guide, screenshots |

---

## Requirements

| Requirement | Version | Notes |
| --- | --- | --- |
| Node.js | 20+ | |
| Python | 3.12+ | 3.13 tested |
| Supabase project | — | free tier is sufficient |

---

## Setup

### 1. Clone and install

```bash
git clone https://github.com/JawadGigyani/Veil-Analytics.git && cd Veil-Analytics
npm install
```

```bash
python -m venv services/venv
```

```bash
services/venv/Scripts/python.exe -m pip install -e "packages/dp-core[dev]" -e "packages/query-ir[dev]" -e "packages/dp-audit[dev]" -e "services/analytics-worker[dev]"
```

This installs the worker together with its local `dp-core` and `query-ir`
packages and the test dependencies.

> On macOS/Linux use `services/venv/bin/python` throughout.

### 2. Apply the database schema

In the Supabase SQL editor, run **in this exact order**:

```
supabase/schema.sql
supabase/migration-001-real-records.sql
supabase/migration-002-platform-features.sql
supabase/migration-003-rate-limits.sql
supabase/migration-004-privacy-hardening.sql
supabase/migration-005-permissions-audit.sql
supabase/migration-006-contribution-bounding.sql
supabase/migration-007-delta-accounting.sql
supabase/migration-008-sensitive-columns-row-restrictions.sql
supabase/migration-009-bootstrap-idempotency.sql
```

> ⚠️ Order matters. Migration 007 drops and recreates `reserve_privacy_budget`
> with a new signature — applying 008 without 007 breaks every query.

### 3. Configure environment

Generate a Fernet encryption key:

```bash
services/venv/Scripts/python.exe -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

Create `.env.local` in the project root:

```ini
NEXT_PUBLIC_SUPABASE_URL=https://<project>.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=<anon key>
SUPABASE_SERVICE_ROLE_KEY=<service role key>
ANALYTICS_WORKER_URL=http://localhost:8080
ANALYTICS_WORKER_TOKEN=<any long random string>
```

Create `services/analytics-worker/.env`:

```ini
ENCRYPTION_KEY=<the Fernet key generated above>
WORKER_TOKEN=<same value as ANALYTICS_WORKER_TOKEN>
STORAGE_ROOT=.veil-storage
MAX_UPLOAD_BYTES=25000000
SUPABASE_URL=https://<project>.supabase.co
SUPABASE_SERVICE_ROLE_KEY=<service role key>
STORAGE_BUCKET=protected-datasets
```

> 🔐 Neither file is committed. The Fernet key decrypts every protected
> dataset — losing it makes uploaded data unrecoverable, and leaking it makes
> the encryption pointless.

### 4. Run

Both processes are required. The app cannot answer any query without the
worker.

**Terminal 1 — analytics worker**

```bash
cd services/analytics-worker && ../venv/Scripts/python.exe -m uvicorn app.main:app --port 8080
```

**Terminal 2 — web app**

```bash
npm run dev
```

Open <http://localhost:3000> and create an account. A demo workspace is
provisioned automatically on first sign-in.

---

## Try it with real data

The demo dataset is synthetic. To exercise entity-level privacy properly, use
**[Diabetes 130-US Hospitals (1999–2008)](https://archive.ics.uci.edu/dataset/296/diabetes+130+us+hospitals+for+years+1999+2008)**
— 101,766 hospital encounters belonging to only 71,518 distinct patients, which
is what makes contribution bounding meaningful.

The [user guide](docs/USER_GUIDE.md#6-loading-a-dataset) gives every field
value needed to load it.

