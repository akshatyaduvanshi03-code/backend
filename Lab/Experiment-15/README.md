# Experiment 15 — Containerization of a Django Todo Application

**Student:** AKSHAT ADITYA SINGH  
**SAP ID:** 590018789  
**Course:** Backend Development (`CSFS3008P`)

## Aim

To package a Django To-Do CRUD application into a Docker image, publish container ports, and persist SQLite records using a host bind mount.

## Structure

- `index.html` — Experiment 15 overview page
- `REPORT.html` — Formatted HTML laboratory report
- `django_todo_app/` — Django application source, `Dockerfile`, `.dockerignore`, `requirements.txt`, `README.md`, `REPORT.md`, `docker-data/`, and `screenshots/`

## Quick Start

See [django_todo_app/README.md](./django_todo_app/README.md) for Docker build/run commands and Render deployment instructions:

```powershell
cd django_todo_app
docker build -t django-todo:v1 .
docker run -d --name django-todo -p 8080:8000 -v "${PWD}/docker-data:/app/data" django-todo:v1
```
