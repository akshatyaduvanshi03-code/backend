# Unit 2 — Data Modeling and Authentication

**Student:** AKSHAT ADITYA SINGH  
**SAP ID:** 590018789  
**Course:** Backend Development (`CSFS3008P`)

## Overview

Unit 2 Python backend demonstrations covering SQLAlchemy relational modeling, HTTP Basic Authentication, and JWT authentication.

## Structure

- `Authentication/main.py` — FastAPI route (`/protected`) secured with `HTTPBasic` credentials verification
- `DataModel/` — SQLAlchemy ORM models (`Department`, `Student`, `Course`) backed by SQLite (`students.db`) with `main.py`, `Pipfile`, and `Pipfile.lock`
- `JWT_Authentication/` — JWT authentication modules (`auth.py`, `database.py`, `main.py`) with password hashing, token generation, and `/login` endpoint
- `Pipfile` — Python `3.13` Pipenv configuration
