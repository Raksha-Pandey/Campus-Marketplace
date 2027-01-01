# Campus Marketplace — Final Application

An academic team project for a campus-focused buy/sell/lend/borrow marketplace, with a React frontend, a Node.js/Express API, MongoDB, and a separate FastAPI machine-learning service. This branch contains the final software application; the related [cloud deployment variant](https://github.com/Raksha-Pandey/Campus-Marketplace-Cloud) showcases AWS and MongoDB Atlas/Render integration.

## Main features

- Account authentication with college email/OTP and optional Google OAuth; profile and trust indicators.
- Browse, create, edit, and moderate listings; buy, sell, lend, and borrow workflows.
- Direct messages, watchlists, notifications, reviews, reports, and admin moderation/audit.
- Razorpay checkout flow with order creation, signature checks, reservations, webhook handling, and refunds; local development simulator.
- Local or Cloudinary image storage, multipart file upload validation, and optional location privacy controls.
- Price recommendation and fraud-risk assessment via a separate FastAPI service, with server-side fallback behavior.

## Architecture

```mermaid
flowchart LR
  U[Student / admin] --> F[React and Vite]
  F -->|REST API| A[Node.js / Express]
  A --> D[(MongoDB)]
  A --> M[FastAPI ML service]
  A --> S[Local / Cloudinary image storage]
  A --> P[Razorpay or dev simulator]
  M --> T[Pricing and fraud models]
```

## Repository structure

| Directory | Purpose |
| --- | --- |
| `src/` | React pages, components, hooks, API client and utilities |
| `server/` | Express routes, MongoDB/Mongoose models, middleware, scripts and tests |
| `ml-service/` | FastAPI, feature engineering, model training, saved metrics and tests |
| `public/` | Frontend static assets |

## Run locally

Use a compatible Node.js version (Node 22.12+ recommended), npm, and Python 3.11+. MongoDB can be local or a disposable in-memory instance; the latter may require downloading the MongoDB binary.

From the repository root:

```bash
npm ci
npm --prefix server ci
cp .env.example .env
cp server/.env.example server/.env
```

Edit only the local `server/.env`. Replace the three random-secret placeholders with separately generated values (for example, run `openssl rand -hex 32` for each). Do not commit them. The sample is intentionally configured for local development with in-memory MongoDB, console OTP, local image storage, and simulated payments. The server seeds demo data when the database is empty. To use a local MongoDB instance, set `USE_MEMORY_DB=false` and your own local `MONGODB_URI`.

Start the API and frontend in separate terminals:

```bash
npm run server
```

```bash
npm run dev
```

Open the local Vite URL shown in the terminal. The API health endpoint is `http://localhost:5001/api/health`.

### ML service

Create a virtual environment and install required packages:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r ml-service/requirements.txt
npm run ml:train
npm run ml:serve
```

On Windows, activate the virtual environment using the platform-specific command instead. The ML service listens on port 8000; `http://localhost:8000/health` reports model availability. Pretrained joblib binaries are intentionally not tracked; the training scripts regenerate them using the supplied synthetic data generator. The FastAPI startup code also attempts to regenerate missing models.

### Saved experiment results

The supplied metrics are from simulated/synthetic data, not real transactions.

| Model | Recorded test result |
| --- | --- |
| Quantile gradient boosting price model | MAE ₹333.99, MAPE 8.71%, RMSE ₹883.63, R² 0.986 |
| Isolation Forest fraud-risk model | ROC-AUC 0.9978, average precision 0.9739 |

See `ml-service/models_store/price_metrics.json` and `ml-service/models_store/fraud_metrics.json` for evaluation details. These numbers are saved project results; they are not an independently reproduced benchmark or proof of real-world performance. Fraud scoring is a review signal, not a determination of wrongdoing.

## Testing

```bash
npm run test:api
npm run test:ml
npm run build
```

The repository contains API and ML test suites. Full dependency installation, end-to-end checkout, real payments, production deployment, and live cloud health have not been independently verified in the current audit.

## Configuration and safety

- Do not commit `.env`, service-account keys, database exports, real transaction data, or provider credentials.
- The public example config intentionally has no SMTP, OAuth, Razorpay, or Cloudinary secrets. Configure your own provider credentials only in a private local environment or deployment secret store.
- Local OTP display, automatic demo accounts (including the admin account), and the payment simulator are for a disposable local development instance. Never expose this configuration publicly; production needs stronger auth/seeding rules, real secrets, HTTPS, configured CORS, and additional security review.
- The cloud variant is documented separately; no current live deployment is claimed here.

## Project status

Academic team project; this branch preserves the application source with public-safe configuration templates. Generated build output, local databases, model binaries, internal project journal and credentials are omitted. The original repository history is preserved.
