# 📦 Project Setup

---
# FastAPI Calculator + User System

## 📌 Project Overview
This project is a FastAPI backend application that demonstrates:
- REST API development using FastAPI
- SQLAlchemy ORM with PostgreSQL
- User model with password hashing and validation
- Pydantic schemas for request/response validation
- Unit and integration testing using pytest
- Dockerized development environment
- CI/CD pipeline using GitHub Actions

---

## ⚙️ Tech Stack
- FastAPI
- SQLAlchemy
- PostgreSQL
- Pydantic v2
- Pytest
- Docker & Docker Compose
- GitHub Actions

---

## 🚀 Quick Start

### 1. Clone Repository
```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO
```

### 2. Run with Docker
```bash
docker compose up --build
```
### 3. Open Application
API: http://localhost:8000
Swagger UI: http://localhost:8000/docs

### 🧮 API Endpoints
Calculator Routes
- GET /
- POST /add
- POST /subtract
- POST /multiply
- POST /divide

### 🗄️ Database
PostgreSQL is used as the database
- Default DB: fastapi_db

### 🧪 Running Tests
Run all tests
```bash
pytest -v
```

### 🧠 Features Implemented
User System (Backend Layer)
- SQLAlchemy User model
- Unique username & email constraints
- Password hashing (secure storage)
- Password verification function
- Timestamp tracking (created_at)

Validation
- Pydantic UserCreate schema
- Pydantic UserRead schema (excludes password)


### 🐳 Docker Notes

To reset everything:
```bash 
docker compose down -v
```
```bash
docker compose up --build
```

### 4. 🚀 FINAL SUBMISSION FLOW

You should now:

### Push to GitHub
```bash
git add .
git commit -m "final submission"
git push origin main
```

### ⚙️ CI/CD Pipeline

GitHub Actions automatically:

- Installs dependencies
- Runs pytest
- Verifies build integrity

### Push Docker image
```bash
docker login
docker build -t YOUR_USERNAME/fastapi-calculator-pydantic .
docker push YOUR_USERNAME/fastapi-calculator-pydantic
```

