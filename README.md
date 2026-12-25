# Vyapaar AI

This repository contains a browser-based small-business dashboard and its local APIs. The dashboard presents business metrics and operational views; the Python and Node.js services provide data APIs, voice/AI integration endpoints, collections actions, and ledger/Excel operations. The implementation is split across the top-level files rather than the separate Next.js app under `frontend/`.

## What is implemented

- **Dashboard:** `index.html`, `app.js`, `styles.css`, and `splash.css` provide views for KPIs, sales, products, customers, suppliers, inventory, expenses, payments, forecasts, and recommendations.
- **Python API:** `api.py` is a FastAPI application. Its routes cover dashboard data, chat and business-advisor tools, pricing and growth advice, fraud-guard actions, voice-agent calls and webhooks, speech-to-text, and ledger operations. Some integrations require provider configuration (see below).
- **Node.js service:** `server.js` is an Express application with collections and ledger endpoints. It uses ExcelJS for workbook operations and Nodemailer for optional payment-reminder email.
- **Local data:** the repository includes a SQLite database, CSV files, and Excel workbooks. The services use these checked-in files; there is no separate data download step.

## Architecture and entry points

| Component | Entry point | Default address / role |
|---|---|---|
| Dashboard and Python API | `api.py` | `http://localhost:8080/`; FastAPI serves the dashboard and API |
| Collections and ledger service | `server.js` | Port `3000`; FastAPI forwards collections requests to this service |
| Browser assets | `index.html`, `app.js`, `styles.css`, `splash.css` | Loaded by the dashboard served from the Python API |
| Workbook data | `data/collections.xlsx`, `data/ledger.xlsx` | Read and updated by the services |
| Separate frontend project | `frontend/` | Next.js app with its own package manifest; it is not the top-level dashboard runtime |

## Prerequisites

- Python 3 and `pip`
- Node.js and `npm`
- Git

## Run locally

Clone this repository and prepare the environment:

```bash
git clone https://github.com/adithya6845/Vyapaar-AI.git
cd Vyapaar-AI
cp .env.example .env
```

Review `.env` before running it. Replace sample values with your own configuration, especially phone numbers and provider credentials. Do not commit `.env`.

Install dependencies:

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
npm ci
```

Start both services in separate terminals from the repository root:

```bash
# Terminal 1: collections and ledger service
npm start
```

```bash
# Terminal 2: dashboard and Python API
. .venv/bin/activate
python api.py
```

Open `http://localhost:8080/` for the dashboard. The Python API defaults to port `8080` (`PORT`); the Node service defaults to port `3000` (`NODE_PORT`). The Python collections proxy also uses `NODE_PORT`.

## Configuration

The services load a root `.env` file. The checked-in `.env.example` lists the primary settings. Configure only the integrations you intend to use; external-service credentials are not needed simply to install the packages, but related calls need valid provider configuration.

| Setting | Used for |
|---|---|
| `PORT`, `NODE_PORT` | FastAPI and Node.js listen ports; defaults are `8080` and `3000`. |
| `VOICE_API_KEY` and agent IDs such as `COLLECTIONS_AGENT_ID`, `LEDGER_AGENT_ID`, `AGENT_ID_ADVISOR`, and `AGENT_ID_SUPPLIER` | Voice-provider API calls and the corresponding agents. The source accepts some alternate names as well. |
| `LEDGER_SECRET` | Bearer-token checks on ledger and collections webhook/update routes. |
| `GNANI_API_KEY` | Gnani speech-to-text requests. |
| `GEMINI_API_KEY`, `DRONAHQ_WEBHOOK_URL`, `DRONAHQ_API_KEY`, `NVIDIA_API_KEY`, `SARVAM_API_KEY` | Optional AI, advisor, and speech-provider integrations used by routes in `api.py`. |
| `DEFAULT_CUSTOMER_PHONE`, `DEFAULT_SUPPLIER_PHONE`, `OWNER_PHONE`, `TEST_MODE` | Phone targets and test behavior for voice/call flows. Review these settings before enabling outbound calls. |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS`, `FROM_EMAIL` | Optional SMTP delivery for payment-reminder email. |

Never publish real API keys, webhook tokens, SMTP passwords, or personal phone numbers. Treat workbook and database contents as business data and back them up before testing write operations.

## Tests and checks

There is no top-level test script or checked-in unit-test suite. Basic syntax checks for the main entry points are:

```bash
node --check server.js
python -m compileall -q api.py
```

These checks do not exercise provider integrations, API behavior, or workbook updates.

## Related documentation

- [Collections integration notes](README_COLLECTIONS.md)
- [Hardware kiosk notes](hardware/README.md)
