# FastAPI Backend

## Overview

This project is a REST API backend built with FastAPI. It uses SQLAlchemy as the ORM, PostgreSQL for data storage, and Alembic for database migrations.

The application is organized into separate routers for posts, users, authentication, and voting, making the codebase easier to maintain and extend.

## Tech Stack

| Component               | Purpose                               |
| ----------------------- | ------------------------------------- |
| Python 3.13.2           | Core programming language             |
| FastAPI                 | API framework                         |
| Uvicorn                 | ASGI server                           |
| SQLAlchemy              | ORM for database operations           |
| PostgreSQL              | Relational database                   |
| Alembic                 | Database migration management         |
| Pydantic Settings       | Environment configuration             |
| Docker & Docker Compose | Containerized development environment |

## Environment Configuration

Application settings are loaded using Pydantic Settings, typically from environment variables defined in a `.env` file.

### Required Environment Variables

| Variable                    | Description                      |
| --------------------------- | -------------------------------- |
| DATABASE_HOSTNAME           | Database host                    |
| DATABASE_PORT               | Database port                    |
| DATABASE_USERNAME           | Database username                |
| DATABASE_PASSWORD           | Database password                |
| DATABASE_NAME               | Database name                    |
| SECRET_KEY                  | Secret key used for JWT tokens   |
| ALGORITHM                   | JWT signing algorithm            |
| ACCESS_TOKEN_EXPIRE_MINUTES | Token expiration time in minutes |

### Example `.env`

```env
DATABASE_HOSTNAME=postgres
DATABASE_PORT=5432
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=password123
DATABASE_NAME=fastapi

SECRET_KEY=replace_with_real_secret_key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

**Note:** Do not commit `.env` files containing sensitive credentials.

## Running the Project

### Create and Activate a Virtual Environment

```bash
python -m venv venv
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Environment Variables

Create a `.env` file in the project root and provide the required values.

### Run the Application

```bash
uvicorn app.main:app --reload
```

The API will be available at:

```text
http://127.0.0.1:8000
```
