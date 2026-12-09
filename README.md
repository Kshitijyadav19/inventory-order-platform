# 📦 Inventory & Order Management Platform
## 🚀 Live Demo

- **[Frontend – Live Website](https://inventory-order-platform.vercel.app)**
- **[Backend – Render](https://inventory-order-platform.onrender.com)**
- **[API Documentation – Swagger](https://inventory-order-platform.onrender.com/docs)**

> **Note:** The backend is hosted on Render's free tier. It may take some time to respond after a period of inactivity.

> Note: The backend is hosted on Render's free tier, so the first request after inactivity may take some time to respond.

A full-stack inventory and order management application built to manage products, warehouses, stock allocation, customer orders, and payment processing.

Built with **FastAPI, React, PostgreSQL, and SQLAlchemy**, this project demonstrates backend API development, database management, authentication, inventory workflows, and payment integration.

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.x-blue?logo=python](https://img.shields.io/badge/Python-3.x-blue?logo=python)" />   \<img src="[https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi)" />   \<img src="[https://img.shields.io/badge/React-Frontend-61DAFB?logo=react](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react)" />   \<img src="[https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql)" />   \<img src="[https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker)" />   \<img src="[https://img.shields.io/badge/License-MIT-green](https://img.shields.io/badge/License-MIT-green)" /> \</p>

---

## 📌 Overview

The Inventory & Order Management Platform provides a centralized system for managing inventory and order-related operations.

It includes a REST API developed with FastAPI and a React-based frontend. The backend uses PostgreSQL for persistent storage and SQLAlchemy as the ORM.

The application supports inventory tracking across warehouses, stock allocation during order processing, authenticated order management, and Razorpay payment verification in test mode.

## ✨ Key Features

### 🔐 Authentication & Security

- JWT-based user authentication.
- Password hashing using Argon2.
- Protected API endpoints.
- User-specific order access.

### 📦 Product Management

- Create and manage products.
- Product information and inventory-related operations.
- Product listing and retrieval.

### 🏬 Warehouse & Inventory Management

- Warehouse management.
- Inventory tracking across warehouses.
- Stock allocation for orders.
- Inventory transaction history.
- Stock reservation and restoration during order cancellation.

### 🛒 Order Management

- Create and manage customer orders.
- Associate orders with authenticated users.
- Track order status.
- Allocate available inventory across warehouses.
- Transaction-safe stock operations.

### 💳 Payment Integration

- Razorpay Test Mode integration.
- Razorpay order creation.
- Payment signature verification.
- Webhook signature verification.
- Payment and order status updates.
- Protection against repeated payment confirmation processing.

### ☁️ Optional File Storage

- AWS S3 upload and download URL endpoints.
- Private object storage design.
- Short-lived pre-signed download URLs.
- User-specific file access checks.

*Note: S3 functionality is optional and requires separate AWS configuration. AWS deployment is not included.*

### ⚙️ Background Task Infrastructure

- Redis integration.
- Celery worker configuration.
- Health-check task scaffold.

*Business notifications and email delivery are not implemented yet.*

### 🧪 Testing & Database Management

- Pytest-based automated tests.
- SQLAlchemy ORM.
- Alembic database migrations.
- PostgreSQL database.

---

## 🛠️ Tech Stack

| Category         | Technologies            |
| ---------------- | ----------------------- |
| Backend          | Python, FastAPI         |
| Frontend         | React, Vite, JavaScript |
| Database         | PostgreSQL              |
| ORM              | SQLAlchemy              |
| Migrations       | Alembic                 |
| Authentication   | JWT, Argon2             |
| Payment Gateway  | Razorpay Test Mode      |
| Background Tasks | Redis, Celery           |
| File Storage     | AWS S3 (Optional)       |
| Containerization | Docker, Docker Compose  |
| Testing          | Pytest                  |
| Version Control  | Git, GitHub             |

---

## 🏗️ Application Architecture

The application follows a frontend-backend architecture.

```text
             React Frontend
                   |
                   | HTTP Requests
                   v
             FastAPI Backend
                   |
       +-----------+-----------+
       |           |           |
       v           v           v
   PostgreSQL   Razorpay    AWS S3
   Database     Payments   (Optional)
       |
       v
   SQLAlchemy
       |
       v
   Alembic Migrations

   Redis + Celery
   Background Task Infrastructure
```

---

## 📂 Project Structure

```text
inventory-order-platform/
│
├── app/
│   ├── main.py
│   ├── models.py
│   ├── schemas.py
│   ├── database.py
│   ├── auth.py
│   ├── payments.py
│   └── ...
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── ...
│
├── migrations/
│   └── versions/
│
├── tests/
│
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── alembic.ini
├── requirements.txt
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- Python
- Node.js and npm
- PostgreSQL
- Git

Docker Desktop is optional if you prefer running the application using Docker Compose.

### 1. Clone the Repository

```bash
git clone https://github.com/Kshitijyadav19/inventory-order-platform.git

cd inventory-order-platform
```

### 2. Create a Python Virtual Environment

**Windows:**

```bash
py -m venv venv
venv\Scripts\activate
```

### 3. Install Backend Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create your local environment file:

```bash
copy .env.example .env
```

Update `.env` with your local configuration.

Configure the required database URL and a secure JWT secret. Add Razorpay credentials only if you want to test payment functionality.

**Important:** Never commit your `.env` file or real credentials to GitHub.

### 5. Run Database Migrations

Make sure PostgreSQL is running and the database is configured.

```bash
alembic upgrade head
```

### 6. Start the FastAPI Backend

```bash
python -m uvicorn app.main:app --reload
```

Backend:

```text
http://127.0.0.1:8000
```

Interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

---

## 💻 Run the React Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend:

```text
http://127.0.0.1:5173
```

The frontend communicates with the backend through the Vite development proxy.

---

## 🐳 Run with Docker Compose

If Docker Desktop is installed and running:

1. Create `.env` from `.env.example`.
2. Configure the required environment variables.
3. Start the application services:

```bash
docker compose up -d --build
```

Check running services:

```bash
docker compose ps
```

View API logs:

```bash
docker compose logs -f api
```

Stop the services:

```bash
docker compose down
```

---

## 💳 Razorpay Test Mode

The application includes Razorpay Test Mode payment integration.

To test payments:

1. Create a Razorpay account.
2. Switch to Test Mode.
3. Generate test API credentials.
4. Configure the Razorpay variables in `.env`.
5. Create an order through the application.
6. Initiate a Razorpay payment.
7. Verify the payment signature through the backend.

No real money is involved when using Razorpay Test Mode.

Payment endpoints require valid Razorpay configuration. Without credentials, those endpoints are unavailable while the other API functionality remains usable.

---

## 🧪 Running Tests

Run the automated test suite:

```bash
python -m pytest -q
```

The tests cover application and payment-security scenarios.

For integration testing, use a separate test database. Never run tests against a database containing important production data.

---

## 🗄️ Database Migrations

This project uses Alembic to manage database schema changes.

Apply migrations:

```bash
alembic upgrade head
```

Check the current migration:

```bash
alembic current
```

---

## 🔒 Security Considerations

- Passwords are hashed before storage.
- JWT tokens are used for authentication.
- Payment signatures are verified on the backend.
- Webhook signatures are validated.
- Order access is scoped to the authenticated user.
- S3 objects are designed to remain private.
- Environment variables are used for sensitive configuration.

**Development scope:** This is a portfolio project, not production-certified software. Additional authorization hardening, payment reconciliation, concurrency testing, monitoring, rate limiting, backups, and security review are needed before handling real customer traffic.

---

## 🎯 What I Learned

Through this project, I gained practical experience with:

- Building REST APIs using FastAPI.
- Designing relational database models with SQLAlchemy.
- Implementing JWT authentication.
- Managing database schema changes using Alembic.
- Handling inventory allocation and order workflows.
- Working with database transactions and stock consistency.
- Integrating a payment gateway using Razorpay Test Mode.
- Connecting a React frontend with a Python backend.
- Writing automated tests using Pytest.
- Configuring Docker Compose, Redis, and Celery infrastructure.

---

## 👨‍💻 Author

**Kshitij Yadav**

- GitHub: [@Kshitijyadav19](https://github.com/Kshitijyadav19)

---

⭐ If you find this project interesting, feel free to explore the repository!
