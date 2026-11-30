# AuraCommerce 360

AuraCommerce 360 is a modular circular commerce application using React, Firebase Hosting, FastAPI, and Google Cloud Platform.

## Architecture

```text
Firebase Hosting / React
        |
        v
Cloud Run / FastAPI
        |
        +--> Vertex AI
        +--> BigQuery
        +--> Cloud SQL
        +--> Firestore
        +--> Cloud Storage
        +--> Looker Studio
```

Top-level modules:

| Folder | Purpose |
|---|---|
| `firebase_hosting/` | React and Vite web application |
| `cloud_run/` | FastAPI API gateway and routes |
| `vertex_ai/` | Gemini and forecasting services |
| `bigquery/` | Analytics and demand data services |
| `cloud_sql/` | User, tenant, and RBAC data services |
| `firestore/` | Product, shipment, and support data services |
| `cloud_storage/` | Return-photo storage services |
| `looker_studio/` | Dashboard configuration and documentation |

## Getting Started

### Prerequisites

- Python 3.10 or later
- Node.js 18 or later
- npm

### Backend

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m uvicorn cloud_run.main:app --reload --host 0.0.0.0 --port 8000
```

OpenAPI documentation: `http://localhost:8000/docs`

### Frontend

```powershell
cd firebase_hosting
npm install
npm run dev
```

The Vite development server uses `http://localhost:3000`.

## Preview Accounts

| Account | Password | Portal |
|---|---|---|
| `admin@auracommerce.io` | `Owner@123` | Owner |
| `seller@greencycle.com` | `Seller@123` | Consumer |
| `customer@gmail.com` | `Customer@123` | Customer |

Demo credentials are checked by `POST /api/v1/maas/auth/login` in `cloud_sql/services/maas/service.py`.

## Deployment

### Cloud Run

```powershell
gcloud run deploy auracommerce-backend --source . --region us-central1 --allow-unauthenticated --set-build-env-vars GOOGLE_ENTRYPOINT="uvicorn cloud_run.main:app --host 0.0.0.0 --port `$PORT"
```

### Firebase Hosting

```powershell
cd firebase_hosting
npm run build
firebase deploy --only hosting
```
