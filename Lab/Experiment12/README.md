# Experiment 12 — Node.js and Express HTTP Routing

**Student:** AKSHAT ADITYA SINGH  
**SAP ID:** 590018789  
**Course:** Backend Development (`CSFS3008P`)

## Aim

To build a Node.js and Express web server demonstrating text, HTML, JSON, route parameter, and query parameter endpoints.

## Structure

- `nodejs-express-lab/package.json` — Project manifest (`express` `^5.2.1`)
- `nodejs-express-lab/app.js` — Express server on port `3000` with routes:
  - `GET /` — Plain text greeting
  - `GET /text` — Text response
  - `GET /html` — HTML response
  - `GET /json` — JSON response
  - `GET /status` — Explicit `200` status response
  - `GET /user/:id` — Route parameter example
  - `GET /search?name=...&age=...` — Query parameter example
- `nodejs-express-lab/script.js` — Standalone Node.js basics script
- `nodejs-express-lab/REPORT.html` — Formatted HTML laboratory report

## How to Run

```bash
cd nodejs-express-lab
npm install
npm start
```

Then open `http://localhost:3000` in a browser or test routes such as `http://localhost:3000/user/1` and `http://localhost:3000/search?name=Akshat&age=20`.
