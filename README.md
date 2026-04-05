# fastgraph-api

> FastGraph API: FastAPI GraphQL backend with SQLAlchemy, pagination, and subscriptions

## ✨ Features
- JWT authentication with access + refresh tokens
- Role-based access control (admin/user)
- Full CRUD with pagination, search, and filtering
- Premium responsive UI with dark/light mode
- Real-time validation and error handling
- Audit logging and activity history
- Background jobs for long-running workflows
- Admin analytics dashboard with operational metrics
- Docker Compose for one-command startup
- Comprehensive README with API documentation
- Database migrations with Alembic/Flyway
- Health checks, readiness checks, and structured logging
- Production-oriented environment configuration

## 🧰 Tech Stack
Python, Flask, MongoDB, Redis

## 🏗️ Architecture
Three-tier architecture: Python, Flask backend, native frontend, PostgreSQL database. Containerized with Docker.

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/fastgraph-api
cd fastgraph-api

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
