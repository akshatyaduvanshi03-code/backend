# Socket.IO Real-Time Chat Application

**Student:** AKSHAT ADITYA SINGH  
**SAP ID:** 590018789  
**Course:** Backend Development (`CSFS3008P`)

## Overview

A real-time room-based chat demonstration built with Express and Socket.IO.

## Structure

- `server/server.js` — Express + Socket.IO HTTP server listening on port `3000`, serving `../client` and handling `join-room`, `send-message`, and `disconnect` events
- `server/package.json` — Declares `express` (`^5.3.0`) and `socket.io` (`^4.8.4`)
- `client/index.html` — Chat client page
- `client/script.js` — Client-side Socket.IO event handling

## How to Run

```bash
cd server
npm install
node server.js
```

Then open `http://localhost:3000` in one or more browser tabs.
