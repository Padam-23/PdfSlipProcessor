# PDF Slip Processor

A production SaaS application for processing **postal bank slips** and **deposit installment reports**.

Users sign in with **Google**, activate a **license key**, upload a slip PDF (3 slips per page) and a matching deposit report PDF, and receive a single merged, print-ready output PDF.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [PDF Processing Pipeline](#pdf-processing-pipeline)
- [Authentication & Licensing](#authentication--licensing)
- [Database Schema](#database-schema)
- [API Endpoints](#api-endpoints)
- [Setup Instructions](#setup-instructions)
- [Environment Variables](#environment-variables)
- [Google OAuth Setup](#google-oauth-setup)
- [Deployment](#deployment)
- [Free-Tier Limits & Performance Tuning](#free-tier-limits--performance-tuning)
- [Keeping Render Awake](#keeping-render-awake)
- [Admin Panel](#admin-panel)
- [License](#license)

---

## Features

- **Google Sign-In** via Supabase Auth (no password management).
- **30-day license key system** — users must activate a key to process files.
- **Admin panel** — generate, revoke and delete license keys, plus overview stats.
- **Drag-and-drop upload** for slips + reports (PDF only, 50 MB max each).
- **High-quality output** — slips cropped precisely, whitespace trimmed, report auto-cropped, then merged into one PDF.
- **Memory-optimized processing** — handles large PDFs on low-RAM hosts (Render free tier, 512 MB).
- **Auto cleanup** — every temporary file (server + cloud) is deleted 5 minutes after processing.
- **Usage quota** — each user has a PDF limit tracked per account.
- **Responsive, animated UI** (Next.js + Framer Motion + Tailwind + Shadcn UI).

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 14, TypeScript, Tailwind CSS, Shadcn UI, Framer Motion |
| Backend | Node.js, Express, Multer, `fs-extra`, `child_process` |
| PDF Engine | Python: PyMuPDF (`fitz`), OpenCV (`cv2`), Pillow (`PIL`), NumPy |
| Auth & Database | Supabase (PostgreSQL + Supabase Auth with Google OAuth) |
| Storage | Supabase Storage (`pdfs` bucket) |
| Hosting | Vercel (frontend) · Render (backend) |

---

## Architecture

```
┌────────────────────┐    Google OAuth     ┌─────────────────────┐
│  Next.js Frontend   │ ──────────────────▶ │   Supabase Auth     │
│  (Vercel)           │ ◀────────────────── │                     │
└─────────┬───────────┘   access token      └──────────┬──────────┘
          │  Bearer <access_token>                     │ verify token
          ▼                                            ▼
┌────────────────────┐   spawn(python)     ┌─────────────────────┐
│  Express Backend    │ ──────────────────▶ │  process_pdfs.py     │
│  (Render)           │ ◀────────────────── │  (PyMuPDF/OpenCV)    │
└─────────┬───────────┘   final_output.pdf  └─────────────────────┘
          │ upload / auto-delete after 5 min
          ▼
┌────────────────────┐
│  Supabase Database  │  users · license_keys · processing_logs
│  + Storage          │
└────────────────────┘
```

The backend is **stateless** — every request carries the Supabase access token, which the backend verifies on each call, so it scales horizontally.

---

## Project Structure

```
.
├── frontend/                       # Next.js frontend
│   ├── app/
│   │   ├── page.tsx                # Google sign-in landing page
│   │   ├── auth/callback/          # OAuth callback → exchanges token with backend
│   │   ├── activate/               # License key activation screen
│   │   ├── dashboard/              # Upload + process UI
│   │   ├── admin-login/            # Admin login
│   │   └── admin/                  # Admin dashboard (license management)
│   ├── components/ui/              # Shadcn UI components
│   ├── lib/                        # supabase client, utils
│   ├── middleware.ts               # Route middleware
│   └── .env.local
├── backend/                        # Express backend
│   ├── routes/                     # auth · upload · process · usage · license · admin
│   ├── controllers/                # Business logic per route
│   ├── middleware/                 # authenticateToken, requireActiveLicense, authenticateAdmin
│   ├── python/
│   │   ├── process_pdfs.py         # PDF processing microservice
│   │   └── requirements.txt
│   ├── build.js                    # Installs Node + Python deps (used at deploy)
│   ├── server.js                   # Express app, CORS, routes, /health
│   └── .env
├── supabase-schema.sql             # Base tables (users, processing_logs)
├── supabase_migration.sql          # Google OAuth columns (supabase_user_id, etc.)
├── supabase-license-migration.sql  # license_keys table + users.license_key_id
└── README.md
```

---

## PDF Processing Pipeline

Implemented in [backend/python/process_pdfs.py](backend/python/process_pdfs.py). Invoked as:

```bash
python process_pdfs.py slip.pdf report.pdf output_folder
```

1. **Slip PDF → slips**
   - Each page is rendered to an image at **150 DPI** (PyMuPDF).
   - Three fixed, **DPI-independent region ratios** crop the 3 slips per page, so results are identical at any resolution.
   - Light whitespace trim per slip → saved as lossless PNG.

2. **Report PDF → reports**
   - Each page rendered at 150 DPI.
   - OpenCV auto-detects the content area and removes white margins.
   - Saved as one PNG per page.

3. **Merge**
   - Each slip is paired with the report of the same index.
   - Both are resized to a common width and stacked on a white canvas.
   - The canvas is written into a single `final_output.pdf` **incrementally** (one page at a time) with compression (`garbage=4, deflate=True`), so memory never grows with page count.

### Memory & performance design

Because the target host (Render free tier) has only **512 MB RAM** and a **5-minute hard timeout**, the pipeline is deliberately frugal:

- **Generator-based, one-page-at-a-time rendering** (`pdf_page_generator`) instead of loading the whole PDF.
- **Incremental PDF assembly** with `fitz` instead of holding all pages in RAM.
- Explicit `gc.collect()` after every page.
- **150 DPI** is the verified stable default (200 DPI risks hitting the timeout on free-tier CPUs).
- Each page is wrapped in `try/except` so one bad page does not fail the whole job.

---

## Authentication & Licensing

- **Login:** Google OAuth handled entirely by Supabase. The frontend never sees a password.
- **Token exchange:** after redirect, the frontend sends the Supabase access token to `POST /auth/google`. The backend verifies it, creates/updates the user row, and returns the user profile + `license_status`.
- **Per-request auth:** `authenticateToken` re-verifies the token on every protected call and attaches `req.user`.
- **License gate:** `requireActiveLicense` blocks upload/process endpoints unless the user has an active (non-expired, non-revoked) license.
- **Licenses:** 30-day keys in `XXXX-XXXX-XXXX-XXXX` format. Statuses: `unused → active → expired` (or `revoked`). Expiry is evaluated lazily on each check and persisted.

---

## Database Schema

### `users`
| Column | Type | Notes |
| --- | --- | --- |
| `id` | UUID (PK) | Internal user id |
| `email` | TEXT (unique) | From Google |
| `supabase_user_id` | TEXT (unique) | Supabase auth id |
| `display_name` | TEXT | Google full name |
| `avatar_url` | TEXT | Google avatar |
| `last_login` | TIMESTAMPTZ | Updated on each login |
| `pdf_limit` | INTEGER | Default 100 |
| `pdf_used` | INTEGER | Incremented by 2 per job |
| `plan_expiry` | TIMESTAMP | Legacy plan field |
| `is_active` | BOOLEAN | Default `true` |
| `license_key_id` | UUID → `license_keys.id` | Active license |
| `created_at` | TIMESTAMP | |

> `password_hash` was **dropped** — Google OAuth users have no password.

### `license_keys`
| Column | Type | Notes |
| --- | --- | --- |
| `id` | UUID (PK) | |
| `key` | TEXT (unique) | `XXXX-XXXX-XXXX-XXXX` |
| `status` | TEXT | `unused` · `active` · `expired` · `revoked` |
| `created_at` / `activated_at` / `expires_at` | TIMESTAMPTZ | |
| `assigned_user_id` | UUID → `users.id` | |
| `assigned_email` | TEXT | |

### `processing_logs`
| Column | Type |
| --- | --- |
| `id` | UUID (PK) |
| `user_id` | UUID → `users.id` |
| `pdf_count` | INTEGER |
| `processing_time` | NUMERIC (seconds) |
| `processed_at` | TIMESTAMP |

**Migrations to run (Supabase SQL Editor, in order):**
1. `supabase-schema.sql`
2. `supabase_migration.sql`
3. `supabase-license-migration.sql`

---

## API Endpoints

All protected routes require `Authorization: Bearer <supabase_access_token>`.

### Auth
| Method | Route | Auth | Description |
| --- | --- | --- | --- |
| POST | `/auth/google` | none | Verify Supabase token, upsert user, return profile + license status |

### Upload
| Method | Route | Auth | Description |
| --- | --- | --- | --- |
| POST | `/upload/slips` | token + active license | Upload slip PDF (field `slips`, header `X-Session-Id`) |
| POST | `/upload/reports` | token + active license | Upload report PDF (field `reports`, header `X-Session-Id`) |

### Processing
| Method | Route | Auth | Description |
| --- | --- | --- | --- |
| POST | `/process` | token + active license | Run the Python pipeline; returns `downloadUrl` |

### Usage
| Method | Route | Auth | Description |
| --- | --- | --- | --- |
| GET | `/usage` | token | Current user's quota/usage |

### License
| Method | Route | Auth | Description |
| --- | --- | --- | --- |
| POST | `/license/activate` | token | Activate a key (`{ key }`) |
| GET | `/license/status` | token | Current license status + days remaining |

### Admin
| Method | Route | Auth | Description |
| --- | --- | --- | --- |
| POST | `/admin/login` | none | Exchange `{ username, password }` for an 8h admin JWT |
| GET | `/admin/stats` | admin JWT | License + user counts |
| GET | `/admin/licenses` | admin JWT | List all keys |
| POST | `/admin/licenses/generate` | admin JWT | Generate a new unused key |
| POST | `/admin/licenses/revoke` | admin JWT | Revoke a key (`{ id }`) |
| DELETE | `/admin/licenses/:id` | admin JWT | Delete an **unused** key |

### Utility
| Method | Route | Description |
| --- | --- | --- |
| GET | `/health` | Health check (used by uptime monitors / Render) |
| GET | `/` | Service banner |

---

## Setup Instructions

### Prerequisites
- Node.js 18+
- Python 3.10+
- A Supabase project
- A Google Cloud OAuth client

### 1. Supabase

1. Create a project at [supabase.com](https://supabase.com/).
2. In **SQL Editor**, run `supabase-schema.sql`, then `supabase_migration.sql`, then `supabase-license-migration.sql`.
3. Create a **Storage bucket** named `pdfs` (public read).
4. Copy the **Project URL**, **anon key** and **service_role key** (Settings → API).

### 2. Backend

```bash
cd backend
npm install

# Python dependencies
cd python
pip install -r requirements.txt
cd ..

# Configure environment variables
#   Edit backend/.env with your Supabase + admin credentials
```

### 3. Frontend

```bash
cd frontend
npm install

# Configure environment variables
#   Edit frontend/.env.local with your API URL + Supabase keys
```

### 4. Run (development)

**Backend** (port 5000):
```bash
cd backend
npm run dev
```

**Frontend** (port 3000):
```bash
cd frontend
npm run dev
```

Then open http://localhost:3000 and sign in with Google.

> The backend spawns the system Python (`python` on Windows, `python3` elsewhere). Ensure the Python deps above are installed in that interpreter.

---

## Environment Variables

**Backend — `backend/.env`**
```ini
PORT=5000
NODE_ENV=development

SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
JWT_SECRET=your_jwt_secret

# Admin panel
ADMIN_USERNAME=admin
ADMIN_PASSWORD=change_me
ADMIN_JWT_SECRET=your_admin_jwt_secret

# Extra allowed frontend origins (optional, comma-separated).
# *.vercel.app and localhost:3000 are allowed by default.
FRONTEND_URL=https://your-frontend.vercel.app
```

**Frontend — `frontend/.env.local`**
```ini
NEXT_PUBLIC_API_URL=http://localhost:5000
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

> In production, set `NEXT_PUBLIC_API_URL` to your Render backend URL (not localhost).

---

## Google OAuth Setup

Login fails with CORS/503 errors unless **all three** of the following are configured.

### A. Google Cloud Console
1. Create an OAuth 2.0 **Web application** client.
2. **Authorized JavaScript origins** — add:
   - `http://localhost:3000`
   - `https://<your-frontend>.vercel.app`
3. **Authorized redirect URIs** — add your Supabase callback:
   - `https://<your-project-ref>.supabase.co/auth/v1/callback`
4. Copy the **Client ID** and **Client Secret**.

### B. Supabase Dashboard → Authentication → Providers → Google
1. Enable Google and paste the Client ID + Client Secret.
2. **Authentication → URL Configuration:**
   - **Site URL:** `https://<your-frontend>.vercel.app`
   - **Redirect URLs:** add `https://<your-frontend>.vercel.app/auth/callback` and `http://localhost:3000/auth/callback`.

### C. Backend CORS
The backend sends CORS headers dynamically: it allows any `*.vercel.app` origin, `localhost:3000/3001`, and anything in `FRONTEND_URL`. Add a custom domain to `FRONTEND_URL` if needed.

---

## Deployment

### Frontend → Vercel
1. Import the repo, set the **root directory** to `frontend`.
2. Add env vars: `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`.
3. Deploy.

### Backend → Render
1. Create a **Web Service**, set the root directory to `backend`.
2. **Build command:** `npm run build` (runs [backend/build.js](backend/build.js) — installs Node + Python deps into `python_packages`).
3. **Start command:** `node server.js` (or `bash start.sh`).
4. Add all backend env vars from the section above.
5. Deploy.

> `build.js` installs Python packages into a local `python_packages` folder, which `process_pdfs.py` adds to `sys.path` at runtime — no global Python setup required on the host.

---

## Free-Tier Limits & Performance Tuning

These constraints shaped the design:

| Constraint | Value | How it's handled |
| --- | --- | --- |
| Render RAM | 512 MB | One-page-at-a-time rendering + incremental PDF merge |
| Python timeout | 5 minutes (`PYTHON_TIMEOUT_MS`) | 150 DPI default; per-page error isolation |
| Upload size | 50 MB per file | Multer limit in `uploadController.js` |
| Render sleep | 15 min idle | External keep-alive (see below) |
| Temp lifetime | 5 minutes | Server + Supabase files auto-deleted |

**On page count:** the practical limit is now **time**, not RAM. With incremental merging, roughly **30–40 pages per job** is the reliable ceiling before risk of hitting the 5-minute timeout. Very large PDFs may need higher `PYTHON_TIMEOUT_MS` (not possible on free tier) or a reduced DPI.

---

## Keeping Render Awake

Render's free web services **spin down after 15 minutes of inactivity**; the next request triggers a 30–60s cold start that can surface as a **503**. Because a sleeping service cannot ping itself, the ping must be **external**.

The backend already exposes `GET /health` for this purpose.

**Recommended: UptimeRobot**
1. Sign up at [uptimerobot.com](https://uptimerobot.com).
2. **Add New Monitor → HTTP(s)**.
3. URL: `https://<your-service>.onrender.com/health`
4. Interval: **5–10 minutes** (must be under 15 min).
5. Save.

Alternatives: **cron-job.org** (10-min schedule) or a **GitHub Actions** scheduled workflow that curls `/health`.

> **Quota:** Render Free allows 750 instance-hours/month; a full month is ≤744 hours, so a **single** always-on service fits. Keep only one always-on free service.

---

## Admin Panel

- URL: `/admin-login` → `/admin`.
- Credentials come from `ADMIN_USERNAME` / `ADMIN_PASSWORD` in `backend/.env`.
- Default (development): `admin` / `admin123` — **change before production**.
- Admin sessions use a separate JWT (`ADMIN_JWT_SECRET`), valid for 8 hours.
- Capabilities: generate keys, revoke active keys, delete unused keys, view stats.

---

## License

MIT
