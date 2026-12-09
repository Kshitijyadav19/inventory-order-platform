Inventory & Order Management Platform
A full-stack inventory and order management application built with FastAPI, PostgreSQL, SQLAlchemy, React and Vite. It includes warehouse-level stock tracking, order reservations, inventory movement history and a Razorpay payment workflow that can be configured with Razorpay Test Mode credentials.

The project is designed to run locally. It is not deployed to AWS. The codebase contains an optional private AWS S3 upload/download feature, but that feature requires separate AWS configuration and testing.
Features
Authentication
- User registration and login.
- JWT bearer-token authentication.
- Password hashing using Argon2 through pwdlib.
- Authenticated order access is scoped to the current user.
Product and warehouse management
- Create, view, update and delete products.
- Store product name, SKU, category, price and stock quantity.
- Create and view warehouses.
- Maintain inventory records for product/warehouse combinations.
- Enforce a unique product-and-warehouse pair.
Inventory operations
- Record stock-in and stock-out movements.
- Prevent stock-out operations when available quantity is insufficient.
- Maintain an inventory transaction history.
- Retrieve movement history for an inventory record.
Orders and stock reservations
- Create orders containing multiple products.
- Calculate order totals from product prices and requested quantities.
- Check available inventory before creating an order.
- Reserve stock across available inventory records.
- Store exact per-order inventory allocations.
- Cancel eligible pending orders and restore the exact quantities reserved by that order.
- Use database transactions and row-locking queries (SELECT ... FOR UPDATE) in critical stock and order operations.
Payments
- Razorpay order creation and checkout verification endpoints.
- Checkout signature verification using HMAC-SHA256.
- Webhook signature verification.
- Payment/order state checks and idempotency handling for repeated confirmation events.
- Designed to work with Razorpay Test Mode credentials; payment endpoints return a configuration error when the required keys are absent.
Optional file storage
- Private S3 upload endpoint for authenticated users.
- Upload size limit of 10 MB.
- Server-side encryption (AES256) on uploaded objects.
- Short-lived pre-signed download URLs (5 minutes).
- Download-key ownership checks.
- S3 is optional and is not configured by default. No AWS bucket, EC2 instance, RDS database or CloudWatch monitoring is provisioned by this project.
Frontend and supporting services
- React + Vite dashboard for products, warehouses, inventory and orders.
- Redis service in the local Docker Compose setup.
- Celery worker with a health-check task scaffold. Business notifications such as email or low-stock alerts are not implemented.
Tech Stack
Area	Technologies
Backend	Python, FastAPI, Uvicorn
API validation	Pydantic
Database	PostgreSQL
ORM	SQLAlchemy
Database migrations	Alembic
Authentication	JWT, OAuth2 password flow, pwdlib / Argon2
Payments	Razorpay SDK, HMAC-SHA256 signature verification
Background task foundation	Celery
Message broker / cache service	Redis
Optional object storage	AWS S3 via Boto3
Frontend	React, Vite, JavaScript
Testing	Pytest, FastAPI TestClient, HTTPX
Local services	Docker, Docker Compose


Architecture
React + Vite frontend
        |
        | HTTP requests (/api/*)
        v
FastAPI application
        |
        +---- PostgreSQL
        |       Products, warehouses, inventory,
        |       inventory transactions, orders,
        |       order items, users and payments
        |
        +---- Redis
        |       Celery broker / result backend
        |
        +---- Celery worker
        |       Health-check task scaffold
        |
        +---- Razorpay
        |       Payment order, checkout verification,
        |       signed webhook handling (when configured)
        |
        +---- AWS S3 (optional)
                Private file uploads and pre-signed downloads
Project Structure
inventory-order-platform/
├── app/
│   ├── main.py
│   ├── database.py
│   ├── models.py
│   ├── payments.py
│   ├── payment_security.py
│   ├── storage.py
│   ├── redis_client.py
│   ├── celery_app.py
│   └── tasks.py
├── frontend/
│   ├── src/
│   ├── package.json
│   └── vite.config.js
├── migrations/
│   └── versions/
├── tests/
│   ├── test_app.py
│   └── test_payment_security.py
├── .env.example
├── alembic.ini
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md
Getting Started
Prerequisites
- Python 3.12
- PostgreSQL 16 (if running without Docker)
- Node.js and npm (for the React frontend)
- Docker Desktop with Docker Compose (recommended for the backend services)
1. Clone the repository
git clone https://github.com/Kshitijyadav19/inventory-order-platform.git
cd inventory-order-platform
2. Configure environment variables
On Windows Command Prompt:
copy .env.example .env
On macOS/Linux:
cp .env.example .env
Edit .env and replace the placeholder values. At minimum, set:
- POSTGRES_PASSWORD to a strong local database password.
- The password in DATABASE_URL to the same value.
- JWT_SECRET_KEY to a long random secret.
Generate a JWT secret with:
python -c "import secrets; print(secrets.token_urlsafe(48))"
Do not commit .env or any real credentials.
3. Start backend services with Docker Compose
docker compose up -d --build
This starts:
- PostgreSQL
- Redis
- FastAPI API
- Celery worker
The API container applies Alembic migrations before starting the application.

Check service status:
docker compose ps
View API logs:
docker compose logs -f api
4. Start the React frontend
Open a second terminal in the project root:
cd frontend
npm install
npm run dev
Open the Vite URL shown in the terminal (normally http://127.0.0.1:5173).

The Vite development server proxies /api/* requests to the FastAPI server on port 8000.
5. Open API documentation
- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc
Running Without Docker
If you use an existing local PostgreSQL and Redis installation:
1. Create a PostgreSQL database for the project.
2. Copy .env.example to .env.
3. Update DATABASE_URL to use your local PostgreSQL host (usually localhost rather than the Docker service name db).
4. Update REDIS_URL, CELERY_BROKER_URL and CELERY_RESULT_BACKEND to point to your local Redis instance.
5. Create and activate a virtual environment, then install dependencies:
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

python -m pip install -r requirements.txt
Apply migrations and start the API:
alembic upgrade head
python -m uvicorn app.main:app --reload
Run the Celery worker in another terminal if you want to exercise the worker scaffold:
celery -A app.celery_app.celery_app worker --loglevel=info
Start the frontend separately using the commands in the previous section.
API Overview
The API is documented interactively at /docs. Main route groups include:
Area	Routes
Authentication	POST /register, POST /login, GET /me
Products	/products and /products/{product_id}
Warehouses	/warehouses and /warehouses/{warehouse_id}
Inventory	/inventory, /inventory/{inventory_id}, POST /inventory/movement
Inventory history	GET /inventory/{inventory_id}/transactions
Orders	POST /orders, GET /orders, GET /orders/{order_id}, POST /orders/{order_id}/cancel
Razorpay	POST /orders/{order_id}/payments/razorpay, POST /payments/razorpay/verify, POST /webhooks/razorpay
Optional S3	POST /files/s3, GET /files/s3/download-url


Use Swagger UI to inspect request schemas, response formats and authentication requirements.
Razorpay Test Mode
To test the payment flow:
1. Create or use a Razorpay account and switch the dashboard to Test Mode.
2. Add the test RAZORPAY_KEY_ID, RAZORPAY_KEY_SECRET and RAZORPAY_WEBHOOK_SECRET values to your local .env.
3. Restart the API.
4. Create an order and request its Razorpay payment order.
5. Complete the checkout using Razorpay test credentials and test payment details.
6. Submit the checkout response to the payment verification endpoint.
7. Configure a webhook endpoint in Razorpay Test Mode if you want to test webhook delivery.
Never use live payment keys for local testing or commit payment secrets to Git.
Optional AWS S3 Configuration
The S3 endpoints are optional and do not deploy the application to AWS.

To test them, you need to:
1. Create a private S3 bucket in your AWS account.
2. Configure a dedicated IAM identity with only the required access to that bucket.
3. Configure AWS credentials locally (for example, with the AWS CLI).
4. Set AWS_REGION and S3_BUCKET_NAME in .env.
5. Restart the API and call the authenticated S3 endpoints from Swagger UI.
The upload endpoint accepts a multipart form field named file and limits uploads to 10 MB. The download endpoint returns a pre-signed URL that expires after 5 minutes. Keep the bucket private and never place AWS access keys in source code or .env.example. AWS usage may incur charges.
Database Migrations
Apply migrations with:
alembic upgrade head
Review migration history with:
alembic history
Back up any database containing data before applying schema changes.
Tests
Install the project dependencies and run:
python -m pytest -q
The included tests cover payment signature validation and webhook request handling. Configure a valid, disposable test environment before running tests; do not point test runs at a database containing important data.
Security and Project Scope
- Keep .env, payment credentials, AWS credentials and database passwords out of Git.
- Use Razorpay Test Mode for development.
- The project is a local portfolio/development application, not a production-hardened service.
- Authorization is not consistently applied to every product, warehouse and inventory write route; do not treat the current API as production-ready multi-role access control.
- The Celery worker currently contains a health-check task scaffold; email and low-stock notification workflows are not implemented.
- S3 support is optional and requires independent AWS setup and verification.
- Production use would require a security review, complete authorization coverage, operational monitoring, backups, rate limiting, payment reconciliation and broader integration/concurrency testing.
License
Add a license file if you intend to distribute this project under a specific open-source license.
