Lyftr AI – Backend Assignment

This project is a containerized FastAPI backend service built as part of the Lyftr AI backend assignment.
The goal is to simulate a production-style webhook API that ingests WhatsApp-like messages, stores them safely, and exposes useful APIs for listing, stats, health checks, and metrics.

🚀 Features

Webhook API with HMAC signature validation

Idempotent message ingestion (same message stored only once)

SQLite database (inside Docker volume)

Pagination and filtering for stored messages

Analytics endpoint for basic stats

Liveness & readiness health checks

Structured JSON logs

Prometheus-style /metrics endpoint

Fully Dockerized using Docker Compose

🛠 Tech Stack

Python

FastAPI

SQLite

Docker & Docker Compose

Pydantic (validation)

📁 Project Structure
.
├── app/
│   ├── main.py          # FastAPI app and routes
│   ├── models.py        # DB schema initialization
│   ├── storage.py       # Database operations
│   ├── logging_utils.py # Structured JSON logging
│   ├── metrics.py       # Prometheus metrics (optional)
│   └── config.py        # Environment config
│
├── tests/               # API tests
├── Dockerfile
├── docker-compose.yml
├── Makefile
└── README.md

⚙️ Environment Variables
Set these before running the app:
export WEBHOOK_SECRET="testsecret"
export DATABASE_URL="sqlite:////data/app.db"
export LOG_LEVEL="INFO"
⚠️ If WEBHOOK_SECRET is not set, the app will not become ready.

▶️ How to Run
Build and start the service:
make up

Stop and clean everything:
make down

View logs:
make logs

Run tests:
make test

The API will be available at:
http://localhost:8000


🔗 API Endpoints
1️⃣ POST /webhook
Ingests a WhatsApp-like message exactly once.
Headers
Content-Type: application/json
X-Signature: <HMAC-SHA256 signature>

Body
{
  "message_id": "m1",
  "from": "+919876543210",
  "to": "+14155550100",
  "ts": "2025-01-15T10:00:00Z",
  "text": "Hello"
}

Behavior
. Invalid or missing signature → 401
. Invalid payload → 422
. Valid new message → stored → 200
. Duplicate message_id → not stored again → 200

2️⃣ GET /messages
Lists stored messages with pagination and filters.
Query Params
. limit (default 50, max 100)
. offset (default 0)
. from
. since
. q (text search)

Response
{
  "data": [...],
  "total": 4,
  "limit": 2,
  "offset": 0
}

3️⃣ GET /stats
Returns basic analytics:
{
  "total_messages": 10,
  "senders_count": 3,
  "messages_per_sender": [
    { "from": "+919876543210", "count": 5 }
  ],
  "first_message_ts": "2025-01-10T09:00:00Z",
  "last_message_ts": "2025-01-15T10:00:00Z"
}

4️⃣ Health Checks
. GET /health/live → App is running
. GET /health/ready → DB is ready + secret is set

5️⃣ GET /metrics (Optional)
Prometheus-style metrics including:
HTTP request counts
Webhook processing results
Request latency

📊 Logging
One JSON log per request

Includes:
. timestamp
. request_id
. method
. path
. status
. latency
. Webhook logs also include:
. message_id
. duplicate flag
. result type

🧠 Design Decisions
HMAC Verification-
Signature is calculated using raw request body and WEBHOOK_SECRET with SHA-256.

Idempotency-
Enforced using a unique message_id primary key in SQLite.

Pagination-
total always represents total matching records (not just current page).

Stats-
Calculated using efficient SQL queries suitable for a few thousand rows.

🧪 Setup Used

VS Code

Docker

Copilot

Occasional ChatGPT prompts

✅ Notes

No external services used

All configs via environment variables

SQLite used as required

Designed to pass the provided evaluation script