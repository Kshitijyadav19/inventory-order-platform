# Inventory & Order Management Platform

A full-stack inventory and order management system built with **FastAPI, PostgreSQL, React and Razorpay (test mode)**. It handles products, warehouses, stock levels, orders and online payments, and keeps stock consistent with database transactions and row-level locking.

> **Live demo:** _coming soon_ &nbsp;|&nbsp; **API docs:** _coming soon_ (`/docs`)

<!-- Add 3-4 screenshots here: dashboard, create order, Razorpay checkout, Swagger /docs
![Dashboard](docs/screenshots/dashboard.png)
![Swagger](docs/screenshots/swagger.png)
-->

## Highlights

- **30 REST endpoints** for auth, products, warehouses, inventory, orders and payments, with auto-generated Swagger / OpenAPI docs
- **Safe stock handling:** order creation, cancellation, stock movements and payments run inside PostgreSQL transactions with row-level locks (`SELECT ... FOR UPDATE`) to prevent overselling and double processing
- **Exact stock restore on cancel:** each order stores its inventory allocations, so cancelling restores the same stock that was reserved
- **Inventory ledger:** every stock in/out movement is recorded and can be listed per inventory record
- **Secure auth:** JWT bearer tokens, Argon2 password hashing, orders scoped to the logged-in user
- **Razorpay (test mode):** payment order creation, HMAC-SHA256 signature verification for checkout and webhooks, idempotent payment confirmation
- **React + Vite frontend** for products, inventory, orders and Razorpay checkout
- **11 Alembic migrations**, Dockerfile and Docker Compose setup, Pytest tests

## Tech Stack

| Layer | Technologies |
|---|---|
| Backend | Python, FastAPI, Pydantic |
| Database | PostgreSQL, SQLAlchemy ORM, Alembic |
| Auth | JWT (PyJWT), Argon2 (pwdlib) |
| Payments | Razorpay (test mode) |
| Frontend | React, Vite |
| DevOps | Docker, Docker Compose |
| Testing | Pytest |

## API Overview

Interactive docs are available at `http://127.0.0.1:8000/docs` once the API is running.

| Area | Endpoints |
|---|---|
| Auth | `POST /register`, `POST /login`, `GET /me` |
| Products | `POST /products`, `GET /products`, `GET /products/{id}`, `PUT /products/{id}`, `DELETE /products/{id}` |
| Warehouses | `POST /warehouses`, `GET /warehouses`, `GET /warehouses/{id}`, `PUT /warehouses/{id}`, `DELETE /warehouses/{id}` |
| Inventory | `POST /inventory`, `GET /inventory`, `GET /inventory/{id}`, `PUT /inventory/{id}`, `DELETE /inventory/{id}` |
| Stock movements | `POST /inventory/movement`, `GET /inventory/{id}/transactions` |
| Orders | `POST /orders`, `GET /orders`, `GET /orders/{id}`, `POST /orders/{id}/cancel` |
| Payments | `POST /orders/{id}/payments/razorpay`, `POST /payments/razorpay/verify`, `POST /webhooks/razorpay` |
| Files (optional) | `POST /files/s3`, `GET /files/s3/download-url` |
| Meta | `GET /` |

## How It Works

**Preventing overselling.** When an order is created, the inventory rows for the ordered products are locked with `SELECT ... FOR UPDATE` inside a single transaction. Stock is checked and reserved before the transaction commits, so two simultaneous orders cannot reserve the same units.

**Cancelling orders.** Each order saves the exact inventory records and quantities it reserved (`order_inventory_allocations`). On cancel, those quantities are added back to the same records. Orders created before this table existed have no allocation history, so their cancellation is deliberately blocked instead of guessing.

**Payments.** The backend creates the Razorpay order, the frontend completes checkout, and the backend verifies the returned signature (HMAC-SHA256) before marking anything as paid. The webhook endpoint verifies its own signature, locks the payment and order rows, and ignores repeated events. Payment status is never trusted from the client.

## Project Structure

```text
inventory-order-platform/
├── app/            # FastAPI app, models, payment and storage helpers
├── migrations/     # Alembic migrations
├── frontend/       # React + Vite dashboard
├── tests/          # Pytest tests
├── Dockerfile
├── docker-compose.yml
├── alembic.ini
└── requirements.txt
```

## Getting Started

### Option A: Docker Compose

1. Install and start Docker.
2. Copy the environment file:
   - Windows: `copy .env.example .env`
   - Linux / macOS: `cp .env.example .env`
3. Edit `.env`:
   - Set a long random `POSTGRES_PASSWORD`.
   - Set `DATABASE_URL` with the **same password** and the host **`db`** (the Compose service name), not `localhost`.
   - Generate a `JWT_SECRET_KEY`:
     `python -c "import secrets; print(secrets.token_urlsafe(48))"`
4. Start everything: `docker compose up -d --build`
5. Open Swagger at http://127.0.0.1:8000/docs
6. Useful commands: `docker compose ps`, `docker compose logs -f api`

### Option B: Local PostgreSQL

1. Create and activate a virtual environment:
   - Windows: `py -m venv venv` then `venv\Scripts\activate`
   - Linux / macOS: `python3 -m venv venv` then `source venv/bin/activate`
2. Install dependencies: `python -m pip install -r requirements.txt`
3. Copy `.env.example` to `.env`, set `DATABASE_URL` for your local PostgreSQL (host `localhost`) and a random `JWT_SECRET_KEY`.
4. Run migrations: `alembic upgrade head`
5. Start the API: `python -m uvicorn app.main:app --reload`

### Run the React frontend

Start the backend first, then in a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open http://127.0.0.1:5173. The frontend talks to the API through the Vite development proxy.

## Running Tests

```bash
python -m pip install -r requirements.txt
python -m pytest -q
```

The current tests cover Razorpay checkout and webhook signature verification, rejection of invalid webhook signatures, and handling of unsupported webhook events.

## Razorpay Test Mode (no real money)

1. In the Razorpay dashboard, switch to **Test Mode** and create test API keys.
2. Put `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` and a separate `RAZORPAY_WEBHOOK_SECRET` in `.env`.
3. Create an order with `POST /orders`.
4. Create the payment order with the authenticated `POST /orders/{order_id}/payments/razorpay`.
5. Complete checkout in the frontend; the returned signature fields are sent to `POST /payments/razorpay/verify`.
6. To test webhooks locally, use a temporary secure tunnel and point the Razorpay webhook to it.

Without Razorpay credentials the payment endpoints return `503`; the rest of the API keeps working.

## Optional Features

**Private AWS S3 file storage.** The API includes authenticated upload (`POST /files/s3`, max 10 MB, server-side encryption) and short-lived presigned download links (5 minutes). Users can only create links for their own uploads. It is optional and disabled until you set `AWS_REGION` and `S3_BUCKET_NAME` and configure AWS credentials locally. Keep the bucket private and never commit AWS keys.

**Redis and Celery.** Docker Compose starts Redis and a Celery worker. The worker currently contains a health-check task only and is set up for future background jobs such as low-stock notifications.

## Database Migrations

Run `alembic upgrade head` for a new database, and back up existing databases before migrating. The latest migration adds order-to-inventory allocation records.

## Limitations & Roadmap

This is a portfolio project and is not production-hardened. Planned improvements:

- [ ] Role-based authorization for write endpoints
- [ ] Concurrency tests for order creation and cancellation
- [ ] Pagination and filtering on list endpoints
- [ ] Rate limiting and payment reconciliation
- [ ] Email / low-stock notifications through Celery
- [ ] Cloud deployment and CI pipeline

## Author

**Kshitij Yadav** &mdash; [GitHub](https://github.com/Kshitijyadav19)
