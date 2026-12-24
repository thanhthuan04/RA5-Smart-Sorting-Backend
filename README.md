# RA5 Smart Sorting Backend

FastAPI bridge service connecting HiveMQ Cloud (MQTT/TLS `line/v1/*`) with the RA5 Smart Sorting Next.js dashboard. Designed for deployment on Render.

## Local Setup

```bash
python -m venv .venv
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env
uvicorn main:app --reload --port 8000
```

Health check: `GET http://localhost:8000/health`

## Render Deployment

- **Runtime:** Python 3 (`PYTHON_VERSION=3.11.9`)
- **Build Command:** `pip install -r requirements.txt`
- **Start Command:** `uvicorn main:app --host 0.0.0.0 --port $PORT` *(single worker)*
- **Environment Variables:** see `.env.example`
