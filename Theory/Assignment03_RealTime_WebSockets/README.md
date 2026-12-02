# Assignment 3 — Real-Time WebSockets

**Student:** AKSHAT ADITYA SINGH  
**SAP ID:** 590018789  
**Course:** Backend Development (`CSFS3008P`)

## Presentation File

- [Assignment03_RealTime_WebSockets.pptx](./Assignment03_RealTime_WebSockets.pptx)

## Slide Overview (11 Slides)

1. **Title Slide** — Real-Time WebSockets: Architecture, Handshake, Chat, and Live Feeds
2. **What are Real-Time WebSockets?** — Full-duplex, persistent, event-driven `ws://` and `wss://` channels
3. **HTTP vs WebSockets** — Communication model, connection lifetime, server push, and overhead comparison
4. **WebSocket Architecture** — Client-server routing, broadcasting, and supporting services
5. **How the WebSocket Handshake Works** — HTTP Upgrade request (`101 Switching Protocols`), `Sec-WebSocket-Key`, and `Sec-WebSocket-Accept`
6. **Message Flow and Connection Lifecycle** — `CONNECTING`, `OPEN`, `CLOSING`, `CLOSED` states and ping/pong heartbeats
7. **Real-World Use Cases** — Live chat, feeds/dashboards, collaboration, gaming, and delivery tracking
8. **Practical Backend Example (Node.js)** — Minimal broadcast server using the `ws` package
9. **Benefits, Limitations and Safe Design** — Security (`wss://`, Origin checks, auth, rate limiting) and reliability checklist
10. **Quick Viva: Questions with Answers** — Key interview/viva questions
11. **References and Key Insights** — IETF RFC 6455, MDN WebSocket API, `websockets/ws`, and OWASP WebSocket Security Cheat Sheet
