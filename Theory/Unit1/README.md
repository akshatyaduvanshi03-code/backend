# Unit 1 — Python Web Frameworks (FastAPI & Flask)

**Student:** AKSHAT ADITYA SINGH  
**SAP ID:** 590018789  
**Course:** Backend Development (`CSFS3008P`)

## Overview

Unit 1 Python backend environment and template rendering demonstrations.

## Structure

- `FASTAPI/` — FastAPI app (`main.py`, `templates/index.html`, `Pipfile`, `Pipfile.lock`) rendering student details (`AKSHAT ADITYA SINGH`, SAP ID `590018789`) with Jinja2 templates (`fastapi`, `uvicorn`, `jinja2`)
- `flask_server/` — Flask Pipenv environment (`Pipfile`, `Pipfile.lock` with `flask`)

## How to Run FastAPI Demo

```bash
cd FASTAPI
pipenv install
pipenv run uvicorn main:app --reload
```

Then open `http://127.0.0.1:8000` in a browser.
