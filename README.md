# Vyapaar AI

Vyapaar AI is a small-business operations dashboard with a browser UI, a FastAPI backend, and a Node.js service for ledger and collections workflows. The main runtime reads the checked-in CSV, SQLite, and Excel data files and exposes KPI, reporting, inventory, customer, supplier, expense, payment, and voice/AI integration features. The `frontend/` directory is a separate Next.js starter and is not used by the top-level dashboard runtime.

## Verified features

- Browser dashboard with navigation for KPIs, sales analytics, products, customers, suppliers, inventory, expenses, payments, forecasts, recommendations, and collections.
- FastAPI routes in `api.py` for dashboard data, SQLite-backed reports, ledger operations, collections proxying, voice-call flows, speech-to-text, and optional AI/advisor integrations.
- Express routes in `server.js` for collections and ledger operations, Excel workbook updates, workbook backups, and optional payment-reminder email.
- CSV datasets are imported into `sme_data.db` by the Python service; Excel workbooks under `data/` are used for ledger and collections workflows.
- Optional integrations for Gemini, NVIDIA, Sarvam, Gnani, DronaHQ, and Bolna-style voice agents, configured through environment variables.

## Tech stack

- Python 3, FastAPI, Uvicorn, SQLite, pandas, openpyxl, requests, and `python-dotenv`
- Node.js, Express, ExcelJS, node-fetch, Nodemailer, and `dotenv`
- Vanilla HTML, CSS, and JavaScript for the primary dashboard
- Optional Docker/Render deployment via `Dockerfile`, `start.sh`, and `render.yaml`

## Repository structure

```text
.
├── api.py                 # FastAPI app and data/integration routes
├── server.js              # Express ledger and collections service
├── index.html             # Primary dashboard page
├── app.js                 # Dashboard behavior and API calls
├── styles.css             # Dashboard styles
├── data/                  # Runtime Excel workbooks
├── *.csv                  # Seed business datasets
├── sme_data.db            # Checked-in SQLite data store
├── frontend/              # Separate Next.js starter app (not wired to api.py)
├── hardware/              # Kiosk service notes and boot script
├── email farud/           # Email-related sample data and notes
├── README_COLLECTIONS.md  # Collections integration details
├── requirements.txt       # Python dependencies
├── package.json           # Node dependencies and start script
├── start.sh               # Starts both backend services
└── Dockerfile             # Container image definition
```

## Setup

Python 3.10+ and Node.js/npm are required. From the repository root:

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
npm ci
cp .env.example .env
```

The `.env` file is optional for viewing the local dashboard, but provider-backed voice, AI, speech, SMTP, and protected webhook features require the corresponding values. Keep real keys, tokens, passwords, and phone numbers out of Git. The source currently contains development fallback phone numbers; replace them with explicit environment settings before enabling outbound calls.

## Run locally

Run the services in separate terminals from the repository root:

```bash
# Terminal 1: Node.js collections and Excel service
npm start
```

```bash
# Terminal 2: FastAPI dashboard and API
. .venv/bin/activate
python api.py
```

Open <http://localhost:8080/>. The Python service uses `PORT` (default `8080`), and the Node service uses `NODE_PORT` (default `3000`). `start.sh` starts both services together and is used by the Docker/Render configuration:

```bash
./start.sh
```

## Configuration

The main variables are listed in `.env.example`:

- `PORT`, `NODE_PORT`: service ports.
- `VOICE_API_KEY` or the supported Bolna-compatible names plus agent IDs: voice calls and status syncing.
- `LEDGER_SECRET`: bearer-token protection for selected ledger and collections routes.
- `GEMINI_API_KEY`, `NVIDIA_API_KEY`, `SARVAM_API_KEY`, `GNANI_API_KEY`, `DRONAHQ_WEBHOOK_URL`, and `DRONAHQ_API_KEY`: optional AI and speech integrations.
- `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, and `FROM_EMAIL`: optional reminder email delivery.
- `DEFAULT_CUSTOMER_PHONE`, `DEFAULT_SUPPLIER_PHONE`, `OWNER_PHONE`, and `TEST_MODE`: call routing and test behavior.

See [README_COLLECTIONS.md](README_COLLECTIONS.md) for collections-specific webhook and API examples. Workbook and database files contain business-like sample data; back them up before testing write endpoints.

## Checks

There is no checked-in unit-test suite or top-level test script. The lightweight syntax checks are:

```bash
node --check server.js
node --check app.js
python -m py_compile api.py
```

## Images

The repository includes [logo.png](logo.png), which is used as the project logo asset. No application screenshots are checked in.

## Status and limitations

The top-level dashboard and backend are a working prototype with substantial implemented code, but they are not presented as production-ready. Provider credentials and external services are required for voice/AI flows, the services write to local SQLite/Excel files, and there is no automated test suite. The `frontend/` Next.js app still contains the default starter page and should not be treated as an alternate implementation of the dashboard.
